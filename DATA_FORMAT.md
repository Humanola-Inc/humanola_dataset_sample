# Teleop Recording Data Format

## Overview

Each recording session produces a single `.jsonl` file (JSON Lines — one JSON object per line).
There are two sensor streams per file, written interleaved in real time:

| Stream | Source | Rate |
|--------|--------|------|
| `glove` | UDEX hand gloves (UDP) | ~123 Hz |
| `hand_joints` | Meta Quest 3 hand tracking (WebXR via LiveKit) | ~30 Hz |

---

## File Structure

```
recordings/
  2026-03-10_02-34-00.jsonl   ← one file per session, named by start time
  DATA_FORMAT.md              ← this file
```

---

## Record Types

Every line is a JSON object with a `type` field. There are four types:

### 1. `recording_start`
First line of every file.

```json
{
  "t": 0.0,
  "wall_t": 1773135241.44,
  "type": "recording_start",
  "iso": "2026-03-10T09:34:01.442403+00:00"
}
```

| Field | Description |
|-------|-------------|
| `t` | Elapsed time since recording start (seconds). Always 0.0. |
| `wall_t` | Unix timestamp on the laptop when recording started. |
| `iso` | Same as `wall_t` in ISO 8601 format (UTC). |

---

### 2. `glove`
Finger joint angles from UDEX gloves. ~123 Hz.

```json
{
  "t": 0.012,
  "wall_t": 1773135241.45,
  "type": "glove",
  "left": {
    "thumb":  [10.0, -32.3, 0.0],
    "index":  [-11.6, -10.4, -8.3],
    "middle": [-4.8, -6.6, -5.3],
    "ring":   [-2.8, -3.1, -2.5],
    "pinky":  [-0.5, -0.6, -0.4],
    "yaw":    [-25.0, 0.0, 0.0, 0.0, 2.3],
    "roll":   [1.0, 0.0, 0.0]
  },
  "right": { ... }
}
```

| Field | Description |
|-------|-------------|
| `t` | Elapsed seconds since recording start. |
| `wall_t` | Unix timestamp when this packet was received by the laptop. |
| `left` / `right` | Per-hand data. Either or both may be present depending on calibration status. |

#### Finger angle arrays (degrees)

Each finger has **3 values: `[proximal, intermediate, distal]`** joint angles.

| Key | Joints measured | Array index |
|-----|----------------|-------------|
| `thumb` | CM (carpometacarpal), MP (metacarpophalangeal), IP (interphalangeal) | `[0, 1, 2]` |
| `index` | MP, PIP, DIP | `[0, 1, 2]` |
| `middle` | MP, PIP, DIP | `[0, 1, 2]` |
| `ring` | MP, PIP, DIP | `[0, 1, 2]` |
| `pinky` | MP, PIP, DIP | `[0, 1, 2]` |
| `yaw` | Proximal abduction per finger: `[thumb, index, middle, ring, pinky]` | `[0..4]` |
| `roll` | Proximal roll: `[thumb, index, pinky]` | `[0, 1, 2]` |

Positive values = flexion (closing); negative = extension (opening). Units: degrees.

> **Note:** Wrist IMU (orientation quaternion) is not available in the UDP JSON format from the glove driver. Use `hand_joints.wrist` from the Quest for wrist orientation.

---

### 3. `hand_joints`
Full 25-joint hand skeleton from Meta Quest 3 native hand tracking (WebXR). ~30 Hz.

```json
{
  "t": 0.047,
  "wall_t": 1773135241.49,
  "quest_wall_t": 1773135241.63,
  "type": "hand_joints",
  "left": {
    "wrist": {
      "pos":  [-0.678, 0.547, -0.433],
      "quat": [0.063, 0.309, 0.803, 0.507]
    },
    "thumb-metacarpal": { "pos": [...], "quat": [...] },
    "thumb-phalanx-proximal": { "pos": [...], "quat": [...] },
    "thumb-phalanx-distal":   { "pos": [...], "quat": [...] },
    "thumb-tip":               { "pos": [...], "quat": [...] },
    "index-finger-metacarpal": { "pos": [...], "quat": [...] },
    ...
  },
  "right": { ... }
}
```

| Field | Description |
|-------|-------------|
| `t` | Elapsed seconds since recording start. |
| `wall_t` | Unix timestamp when this packet arrived at the laptop. |
| `quest_wall_t` | Unix timestamp from `Date.now()` on the Quest when the frame was captured. Note: Quest clock is typically ~360ms ahead of laptop clock due to NTP drift between devices — subtract this offset when aligning the two clocks. |
| `left` / `right` | Per-hand skeleton. Either or both may be present. |

#### Per-joint fields

Each joint is an object with:

| Field | Type | Description |
|-------|------|-------------|
| `pos` | `[x, y, z]` floats | 3D position in meters, in WebXR `local-floor` reference space (origin = floor below headset at session start, +Y up, -Z forward). |
| `quat` | `[x, y, z, w]` floats | Orientation quaternion in the same reference space. |

#### Joint names (25 per hand, WebXR spec order)

```
wrist
thumb-metacarpal, thumb-phalanx-proximal, thumb-phalanx-distal, thumb-tip
index-finger-metacarpal, index-finger-phalanx-proximal, index-finger-phalanx-intermediate, index-finger-phalanx-distal, index-finger-tip
middle-finger-metacarpal, middle-finger-phalanx-proximal, middle-finger-phalanx-intermediate, middle-finger-phalanx-distal, middle-finger-tip
ring-finger-metacarpal, ring-finger-phalanx-proximal, ring-finger-phalanx-intermediate, ring-finger-phalanx-distal, ring-finger-tip
pinky-finger-metacarpal, pinky-finger-phalanx-proximal, pinky-finger-phalanx-intermediate, pinky-finger-phalanx-distal, pinky-finger-tip
```

---

### 4. `recording_end`
Last line of every file.

```json
{
  "t": 92.3,
  "wall_t": 1773135333.74,
  "type": "recording_end",
  "duration_s": 92.3,
  "controller_frames": 0,
  "glove_frames": 11343,
  "hand_joint_frames": 2732
}
```

---

### 5. `sync_marker` *(optional)*
Written when the operator presses ENTER during recording as a manual sync landmark.

```json
{
  "t": 14.2,
  "wall_t": 1773135255.64,
  "type": "sync_marker",
  "n": 1
}
```

Used to align `.jsonl` data with the Quest screen recording video:
`video_time = data_t + (video_timestamp_of_gesture - sync_marker_wall_t)`

---

## Clock Notes

- **`t`** — elapsed seconds from `recording_start`. Use this for all intra-session timing (aligning glove and hand_joints records).
- **`wall_t`** — Unix epoch seconds on the laptop clock. Both `glove` and `hand_joints` records use the laptop clock, so they are directly comparable.
- **`quest_wall_t`** — Unix epoch seconds from the Quest browser. The Quest is typically ~360ms ahead of the laptop (NTP offset). To align Quest timestamps with laptop timestamps: `laptop_t = quest_wall_t - clock_offset`, where `clock_offset ≈ mean(quest_wall_t - wall_t)` computed from any session.

---

## Loading the Data (Python)

```python
import json
from pathlib import Path

def load_recording(path):
    records = []
    with open(path) as f:
        for line in f:
            records.append(json.loads(line))
    return records

def split_by_type(records):
    glove  = [r for r in records if r["type"] == "glove"]
    joints = [r for r in records if r["type"] == "hand_joints"]
    return glove, joints

# Example
records = load_recording("recordings/2026-03-10_02-34-00.jsonl")
glove_frames, joint_frames = split_by_type(records)

# Wrist position over time (left hand)
wrist_pos = [
    (r["t"], r["left"]["wrist"]["pos"])
    for r in joint_frames
    if "left" in r
]

# Finger flexion over time (right index finger, proximal joint)
index_proximal = [
    (r["t"], r["right"]["index"][0])
    for r in glove_frames
    if "right" in r
]
```

### Aligning glove and hand_joints by time

The two streams run at different rates (123 Hz vs 30 Hz). To get synchronized pairs, interpolate or nearest-neighbor match on `t`:

```python
import numpy as np

def nearest_match(source_frames, target_t_values, key="t"):
    """For each target timestamp, find the nearest source frame."""
    ts = np.array([f[key] for f in source_frames])
    matched = []
    for t in target_t_values:
        idx = np.argmin(np.abs(ts - t))
        matched.append(source_frames[idx])
    return matched

# Align glove to hand_joints timestamps
joint_ts = [r["t"] for r in joint_frames]
glove_aligned = nearest_match(glove_frames, joint_ts)

# Now joint_frames[i] and glove_aligned[i] are time-matched pairs
for joints, glove in zip(joint_frames, glove_aligned):
    t = joints["t"]
    wrist = joints.get("left", {}).get("wrist")
    index_flex = glove.get("left", {}).get("index")
    # ... build observation/action vector
```

---

## Typical Session Stats

From `2026-03-10_02-34-00.jsonl` (92s session):

| Metric | Value |
|--------|-------|
| Duration | 92.3 s |
| Glove frames | 11,343 (~123 Hz) |
| Hand joint frames | 2,732 (~30 Hz) |
| Joints per hand | 25 |
| Both hands tracked | 99.4% of frames |
| Network latency (Quest→laptop) | avg 361 ms (stable offset, not drift) |

---

## Coordinate System

All positions in `hand_joints` are in WebXR **`local-floor`** reference space:
- **Origin**: floor directly below the headset at the moment the VR session started
- **+Y**: up
- **-Z**: forward (the direction the user was facing at session start)
- **+X**: right
- Units: **meters**

The coordinate system is fixed at session start — it does not move with the headset.
