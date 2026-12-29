# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Code of the ICRA 2025 paper "Advancing Dense Endoscopic Reconstruction with Gaussian Splatting-driven Surface Normal-aware Tracking and Mapping" (Endo-2DTAM): RGB-D SLAM that optimises a map of 2D Gaussian surfels online, per scene. No network is trained. Built on EndoGSLAM / SplaTAM (SLAM loop, datasets, metrics) and the 2DGS rasteriser `diff-surfel-rasterization`. No tests, linter or CI.

## Run

All paths are relative to the current directory: `./configs`, `./data/C3VD/<scene>/{color,depth,pose.txt}`, `./experiments/<OUTPUT_NAME>/<scene>`.

```bash
bash slam.sh     # 10 C3VD scenes: scripts/main.py, then scripts/calc_metrics.py
bash eval.sh     # metrics only
```
Environment read by `configs/c3vd/c3vd_base.py`: `SCENE_NUM` (0-9, index into its scene list), `OUTPUT_NAME`, `DOWN_SCALE` (2 = Base, 675x540; 4 = Tiny, 337x270, 8 iterations, mapping every 2 frames). The paper's Small variant and its bundle adjustment (`do_ba=False` here) are not in the released config.

## Architecture

- `scripts/main.py`: `rgbd_slam()` is the loop per frame: constant-velocity pose guess, tracking (15 Adam iterations on the pose and on an exposure pair `exp_a, exp_b`), `add_new_gaussians` where the rendered silhouette is low, mapping (15 iterations over keyframes chosen by `keyframe_selection_ape`), optional BA. `get_loss()` holds every loss: colour, depth, point-to-plane (tracking), normal consistency and depth distortion (mapping).
- `utils/slam_helpers.py`: parameters, optimisers, dataset factory. The camera is fixed at identity and the Gaussian centres are moved into the camera frame (`transform_to_frame`); the surfel rotations are not transformed.
- `utils/eval_helpers.py`: `eval_save()` renders every 8th frame (held out, 7::8) at its ground-truth pose after Horn alignment and writes PNG/TIFF renders and `est_w2c.txt` / `gt_train_w2c.txt`.
- `scripts/calc_metrics.py` + `utils/metrics_helper.py`: the paper's metrics from those files. "SSIM" is MS-SSIM; ATE is the mean (not RMSE) position error after alignment, on the training frames.
- `datasets/gradslam_datasets/`: loaders. C3VD depth in the preprocessed data is 8-bit, 2.55 counts per mm.

## Docker

`Dockerfile` (usage in its header) builds torch 1.13.1 (CUDA 11.7 wheel) and two commits of the rasteriser in `/opt/raster/<commit>`: `e0ed020` (HEAD, what the README installs) and `7bdbd51` (before the change of the depth computation), chosen with `RASTER`. `docker/run_demo.py` does what `slam.sh` does for `SCENES`, keeps metrics per frame (`docker/per_frame_metrics.py`) and compares the means with Table I of the paper. `docker/c3vd_variants.py` adds `VARIANT=base_ba` and `VARIANT=small`. `docker/fetch_data.sh` fetches the data. There is no CPU path: the rasteriser is CUDA only.
