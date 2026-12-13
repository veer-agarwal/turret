# turret - pan-tilt drone-tracking turret

Pan-tilt turret on two Feetech STS3215 servos that finds a Tello with a trained YOLO detector, aims ahead of it, and fires a laser (Arduino Nano) or a Nerf blaster (ESP32). Split out of the `robotarm` repo with its history; the SO-101 arm stays there.

## Layout
- `turret_track.py` - camera -> target -> pan/tilt -> laser/blaster. `turret_go.bat` (laser) and `turret_go_blaster.bat` (blaster) launch it with the calibrated flags.
- `turret_predict.py` - predictive aiming (Kalman + lead) and the detector wrapper; `turret_hud.py` the on-screen HUD.
- `turret_setup.py` - servo IDs, centring and the taught limits (`turret_limits.json`, not in git). `turret_teleop.py` drives it from the Xbox controller.
- `turret_cam_check.py`, `turret_blaster_test.py` - camera and blaster bench checks.
- `turret_label.py`, `turret_autolabel.py`, `turret_train.py` - recordings -> `datasets/tello` -> `models/tello.pt`.
- `tello_fly.py` - fly the Tello / grab its camera.
- `camopen.py`, `cams.py` - open a camera on Windows without guessing the backend; preview camera indices. (A copy also lives in `robotarm`.)
- `turret_sim/` - simulator that runs `turret_predict.py` against simulated flight paths (see `turret_sim/README.md`).
- `turret_laser/` - Arduino sketch for the laser / blaster relays.
- `turret/` - parametric CAD (`perses_turret.py`), fit checks, assembly guides and renders; print, wiring and assembly notes in `turret/README.md`. Needs `trimesh`, `shapely` and `matplotlib`.
- `stl/turret/` - every part to print.
- `models/`, `datasets/`, `recordings/`, `runs/` - detector weights, training data, clips and logs; ignored by git.

## Run
```
C:\Users\veera\miniforge3\envs\lerobot\python.exe turret_track.py --help
turret_go.bat
```
