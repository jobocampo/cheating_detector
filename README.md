# AI Cheating Detector

A webcam-based movement monitor built with Python, OpenCV, and MediaPipe. It
shows the live camera view, flags sustained changes in head pose or eye direction,
and plays an audible alert.

## What it detects

- No face or more than one face in view
- Head turned left or right
- Head tilted up or down
- Eyes looking left, right, up, or down (iris tracking)

The detector calibrates a neutral baseline at startup. A detected condition must
last for `HOLD_SECONDS` before the alarm sounds, which helps ignore brief glances.
Alerts are logged to a CSV file; when evidence saving is enabled, a camera frame
is also saved for each alarm.

## Requirements and installation

- Python 3.9-3.12 (MediaPipe 0.10.18)
- A webcam

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
python cheating_detector.py
```

Sit where your face is visible and look naturally at the screen during the
startup calibration (about 2 seconds). Press `C` any time to recalibrate.

## Controls

| Key | Action |
|---|---|
| `C` | Recalibrate neutral head and eye direction |
| `R` | Reset the on-screen alert count and risk score |
| `Q` or `ESC` | Quit |

## Tuning

Edit the constants near the top of `cheating_detector.py`:

| Setting | Meaning |
|---|---|
| `CAMERA_INDEX` | Camera device index (try `1` if `0` does not work) |
| `HOLD_SECONDS` | Duration a condition must persist before alerting |
| `BEEP_COOLDOWN` | Minimum delay between repeated beeps |
| `YAW_LIMIT`, `PITCH_LIMIT` | Head movement sensitivity; lower is stricter |
| `GAZE_LIMIT`, `EYE_VERTICAL_LIMIT` | Horizontal and vertical eye movement sensitivity |
| `SAVE_EVIDENCE` | Whether to save a snapshot for each alarm |

## Generated files

- `cheating_log.csv` contains the timestamp and reason for each alarm.
- `evidence/` contains snapshots if `SAVE_EVIDENCE` is enabled.

## Limitations and responsible use

This is a simple landmark-based indicator, not proof of cheating. Eye tracking
can be affected by lighting, glasses, camera position, and individual behavior.
It cannot identify phones, notes, or what someone is looking at. Use only with
the informed consent of people being monitored, and secure or delete captured
images and logs appropriately.
