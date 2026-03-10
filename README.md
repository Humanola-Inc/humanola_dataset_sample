# Humanola Dataset Sample

Sample teleoperation recording for dexterous robot hand policy training.

## Download

**[Download full dataset (Google Drive)](https://drive.google.com/drive/folders/1VXWNzoBODmGRXL72a_AxxlCgNEBRSwv6?usp=sharing)**

Includes:
- `cam_views.mp4` — Meta Quest 3 screen recording (first-person view, 104s)
- `2026-03-10_02-34-00.jsonl` — Synchronized sensor data (92s, 14,075 frames)

## What's in this repo

| File | Description |
|------|-------------|
| `*.jsonl` | Sensor data: glove finger angles + Quest hand joint positions |
| `DATA_FORMAT.md` | Full format documentation and Python loading examples |

## Data Streams

| Stream | Source | Rate | Data |
|--------|--------|------|------|
| `glove` | UDEX gloves (UDP) | ~123 Hz | Finger flexion/yaw/roll angles (degrees) for all 5 fingers, both hands |
| `hand_joints` | Meta Quest 3 hand tracking (WebXR) | ~30 Hz | 25 joint positions + orientations per hand in 3D space (meters) |

## Quick Start

```python
import json

with open("2026-03-10_02-34-00.jsonl") as f:
    records = [json.loads(line) for line in f]

glove_frames = [r for r in records if r["type"] == "glove"]
joint_frames = [r for r in records if r["type"] == "hand_joints"]

# Wrist position (left hand)
wrist = joint_frames[0]["left"]["wrist"]
print(wrist["pos"])   # [x, y, z] in meters
print(wrist["quat"])  # [x, y, z, w]

# Finger angles (right index finger: proximal, intermediate, distal)
index = glove_frames[0]["right"]["index"]
print(index)  # e.g. [-18.3, -23.4, -18.7] degrees
```

See [DATA_FORMAT.md](DATA_FORMAT.md) for full documentation.

## Hardware

- **Meta Quest 3** — hand tracking (WebXR) + first-person screen recording
- **UDEX gloves** — proprietary finger angle sensors, both hands

## License

Apache 2.0 — see [LICENSE](LICENSE).
