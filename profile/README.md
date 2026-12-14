# PsyGames Lab

[简体中文](https://github.com/psygames-lab/.github/blob/main/profile/README.zh-CN.md) · [Quick start](#quick-start) · [Repositories](#repositories) · [Roadmap](#roadmap) · [Contributing](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md)

**Record game behavior and synchronize events with lab equipment.** A browser task and a Godot game can share the same event format and marker rules. Start with behavioral data alone. Add PsyBridge when you need EEG markers or an OBS recording.

## Architecture

Choose one SDK for your game. Both SDKs write session files locally and can connect to PsyBridge over WebSocket. The dotted arrows show which components follow PsySpec. You can run a session without installing PsySpec.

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

The game decides whether a response was a hit. The researcher decides which responses need markers. The SDK timestamps each response and applies the study's rules when the game explicitly requests a marker. PsyBridge sends the selected codes in order.

## Repositories

| Project | What it does | Start here |
|---|---|---|
| [PsyWeb](https://github.com/psygames-lab/psyweb) | Records events, input, focus changes and frame samples in a browser. | [JavaScript example](https://github.com/psygames-lab/psyweb#record-a-session) |
| [PsyGodot](https://github.com/psygames-lab/psygodot) | Captures events in GDScript, writes files in the background and provides a calibration scene. | [Godot example](https://github.com/psygames-lab/psygodot#record-a-session) |
| [PsyBridge](https://github.com/psygames-lab/psybridge) | Connects one local session at a time to Lab Streaming Layer (LSL), serial devices or OBS Studio. | [Device setup](https://github.com/psygames-lab/psybridge#devices) |
| [PsySpec](https://github.com/psygames-lab/psyspec) | Defines the event schema and wire protocol. Checks saved sessions and compares both SDKs. | [Cross-engine verification](https://github.com/psygames-lab/psyspec#verify-both-sdks) |

Explore [Pacman](https://github.com/psygames-lab/pacman), a maze game, and [GDTaiko](https://github.com/psygames-lab/GDTaiko), a rhythm game. Each game maintains its own assets, event definitions and task-specific measures. Check its repository for supported features and licensing.

## Quick start

Try a three-response task in Chrome. You need Git and Python 3.11 or later. Run all commands from the same parent directory. On macOS or Linux, use `python3` if needed and replace `.\.venv\Scripts\python` with `.venv/bin/python`.

### 1. Record three responses

```sh
git clone https://github.com/psygames-lab/psyweb.git
python -m http.server 8000 --bind 127.0.0.1 --directory psyweb
```

Open the [local demo](http://127.0.0.1:8000/example/) and leave **Behavior only** selected. Click **Start → Hit → Miss → Hit → End**, then **Save to folder**.

Find the three `response` rows in the file ending in `_raw_events.jsonl`. Their `payload.hit` values should be `true`, `false` and `true`. Save before reloading or closing the page. If directory access is unavailable, download all files for this session into one folder.

### 2. Send simulated markers

Keep the web server running. Open a second terminal in the same directory and run these PowerShell commands.

```powershell
git clone https://github.com/psygames-lab/psybridge.git
python -m venv .venv
.\.venv\Scripts\python -m pip install ./psybridge
.\.venv\Scripts\python -m psybridge --driver mock --output ./recordings
```

Select **mock · Simulated markers**, enter the pairing code printed by PsyBridge and repeat the same sequence. The demo flashes a color bar and plays a short tone at the start and end.

| Action | Start | Hit | Miss | Hit | End |
|---|---:|---:|---:|---:|---:|
| Marker code | 241 | 17 | — | 17 | 242 |

All three responses appear in the behavioral log. The [example rule](https://github.com/psygames-lab/psyspec/blob/main/examples/marker_config.json) assigns code `17` only to hits, so you should see it twice in the Bridge log under `recordings/<session_id>/`.

<details>
<summary><strong>Check the saved files with PsySpec</strong></summary>

Open a third terminal in the same directory. Replace the two paths below with the folder saved by Chrome and the folder printed after `Active` by PsyBridge. Both should end in the same session ID.

```powershell
git clone https://github.com/psygames-lab/psyspec.git
.\.venv\Scripts\python -m pip install -r ./psyspec/requirements.txt
.\.venv\Scripts\python ./psyspec/check.py "SDK_SESSION_DIR" --bridge "BRIDGE_SESSION_DIR" --rules ./psyspec/examples/marker_config.json
```

Expect `"codes": [241, 17, 17, 242]`. To check the first session, omit `--bridge` and its path. See [troubleshooting](https://github.com/psygames-lab/psyspec#troubleshooting) if a check fails.

</details>

<details>
<summary><strong>Run the Godot calibration scene</strong></summary>

End the browser session and leave the mock service running.

```sh
git clone https://github.com/psygames-lab/psygodot.git
```

Import `psygodot/project.godot` in Godot 4.6.2 and press **F5**. Select `mock`, enter the same pairing code and click **Send 2 anchors and 5 check pulses**. When the run finishes, select **Open session folder**. Run the check above with the new folder pair and omit `--rules` and its path.

Expect `241` followed by five `243` markers and a final `242`.

</details>

## Data and timing

Match files by `session_id` and events by the pair `session_id` and `event_id`. A marker code can repeat within a session. [PsySpec](https://github.com/psygames-lab/psyspec#protocol) defines file format `0.2.0` and protocol `0.1`.

| Writer | Files | What to check |
|---|---|---|
| Game SDK | `*_raw_events.jsonl`, `*_session_manifest.json` | Responses, elapsed time, version and dropped samples |
| SDK with Bridge | `marker_requests.jsonl`, `clock_pairs.jsonl` | Source events, replies and clock observations |
| PsyBridge | `bridge.json`, `markers.jsonl`, optional `gameplay.*` | Driver results and recording status |
| EEG acquisition system | Native signal and marker files | Which markers arrived and at which samples |

SDK timestamps use monotonic clocks in microseconds. Align the clocks before computing delays across devices. **A successful driver call cannot confirm EEG receipt.** Check the acquisition system's own recordings. For physical stimulus timing, measure display onset with a photodiode or audio onset with a loopback.

## Roadmap

The diagram shows how planned components would use the shared format. Dashed boxes mark future work. PsySpec defines the contract, while the SDKs and PsyBridge exchange messages directly.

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

We plan to organize games by engine in `godotgames`, `webgames` and `unitygames`. PsyUnity would support C# and PsyUnreal would support C++ and Blueprint. PsyBench would let researchers replay and annotate a session. PsyAnalysis would handle Hierarchical Event Descriptors (HED), format conversion, quality checks and statistics. Eye tracking, ECG and EDA are proposed integrations.

## Contributing

English is our primary development language. We welcome translations and questions in other languages. See the [contribution guide](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md) and [verification results](https://github.com/psygames-lab/psyspec/blob/main/REVIEW.md).
