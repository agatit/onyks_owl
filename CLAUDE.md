# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Onyks OWL — rail vehicle recognition and location system (wagon/container number detection and OCR from camera footage). Code comments, commit messages and docs are mostly in Polish.

## Branches — where the code lives

- `main` holds only the original 2021–2023 code (`owl/`, `examples/`, `scripts/`, a small `poc/`). It has no `pyproject.toml`.
- **`sklejanie_filmu` is the active development branch** (90+ commits ahead of `main`): uv project, the large `poc/` package, `test/`. Unless told otherwise, assume work targets this branch and read its code with `git show sklejanie_filmu:<path>` when checked out on `main`.
- `select-numbers/1.0.0`, `select-frames/1.1.0` — feature branches for the labelling GUIs (merged into `sklejanie_filmu`).
- `yolo_skrypty`, `prostowanie_linie_kropki` and remote personal branches (`hubert`, `adam`, `MikeD`, `PaulM`, `Marcin`, `GUI`, `stalkr`, `master`) are old/inactive.
- Many WIP stashes exist (`git stash list`); don't drop them.

## Environment & commands (`sklejanie_filmu`)

Python 3.12 (`.python-version`), managed with **uv** (`pyproject.toml`, `uv.lock`).

```bash
uv sync                                   # core deps (opencv, click, pydantic, rich, scipy, sympy...)
uv sync --extra yolo-ultralytics          # + torch, ultralytics, lap (YOLO detection/tracking)
uv sync --group dev --group test          # notebook, pandas, pytest
uv sync --group exe                       # pyinstaller (scripts are also built as exe, see docker_files/)
```

`poc/` scripts use top-level imports (`from stitch.rectify...`, `from yolo...`), so **run them from inside `poc/`** (or with `poc` on `PYTHONPATH`):

```bash
cd poc
uv run python render_movie.py -in movie.mp4 -out out.mp4 -mp model.pt -rc rectify.json
uv run python find_frames_with_tags.py -in <movies_dir> -out <out_dir>   # default config: resources/find_frames_with_tags.yaml
```

Tests: few real tests exist; `test/` is mostly ad-hoc scripts and data folders. Run a single test with
`uv run pytest test/stitch/test_RegionOfInterest.py` (with `poc` on `PYTHONPATH`).

Sample data for `examples/` must be downloaded separately (link in `samples/README.md`); `samples/*` is gitignored.

## Architecture

### `owl/` — original streaming framework (Redis-based, legacy)
Pipeline of independent processes communicating through Redis queues (`redis.Redis()` on localhost).
- `module_base.Module` — base class: `python owl/module_X.py config.json [section_name]` reads its section from the JSON config (`input_queue`, `output_queue`, `input_streams`, `params`, timeouts).
- `task.py` (Producer/Consumer of tasks) + `stream_*.py` (`stream_video`, `stream_data`, `stream_composed`) — tasks carry references to per-frame data streams stored in Redis.
- `module_source_*` (cv, dir, m3u8, youtube) → processing modules (`motion_detection`, `perspective_transform`, `plate_detection`, `slice`) → `module_sink_*` (file, win).
- Each `examples/<name>/` has a `config.json` wiring modules by queue names and a `supervisord.conf`/`run.bat` launching one process per module.

### `poc/` — current work (on `sklejanie_filmu`)
A collection of click CLI scripts at `poc/*.py` built on shared packages in `poc/`. Most scripts take `-in/-out` options plus a YAML config whose defaults live in `poc/resources/<script_name>.yaml` (loaded via `io_utils.yaml`).

Main processing chain: **video → rectification → YOLO detection/tracking → frame selection → stitching / speed estimation → OCR of numbers**.
- `stitch/rectify/FrameRectifier.py` — `FrameRectifier` ABC with `RawFrameRectifier` (pickled `mapx`/`mapy` for `cv2.remap`) and `ConfigFrameRectifier` (JSON parameters); configs produced by `make_config*.py`, `make_rectify_lines.py`, `opencv_rectify.py` (chessboard calibration), `rectify_optimalization/`.
- `yolo/` — `YoloDetector` base with `YoloDetectorV5`/`YoloDetectorV8`, `DetectionResult`, YOLO dataset helpers (`YoloDataset`, `make_yolo_dataset.py`, `train_yolo.py`, `eval_yolo.py`). Class names are listed in the YAML configs (container/railcar number variants, bogie, gap…).
- `frame_processing/` — `FrameProcessor` protocol (`frame -> frame`) and batch functions (`rectify_batch_frames`, `detect_batch_frames`) composed by `render_movie.py`/`filter_movie.py`. Heavy deps (torch/ultralytics) are imported lazily inside the branches that need them.
- `stream/` — `Stream` dataclass (loader + rectifier + detector) with loaders, directors and command objects for display/export/transformation.
- `find_frames_with_tags_scripts/` — selecting frames containing tags (YOLO + tracking patience + filtering) and exporting crops.
- `stitch/` — `CarStitcher*` panorama stitching of passing wagons; `stitch/speed/` velocity estimation with regression models.
- `selector/` — Tk labelling GUI (`Selector`) built on Command + Listener patterns (`commands/`, `listeners/`, `gui/`, `saving/` checkpoints); used by `run_label_selector.py`, `select_numbers.py`, `select_frames_with_tags.py`.
- `ocr/` — OCR result types and string/context metrics (`evaluate_ocr.py`, `mmocr_networks.py`, PaddleOCR notebooks).
- `av_wrapper/` — PyAV input/output stream wrapper; `loggers/` — rich-based loggers (`init_rich_info_logger`).
