# PsyGames Lab

[简体中文](https://github.com/psygames-lab/.github/blob/main/profile/README.zh-CN.md) · [Website](https://psygames-lab.github.io/) · [Quick start](#quick-start) · [Repositories](#repositories) · [Roadmap](#roadmap) · [Contributing](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md)

**Record game behavior and synchronize events with lab equipment.** A browser task and a Godot game can share the same event format and marker rules. Start with behavioral data alone. Add PsyBridge when you need EEG markers or an OBS recording.

## Architecture

Choose **PsyWeb** for a browser task or **PsyGodot** for a Godot game. Both can save the same behavioral files offline. Dashed arrows show what PsySpec defines. Solid arrows show where data goes during a run.

![PsyGodot and PsyWeb follow PsySpec. Each can use PsyBridge for LSL or serial markers and OBS recording.](https://raw.githubusercontent.com/psygames-lab/.github/main/profile/assets/architecture.png)

For example, the SDK logs every response locally. If the study marks only hits, a hit also triggers a WebSocket request to PsyBridge. The service sends the marker via LSL or serial and can control OBS recording. The EEG system keeps the raw signal. [Follow one marker through a session](https://github.com/psygames-lab/psybridge#how-a-session-works).

## Repositories

| Project | What it does | Start here |
|---|---|---|
| [PsyWeb](https://github.com/psygames-lab/psyweb) | Records events, input, focus changes and frame samples in a browser. | [JavaScript example](https://github.com/psygames-lab/psyweb#record-a-session) |
| [PsyGodot](https://github.com/psygames-lab/psygodot) | Captures events in GDScript, writes files in the background and provides a calibration scene. | [Godot example](https://github.com/psygames-lab/psygodot#record-a-session) |
| [PsyBridge](https://github.com/psygames-lab/psybridge) | Connects one local session at a time to Lab Streaming Layer (LSL), serial devices or OBS Studio. | [Device setup](https://github.com/psygames-lab/psybridge#devices) |
| [PsySpec](https://github.com/psygames-lab/psyspec) | Defines the event schema and wire protocol. Checks saved sessions and compares both SDKs. | [Cross-engine verification](https://github.com/psygames-lab/psyspec#verify-both-sdks) |
| [PsyUnity](https://github.com/psygames-lab/psyunity) | Unity package scaffold. Exposes target PsySpec versions in C#. | [Try the package](https://github.com/psygames-lab/psyunity#try-the-unity-package) |
| [PsyUnreal](https://github.com/psygames-lab/psyunreal) | Unreal Engine plugin scaffold. Exposes target PsySpec versions in C++ and Blueprint. | [Try the plugin](https://github.com/psygames-lab/psyunreal#try-the-unreal-engine-plugin) |

The maze game repositories are named by engine. [pacman-godot](https://github.com/psygames-lab/pacman-godot), [pacman-canvas](https://github.com/psygames-lab/pacman-canvas), [pacman-phaser](https://github.com/psygames-lab/pacman-phaser) and [pacman-three](https://github.com/psygames-lab/pacman-three) each run independently. [GDTaiko](https://github.com/psygames-lab/GDTaiko) is a rhythm game. Each game maintains its own assets, event definitions and task-specific measures. Check its repository for supported features and licensing.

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

Each column pairs an SDK with its proposed game collection. PsyGodot and PsyWeb can record sessions today. PsyUnity and PsyUnreal have starter repositories. Event capture and optional PsyBridge connections are planned for both.

![GodotGames, WebGames, UnityGames and UnrealGames pair with their engine SDKs. Session files and optional Bridge logs feed the planned PsyBench and PsyAnalysis tools.](https://raw.githubusercontent.com/psygames-lab/.github/main/profile/assets/roadmap.png)

**PsyBench** would let researchers replay and annotate sessions. **PsyAnalysis** would support Hierarchical Event Descriptors (HED), format conversion, quality checks and statistics. Eye tracking, ECG and EDA are proposed integrations.

## Contributing

English is our primary development language. We welcome translations and questions in other languages. See the [contribution guide](https://github.com/psygames-lab/.github/blob/main/CONTRIBUTING.md) and [verification results](https://github.com/psygames-lab/psyspec/blob/main/REVIEW.md).

[Browse all eight module logos](https://github.com/psygames-lab/.github/tree/main/profile/assets/marks)
