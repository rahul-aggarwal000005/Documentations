# 10. DisplayTracker

**DisplayTracker** is a small executable (`DisplayTracker.exe`) that reports **which monitor is active** while recording. It does not capture video—that is FFmpeg's job.

---

## Why it exists

Agents often use **multiple monitors**. Sprinklr needs to know:

- How many monitors exist.
- **Which monitor had focus** at each point in time (for playback and compliance narrative).

DisplayTracker watches the **active window** and writes events to a pipe the agent reads.

---

## How it is launched

`DisplayTrackerProcess.Launch()` in the agent:

1. Creates an anonymous **write handle** the child inherits.
2. Launches `DisplayTracker.exe` with that handle as argument (stringified pointer).
3. Agent reads lines from the **read end** in `ListenAsync`.

Uses same **LaunchProcessForCurrentUser** pattern as FFmpeg (user session).

---

## Startup protocol

From `DisplayTracker/Program.cs`:

1. Validate argument is a pipe handle (`GetFileType` == pipe).
2. Enumerate monitors: `MultiDisplayUtils.GetAllMonitorIds()`.
3. For each ID, write line: `MONITOR:{displayId}`.
4. Start `ActiveWindowMonitorService` — polls active window.
5. Write `LISTENING` when ready.
6. `Thread.Sleep(Timeout.Infinite)` — run until killed.

---

## Message format

Defined in shared **Constants** project (`DisplayTrackingMessage`):

| Line prefix | Meaning |
|-------------|---------|
| `MONITOR:` | Initial list of display IDs |
| `LISTENING` | Ready for events |
| (others) | Active window changes — handled in `ActiveWindowMonitorService` |

Display IDs encode monitor geometry (used later by FFmpeg argument builder as `width|height|x|y`).

---

## Agent subscription

`RecordingManager` after start:

```csharp
displayTrackerProcess.Subscribe(TRACK_ACTIVE_MONITOR, (activeDisplayId, _) =>
{
    recordingState.AddMoment(activeDisplayId, ACTIVE_MONITOR_START);
});
```

**Moments** are timestamped markers stored in recording metadata for `FINISH_UPLOAD`.

---

## Lifecycle

| Phase | Behavior |
|-------|----------|
| Start recording | Launch DisplayTracker if not running |
| During recording | Process active display changes |
| Stop recording | `displayTrackerProcess.KillProcess()` |

Only one tracker process per agent instance; second launch logs error if already running.

---

## Dependencies

| Project | Use |
|---------|-----|
| `Utils` | `MultiDisplayUtils.GetAllMonitorIds()` |
| `NativeLibs` | Pipe validation, Win32 |
| `Constants` | Message string constants |

---

## Multi-display utils

`Utils/MultiDisplayUtils.cs` wraps Win32/monitor enumeration so Core, Agent, and DisplayTracker share consistent **display IDs**.

---

## Troubleshooting

| Issue | Check |
|-------|-------|
| No active monitor events | DisplayTracker running? Pipe connected? |
| Wrong monitor in moments | Active window on wrong desktop (RDP / mixed DPI) |
| Tracker already running log | Previous kill failed; stale process |

Logs include identifier from current `RecordingState`.

---

## Next

→ [IPC protocol](./11-ipc-protocol.md)  
→ [FFmpeg](./09-ffmpeg.md) (uses display IDs for capture region)
