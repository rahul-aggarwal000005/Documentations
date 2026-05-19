# 9. FFmpeg — screen capture and encoding

**FFmpeg** is an open-source multimedia tool. This repo uses it as a **child process** that captures the Windows desktop and outputs **WebM (VP8)** video to a pipe.

You do not need to be an FFmpeg expert; this article covers **what it does here** and **how the agent controls it**.

---

## Role in the product

| Responsibility | Owner |
|----------------|--------|
| Decide **when** to record | Agent (`RecordingManager`) |
| Decide **which monitor** | `DisplayState` + display ID from tracker/utils |
| **Capture + encode** pixels | `ffmpeg.exe` |
| **Read bytes**, chunk, upload | Agent (`FFmpegRecorder` + `UploadManager`) |

One **FFmpeg process per monitor** during a recording session.

---

## Where FFmpeg lives

```text
{InstallDir}\bin\ffmpeg.exe
```

Constant: `Paths.FFMPEG_RECORDER_PATH`.

Shipped with the installer (not assumed to be on system PATH).

---

## How the agent launches FFmpeg

Class: **`FFmpegRecorder`** (`ScreenRecorderAgent/RuntimeUtils/FFmpegRecorder.cs`).

### Steps

1. Build **command-line arguments** for this display (`GetFFmpegArgumentsForDisplay`).
2. Create **anonymous pipes** for stdin, stdout, stderr (`FFmpegUtils.CreatePipes`).
3. Launch with **`LaunchProcessForCurrentUser`** — inherits write end of stdout, read end of stdin.
4. Parent keeps read end of **stdout** → reads encoded video stream.
5. Background task logs **stderr** for diagnostics.

### Why pipes instead of files?

- **Streaming:** upload can start before recording ends.
- **Security comment in code:** avoids extra named pipes for FFmpeg I/O; uses handle inheritance per Microsoft docs.

---

## FFmpeg command (this repo)

For a specific monitor, display ID encodes bounds as `width|height|x|y`:

```text
-loglevel error
-f gdigrab
-framerate {fps}
-offset_x {x} -offset_y {y}
-video_size {width}x{height}
-i desktop
-vf scale={configWidth}x{configHeight}
-c:v libvpx -crf 23 -b:v 800K -cpu-used 4
-pix_fmt yuv420p
-f webm -
```

| Flag | Meaning |
|------|---------|
| `gdigrab` | Windows GDI screen capture |
| `desktop` | Capture from desktop device |
| `libvpx` | VP8 video codec |
| `webm` | Container format |
| `-` | Write output to **stdout** (pipe) |

**Fallback** if display ID cannot be parsed: captures full desktop without offset/size.

### Video configuration from client

`VideoConfiguration` (from hub `videoConfigurationObject`):

| Field | Default |
|-------|---------|
| `width` | 1280 |
| `height` | 720 |
| `fps` | 5 |

Passed into `-framerate` and `scale=`.

---

## Reading output: chunks

`ReadChunksAsync`:

- Buffer size: **32 KB** reads.
- Accumulates until **512 KB** (`CHUNK_SIZE`) → calls `handleRecordingChunk(bytes, index, duration)`.
- First bytes trigger moment marker **`START_RECORDING`** with timestamp.

Chunks feed **upload pipeline** (multipart parts) while recording continues.

---

## Pause and resume

FFmpeg is started with a controllable stdin. Agent writes:

| Character | Effect |
|-----------|--------|
| `p` | Pause (gdigrab interactive pause) |
| `r` | Resume |

Moments: `PAUSE_RECORDING`, `RESUME_RECORDING` in recording metadata.

Hub methods `PauseRecording` / `ResumeRecording` flow through IPC to agent.

---

## Stop

`Stop()`:

1. Cancel `CancellationToken` on read loop.
2. Wait for `recordingTask`.
3. Dispose handles via `FFmpegUtils.CleanupPipes`.

`RecordingManager` also uses **2.5s delays** when stopping to let FFmpeg flush before force-kill.

---

## stderr

Logged asynchronously (`LogStderrAsync`) — useful when gdigrab fails (permissions, RDP quirks, locked session).

---

## Encoding choices (why WebM / VP8)

- **WebM + VP8:** reasonable CPU use for screen content; streamable.
- **Low default FPS (5):** reduces size for long case handling sessions.
- **Scale to 1280×720:** consistent upload size across monitors.

Changing quality requires editing `GetFFmpegArgumentsForDisplay` and coordinating with playback infrastructure.

---

## Failure modes

| Symptom | Possible cause |
|---------|----------------|
| No chunks | FFmpeg failed to start; check stderr logs |
| Black video | Wrong monitor offsets; display ID parse failed |
| High CPU | Raise `cpu-used`, lower resolution, or FPS |
| Agent hang on stop | FFmpeg not responding to cancel; force-kill path in manager |

---

## Relationship to DisplayTracker

FFmpeg records **each** monitor continuously (per display state). **DisplayTracker** tells the product **which monitor was active** for analytics—not which FFmpeg process to run.

---

## Learning more (external)

- [FFmpeg gdigrab documentation](https://ffmpeg.org/ffmpeg-devices.html#gdigrab)
- [libvpx encoding options](https://ffmpeg.org/ffmpeg-codecs.html#libvpx)

---

## Next

→ [DisplayTracker](./10-display-tracker.md)  
→ [Recording lifecycle](./12-recording-lifecycle.md)
