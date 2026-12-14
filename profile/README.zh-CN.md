# PsyGames Lab

[English](https://github.com/psygames-lab) · [贡献指南](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md)

**用游戏研究行为与脑活动。** PsyGames Lab 提供 Godot 和浏览器两套采集 SDK，让同一项实验在不同引擎中使用相同的事件格式。只采行为时，游戏可以独立运行。需要同步脑电（EEG）标记或录制实验过程时，再接入本机的 PsyBridge。

[快速开始](#快速开始) · [系统架构](#系统架构) · [仓库导航](#仓库导航) · [数据与同步](#数据与同步) · [跨引擎验证](https://github.com/psygames-lab/psyspec/blob/main/README.zh-CN.md#在四个并列仓库上验证)

## 系统架构

每款游戏选择一个 SDK。实线表示运行时通信和数据写入，虚线表示 PsySpec 对各模块的格式约定。PsySpec 无需在实验期间运行。

```mermaid
flowchart TB
    S("PsySpec<br/>Events and protocol"):::spec
    G("PsyGodot<br/>Godot games"):::sdk
    W("PsyWeb<br/>Browser games"):::sdk
    D[("Behavioral data")]:::data
    B("PsyBridge<br/>Local WebSocket service"):::bridge
    S -.-> G
    S -.-> W
    S -.-> B
    G --> D
    W --> D
    G <---> B
    W <---> B
    B --> L("LSL markers"):::sdk
    B --> P("Serial markers"):::sdk
    B --> O("OBS recording"):::sdk
    classDef sdk fill:#f6ebe4,stroke:#c8aaa0,color:#873b21
    classDef spec fill:#fff2c2,stroke:#cd8c15,color:#784300
    classDef bridge fill:#deebff,stroke:#4176cf,color:#183f87
    classDef data fill:#f3f4f6,stroke:#94a3b8,color:#273449
```

**游戏定义事件，研究者决定哪些事件需要打标。** 例如，游戏判定一次响应是否命中，研究者在码表中指定只给命中打标。SDK 在事件发生处记录时间，显式调用打标接口且匹配规则时才申请发码。Bridge 按顺序发送并记录结果。

**设备连接是可选的。** 两个 SDK 通过 `ws://127.0.0.1:18761/v1` 与本机服务配对、对时和交换标记回执。一次只允许一个活动设备会话。原始 EEG 信号由采集系统记录，游戏和 Bridge 都不转发脑电数据。

## 仓库导航

| 仓库 | 职责 | 使用场景 |
|---|---|---|
| [PsyWeb](https://github.com/psygames-lab/psyweb/blob/main/README.zh-CN.md) | 原生 JavaScript 模块，记录行为、输入、页面焦点与可见性，导出会话文件 | 给现有网页游戏添加事件记录 |
| [PsyGodot](https://github.com/psygames-lab/psygodot/blob/main/README.zh-CN.md) | GDScript SDK，管理实验分段、输入与帧采样、后台写盘和声光校准 | 给 Godot 游戏接入实验任务 |
| [PsyBridge](https://github.com/psygames-lab/psybridge/blob/main/README.zh-CN.md) | Python 本机服务，管理模拟设备、Lab Streaming Layer（LSL）、串口和 OBS | 配置实验室设备，核对发送记录和录像 |
| [PsySpec](https://github.com/psygames-lab/psyspec/blob/main/README.zh-CN.md) | 维护 JSON Schema、协议、码表示例及离线核对工具 | 检查单局数据，验证不同引擎的事件是否一致 |

**公开游戏**　[Pacman](https://github.com/psygames-lab/pacman) 是迷宫追逐游戏，[GDTaiko](https://github.com/psygames-lab/GDTaiko) 是节奏游戏。游戏仓库管理玩法、素材、事件定义和任务专属指标。接入情况与资源许可见各项目说明。

[查看后续规划](#后续规划)

## 快速开始

用一次简单的点击任务观察行为事件和设备标记的区别。以下命令从同一个工作目录运行，需要 Git、Python 3.11+ 和 Chrome。第一步无需安装 Godot、Node.js 或设备驱动。

### 1. 在浏览器里记录一局

```shell
git clone https://github.com/psygames-lab/psyweb.git
python -m http.server 8000 --bind 127.0.0.1 --directory psyweb
```

打开 [本地示例](http://127.0.0.1:8000/example/)，保留「Behavior only」（纯行为）模式。依次点击 **Start → Hit → Miss → Hit → End**（开始、命中、未命中、命中、结束），然后点击「Save to folder」。打开以 `_raw_events.jsonl` 结尾的文件，找到三条 `response` 事件。它们的 `payload.hit` 依次为 `true`、`false`、`true`。

页面会在内存中保留本次访问的记录，刷新或关闭前请先保存。也可以把同一局的文件逐个下载到一个空目录。

### 2. 用模拟设备再跑一局

保持网页服务运行。在同一工作目录打开第二个终端，运行下列 PowerShell 命令。

```powershell
git clone https://github.com/psygames-lab/psybridge.git
python -m venv .venv
.\.venv\Scripts\python -m pip install ./psybridge
.\.venv\Scripts\python -m psybridge --driver mock --output ./recordings
```

回到网页，选择「mock · Simulated markers」，粘贴终端打印的配对码，重复第一步的点击顺序并保存。开始和结束时会显示色块并播放短音。

| 任务顺序 | 开始 | 命中 | 未命中 | 命中 | 结束 |
|---|---:|---:|---:|---:|---:|
| Bridge 收到的码值 | 241 | 17 | — | 17 | 242 |

三次反应都会写入行为文件。[示例码表](https://github.com/psygames-lab/psyspec/blob/main/examples/marker_config.json)只给命中分配了 `17`，所以两次命中产生两个独立请求。`241` 和 `242` 标记声光同步的开始与结束。模拟服务会把发送记录写入 `recordings/<session_id>/`，无需连接 EEG 设备。

<details>
<summary><strong>用 PsySpec 核对刚才的结果</strong></summary>

在同一工作目录另开 PowerShell。将下面两个中文占位符换成实际目录。浏览器保存的会话目录和 Bridge 打印的 `Active` 目录应以同一个会话 ID 结尾。

```powershell
git clone https://github.com/psygames-lab/psyspec.git
.\.venv\Scripts\python -m pip install -r ./psyspec/requirements.txt
.\.venv\Scripts\python ./psyspec/check.py "浏览器保存的会话目录" --bridge "Bridge 会话目录" --rules ./psyspec/examples/marker_config.json
```

第二局的结果应包含 `"codes": [241, 17, 17, 242]`。检查第一局时省略 `--bridge` 及其目录。遇到错误时可查阅[核对说明](https://github.com/psygames-lab/psyspec/blob/main/README.zh-CN.md#如何处理未通过的会话)。

</details>

<details>
<summary><strong>改用 Godot 运行校准场景</strong></summary>

保持模拟服务运行，先结束网页会话，然后克隆 Godot SDK。

```shell
git clone https://github.com/psygames-lab/psygodot.git
```

用 Godot 4.6.2 导入 `psygodot/project.godot`，按 **F5**，选择 `mock` 并输入同一配对码。点击「Send 2 anchors and 5 check pulses」，等待五个检查点完成，再点击「Open session folder」。用上面的核对命令检查本局，省略 `--rules` 及其路径。预期顺序为 `241 → 243 × 5 → 242`。

</details>

要接入自己的游戏，请参考 [Godot 节点示例](https://github.com/psygames-lab/psygodot/blob/main/README.zh-CN.md#psygodot) 或 [JavaScript 示例](https://github.com/psygames-lab/psyweb/blob/main/README.zh-CN.md#最短接入)。接入 LSL、串口或 OBS 时，按 [PsyBridge 设备说明](https://github.com/psygames-lab/psybridge/blob/main/README.zh-CN.md#设备) 安装对应驱动并切换模式。

## 数据与同步

当前文件格式为 `0.2.0`，通信协议为 `0.1`，详见 [JSON Schema](https://github.com/psygames-lab/psyspec/blob/main/contract.json)。每局用 `session_id` 配对文件，具体事件用 `session_id` 和 `event_id` 共同定位。两个事件可以有相同码值。

| 写入方 | 文件 | 可以核对的内容 |
|---|---|---|
| SDK | `*_raw_events.jsonl`、`*_session_manifest.json` | 任务事件、局内时间、SDK 版本、写入和丢样计数 |
| SDK 设备模式 | `marker_requests.jsonl`、`clock_pairs.jsonl` | 请求对应的源事件、回执和双方时钟观测 |
| PsyBridge | `bridge.json`、`markers.jsonl`、启用录像时的 `gameplay.*` | 会话状态、驱动调用结果与录像归档 |
| EEG 采集端 | 采集系统导出的原始记录 | 实际收到的标记及其样本位置 |

<details>
<summary><strong>开发者参考 · 一局实验的通信顺序</strong></summary>

1. **准备**　SDK 用 `hello` 配对，再通过 `session.open` 声明设备、码表版本与录制需要。收到 `session.ready` 后开始任务。配对码只用于握手。
2. **采集**　SDK 记录事件，可用 block、episode 和 probe 标记实验分段、游戏片段和探测任务。设备模式下，SDK 在首尾及实验期间发送 `clock.ping`，保存双方的往返时间观测。
3. **打标**　每个 `marker.request` 引用源事件。Bridge 用 `marker.accepted` 表示排队成功，再用 `marker.result` 报告发送结果。被拒绝的请求和断线时未确认的请求均不自动重发。
4. **结束**　SDK 停止输入与帧采样，关闭活动的实验分段，按配置发出结束锚点，再发送 `session.close`。Bridge 处理待发请求、释放设备并归档录像，随后返回 `session.closed`。PsySpec 离线核对双方文件。

</details>

SDK 用单调时钟记录整数微秒。Godot、浏览器、Bridge 和采集设备各有时间基准，跨设备计算延迟前需先对齐时钟。**驱动返回成功不能证明 EEG 已收到标记。** 正式实验应核对采集端样本，并通过光电或音频回环测量刺激实际呈现时间与抖动。

[查看协议与验证流程](https://github.com/psygames-lab/psyspec/blob/main/README.zh-CN.md#契约速查) · [查看跨端测试与审查记录](https://github.com/psygames-lab/psyspec/blob/main/REVIEW.md)

## 后续规划

下图展示各模块与统一规范的关系。虚线框代表规划中的功能。游戏合集按引擎组织。PsyBench 计划支持回放和标注，PsyAnalysis 计划支持 HED、转换、质控和统计。眼动、心电与皮电接入尚处于提议阶段。

```mermaid
flowchart TB
    subgraph Engines["Game integration"]
        G("PsyGodot<br/>GDScript"):::sdk
        W("PsyWeb<br/>JavaScript"):::sdk
        U("PsyUnity<br/>C#<br/>Planned"):::future
        R("PsyUnreal<br/>C++ / Blueprint<br/>Planned"):::future
    end
    G --> S("PsySpec<br/>Shared event format"):::spec
    W --> S
    U -.-> S
    R -.-> S
    S --> D[("Session data")]:::data
    S --> B("PsyBridge<br/>Device protocol"):::bridge
    B --> L("EEG markers<br/>and OBS recording"):::sdk
    B -.-> X("Eye tracking, ECG, EDA<br/>Proposed integrations"):::future
    D -.-> V("PsyBench · planned<br/>Replay and annotation"):::bench
    D -.-> A("PsyAnalysis · planned<br/>Conversion and analysis"):::analysis
    style Engines fill:#f7f8fa,stroke:#c0c6cf,color:#273449
    classDef sdk fill:#f6ebe4,stroke:#c8aaa0,color:#873b21
    classDef spec fill:#fff2c2,stroke:#cd8c15,color:#784300
    classDef bridge fill:#deebff,stroke:#4176cf,color:#183f87
    classDef data fill:#f3f4f6,stroke:#94a3b8,color:#273449
    classDef future fill:#f6ebe4,stroke:#997466,color:#713a27,stroke-dasharray:5 4
    classDef bench fill:#dcfce7,stroke:#229459,color:#14532d,stroke-dasharray:5 4
    classDef analysis fill:#f3e8ff,stroke:#995ece,color:#592785,stroke-dasharray:5 4
```

## 参与开发

项目优先使用英文开发，欢迎中文提问和贡献翻译。参见[贡献指南](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md)。
