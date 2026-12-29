# CLAUDE.md

Particle filter that tracks the 6D pose of a suture needle (known radius) from five detected image points and robot actions
(Chiu et al., IROS 2022, "2 points + ellipse matching" observation). Python, numpy and PyTorch on CPU, one camera.

## Run
- `run.sh` tracks `data/trial_1` (real da Vinci data, link in the README) and shows the projection in a window.
- Upstream environment: `needle_tracking_env.yaml` (conda, Python 3.8, PyTorch 1.8.0).

## Code
- `tracking/run.py`: command line and `RealTimeTracking` (init, resample, predict, update, flip check). Motion noise is set here.
- `tracking/needle_tracking.py`: motion model, observation model (tail and tip in pixels, ellipse equation for the body points),
  derived noise, particle filter; an EKF that `run.py` does not call.
- `tracking/needle_reconstruction.py`: single-frame pose from an ellipse, used only for the start; drawing.
- `tracking/ellipse_fitting.py`: ellipse through five points.
- `tracking/feature_points.py`: reads DeepLabCut csv files; can also project a known pose with noise.
- Poses are 7-vectors `x y z qx qy qz qw`, camera frame, metres. The needle is the half circle from 90 deg (tip) to 270 deg (tail).

## Docker (added for the replication)
- `Dockerfile`: CPU image, usage in its header. No licence upstream: do not publish the image.
- `docker/fetch_data.sh`, `docker/run_demo.sh` (default command), `docker/headless.py` (runs `tracking.run` unmodified, records
  poses; `--no-update` is the control), `docker/evaluate.py` (scores), `docker/synthetic.py` (own synthetic test),
  `docker/criterion.txt` (criterion written before the first run).
