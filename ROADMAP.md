# Mapa repozytorium Onyks OWL

System rozpoznawania i lokalizacji pojazdów szynowych: wykrywanie wagonów/kontenerów na nagraniach z kamer, prostowanie obrazu, sklejanie panoram wagonów, pomiar prędkości oraz OCR numerów.

> **Uwaga o gałęziach:** ten plik leży na `main`, ale **aktualny kod rozwijany jest na gałęzi `sklejanie_filmu`** (90+ commitów przed `main`). Sekcje oznaczone 🟢 opisują `sklejanie_filmu`, sekcje 🔵 — stan obecny na `main` (i nadal na `sklejanie_filmu`).
> Podgląd pliku z innej gałęzi bez przełączania: `git show sklejanie_filmu:<ścieżka>`.

## Spis treści
1. [Gałęzie](#gałęzie)
2. [Katalogi najwyższego poziomu](#katalogi-najwyższego-poziomu)
3. [owl/ — framework strumieniowy (Redis)](#owl--framework-strumieniowy-redis-)
4. [examples/ — gotowe pipeline'y owl](#examples--gotowe-pipeline-y-owl-)
5. [poc/ — skrypty (CLI)](#poc--skrypty-cli-)
6. [poc/ — pakiety](#poc--pakiety-)
7. [Typowy przepływ pracy](#typowy-przepływ-pracy-)
8. [Środowisko](#środowisko-)

---

## Gałęzie

| Gałąź | Status | Zawartość |
|---|---|---|
| `sklejanie_filmu` | **aktywna** | uv/`pyproject.toml`, pełny `poc/` (prostowanie, YOLO, sklejanie, prędkość, OCR, GUI do etykietowania), `test/` |
| `main` | stara baza (2023) | `owl/`, `examples/`, `scripts/`, pierwsze prototypy w `poc/` |
| `select-numbers/1.0.0`, `select-frames/1.1.0` | feature (2024) | GUI do zaznaczania numerów / klatek — wmergowane do `sklejanie_filmu` |
| `yolo_skrypty`, `prostowanie_linie_kropki` | nieaktywne (2023) | wczesne skrypty YOLO i prostowania po liniach/kropkach |
| `origin/hubert`, `adam`, `MikeD`, `PaulM`, `Marcin`, `GUI`, `stalkr`, `master`, `pillow_simd` | archiwalne (2021–2022) | prace poszczególnych autorów nad frameworkiem `owl` |

Stashe (`git stash list`) zawierają sporo niezapisanych prac z `sklejanie_filmu` — nie usuwać bez przejrzenia.

## Katalogi najwyższego poziomu

| Ścieżka | Opis |
|---|---|
| 🔵 `owl/` | Framework przetwarzania strumieni wideo: moduły-procesy połączone kolejkami Redis |
| 🔵 `examples/` | Konfiguracje pipeline'ów `owl` (JSON + supervisord) |
| 🔵 `scripts/` | Narzędzia pomocnicze: kalibracja kamery, ręczne zaznaczanie trapezu/wielokąta |
| 🔵 `samples/` | Dane przykładowe (ignorowane przez git) — link do pobrania w `samples/README.md` |
| 🔵/🟢 `poc/` | Proof-of-concept: na `sklejanie_filmu` główna baza kodu (skrypty CLI + pakiety) |
| 🟢 `test/` | Testy i skrypty testowe (na `main` widoczne tylko jako nieśledzone) |
| 🟢 `pyproject.toml`, `uv.lock`, `.python-version` | Projekt uv, Python 3.12 |
| 🟢 `.run/` | Konfiguracje uruchomieniowe PyCharm |
| `.vscode/launch.json` | Konfiguracje debugowania VS Code (m.in. `module_perspective_transform`) |
| `docker_files/` (nieśledzone) | `PaddleOCR.Dockerfile`, `PyInstaller.Dockerfile` |

## owl/ — framework strumieniowy (Redis) 🔵

Każdy moduł to osobny proces: `python owl/module_X.py config.json [nazwa_sekcji]`. Moduł czyta swoją sekcję z JSON (`input_queue`, `output_queue`, `input_streams`, `params`, timeouty) i komunikuje się przez Redis na localhost.

| Plik | Rola |
|---|---|
| `module_base.py` | Klasa bazowa `Module` — wczytanie konfiguracji, połączenie z Redis, pętla zadań |
| `task.py` | `Producer`/`Consumer` zadań w kolejkach Redis |
| `stream_base.py`, `stream_video.py`, `stream_data.py`, `stream_composed.py` | Strumienie danych powiązane z zadaniem (klatki wideo, metadane) |
| `module_source_cv.py` | Źródło: kamera/plik przez OpenCV |
| `module_source_dir.py` | Źródło: katalog z obrazami |
| `module_source_m3u8.py` | Źródło: strumień HLS (m3u8) |
| `module_source_youtube.py` | Źródło: YouTube |
| `module_motion_detection.py` | Detekcja ruchu / pociągu |
| `module_perspective_transform.py` + `perspective/` | Transformacja perspektywy (trapez → prostokąt) |
| `module_plate_detection.py` | Sprawdzanie obecności tablicy z numerem wagonu |
| `module_slice.py` | Wycinanie fragmentów klatek |
| `split.py`, `join.py` | Rozdzielanie / łączenie kolejek zadań |
| `module_sink_win.py` | Ujście: wyświetlanie w oknie |
| `module_sink_file.py` | Ujście: zapis do pliku |
| `join_frames_to_video.py` | Samodzielny skrypt: sklejenie klatek w film |

## examples/ — gotowe pipeline'y owl 🔵

Każdy katalog zawiera `config.json` (moduły połączone nazwami kolejek), `supervisord.conf` (jeden proces na moduł) i `run.bat`. Wyniki trafiają do `tmp/` / `out/` (ignorowane).

`camera_view`, `dir_view`, `file_view`, `file_file`, `m3u8_view`, `webstream_view`, `youtube_view`, `multiple_sources`, `motion_detection`, `perspective_transform`, `plate_detection`, `slicer`, `split`.

## poc/ — skrypty (CLI) 🟢

Skrypty uruchamia się **z katalogu `poc/`** (importy typu `from stitch...`). Większość używa `click` (`-in/-out` itd.); domyślne konfiguracje YAML leżą w `poc/resources/<nazwa_skryptu>.yaml`.

### Prostowanie obrazu (rektyfikacja)
| Skrypt | Opis |
|---|---|
| `make_config.py` | Interaktywne (suwaki OpenCV) dobieranie parametrów `ConfigFrameRectifier` |
| `make_rectify_lines.py` | GUI do zaznaczania linii/punktów na klatce → JSON z liniami |
| `make_config_from_lines.py` | Optymalizacja konfiguracji prostowania na podstawie zaznaczonych linii |
| `opencv_rectify.py` | Prostowanie metodami OpenCV z optymalizacją (multiprocessing) |
| `generate_chessboard.py` | Generowanie obrazu szachownicy do kalibracji |
| `calibrate.py` | Kalibracja kamery szachownicą |
| `play_rectify.py` | Podgląd wyprostowanego wideo/obrazu |
| `rectify_video.py` | Zapis wyprostowanego filmu |
| `rectify.ipynb`, `rectify_by_dots.ipynb` | Notebooki z eksperymentami prostowania |

### Wideo — odtwarzanie i przetwarzanie
| Skrypt | Opis |
|---|---|
| `render_movie.py` | Renderowanie filmu z prostowaniem i/lub detekcją YOLO (`FrameProcessor`) |
| `trim_movie.py` | Przycinanie filmu po numerach klatek (PyAV) |
| `movie_to_frames.py` | Eksport klatek filmu (opcjonalnie wyprostowanych) |
| `play_frametime.py`, `play_frametime_av.py` | Pomiar czasu klatek (OpenCV / PyAV) |
| `play_movie_with_bounding_boxes.py` | Odtwarzanie z ramkami detekcji (pakiet `stream`) |

### YOLO — detekcja, tracking, datasety
| Skrypt | Opis |
|---|---|
| `play_yolo.py` | Detekcja/tracking YOLO na pojedynczym źródle → zapis obrazu |
| `play_tracking.py` | Podgląd trackingu YOLOv8 na filmie |
| `detect_multiple_photos.py` | Detekcja na katalogu zdjęć |
| `find_frames_with_tags.py` | Wyszukiwanie w filmach klatek z tagami (numerami) + eksport wycinków |
| `make_yolo_dataset.py` | Budowa datasetu YOLO z obrazów i etykiet Darknet |
| `filter_yolo_dataset.py` | Filtrowanie datasetu modelem |
| `check_yolo_dataset.py` | Przegląd/poprawa etykiet datasetu w GUI `selector` |
| `train_yolo.py`, `eval_yolo.py` | Trening i ewaluacja (ultralytics) |

### Etykietowanie (GUI `selector`)
| Skrypt | Opis |
|---|---|
| `select_frames_with_tags.py` | Wybór klatek z tagami z wyników `find_frames_with_tags.py` |
| `select_numbers.py` | Zaznaczanie/wpisywanie numerów na wycinkach (dataset OCR) |
| `run_label_selector.py` | Ogólne etykietowanie katalogu obrazów |

### Sklejanie i prędkość
| Skrypt | Opis |
|---|---|
| `play_stitch.py` | Sklejanie wagonów w panoramę + eksport prędkości do CSV |
| `measure_raw_speed.py` | Pomiar prędkości z kolejnych klatek |
| `measure_speed_with_estimators.py` | Pomiar prędkości estymatorami (szkic) |
| `speed_analyse.py`, `speed_analyse.ipynb` | Analiza metod regresji prędkości (konfiguracja YAML) |

### OCR
| Skrypt | Opis |
|---|---|
| `evaluate_ocr.py` | Ewaluacja wyników OCR (metryki tekstowe) |
| `mmocr_networks.py` | Uruchamianie sieci MMOCR |

### Eksperymenty / jednorazowe
`deblur/`, `deconv/`, `test_blur_recognition.ipynb` (rozmycie), `vcam/`, `vcam_test.py` (wirtualna kamera), `disort_test.py`, `save_images.py` (podgląd/zapis z kamery RTSP), `mp_queues.py` (test multiprocessing).

## poc/ — pakiety 🟢

| Pakiet | Zawartość |
|---|---|
| `stitch/rectify/` | `FrameRectifier` (ABC), `RawFrameRectifier` (pickle `mapx`/`mapy` → `cv2.remap`), `ConfigFrameRectifier` (parametry JSON), `RectificationConfig` |
| `stitch/` | `CarStitcherRoi`, `CarStitcherFullFrame`, `CarStitcherDelayed` — sklejanie panoram wagonów |
| `stitch/speed/` | `VelocityEstimator`, `CarSpeedEstimator`, `VelocityFromFrames`, `regression/` (Lstsq, Mean, Median, Ols, FilterError) |
| `rectify_lines/` | Okno OpenCV i zdarzenia dla `make_rectify_lines.py` |
| `rectify_optimalization/` | Funkcje celu, metody (Std, Distance), selektory punktów i typów linii do optymalizacji prostowania |
| `yolo/` | `YoloDetector` → `YoloDetectorV5`/`YoloDetectorV8`, `DetectionResult`, `YoloDataset`, `YoloFormat` |
| `frame_processing/` | Protokół `FrameProcessor`, `BatchProcessor`, `rectify_batch_frames`, `detect_batch_frames` |
| `stream/` | `Stream` (loader + rectifier + detektor), `loaders/`, `directors/`, `commands/` (detekcja, wyświetlanie, eksport, transformacje) |
| `find_frames_with_tags_scripts/` | Przetwarzanie klatek, filtrowanie (`tracking_patience`, batch/detections), eksportery, format wyjściowego JSON |
| `selector/` | GUI Tk do etykietowania: `Selector`, `commands/` (wzorzec Command), `listeners/` (Observer), `gui/` (okno, komponenty), `saving/` (checkpointy) |
| `ocr/` | `OcrResult`, mapowania, metryki tekstowe i kontekstowe |
| `speed_analyse_scripts/` | Pomiary, timery, widoki metod regresji dla analizy prędkości |
| `display/` | Rysowanie (punkty, prostokąty, ROI, style OpenCV), `plots/` |
| `io_utils/` | CSV, YAML (`init_options`), operacje na katalogach |
| `opencv_tools/` | Generatory obrazów (wideo/katalog), transformacje obrazów |
| `av_wrapper/` | Wrapper PyAV: `InputStream`, `OutputStream` |
| `configs/` | Modele konfiguracji (`FilterMovieConfig`, `OpencvRectifyConfig`) |
| `loggers/` | Loggery oparte o `rich` (`init_rich_info_logger`) |
| `ipywidgets_components/` | Komponenty do notebooków |
| `resources/` | Domyślne konfiguracje YAML skryptów, obrazy testowe, klatki przykładowe |

## Typowy przepływ pracy 🟢

```
nagranie (.mp4)
  │
  ├─ trim_movie.py ──────────────── przycięcie
  ├─ make_rectify_lines.py ─▶ make_config_from_lines.py / opencv_rectify.py ─▶ konfiguracja prostowania
  │
  ├─ find_frames_with_tags.py ──── YOLO + tracking → klatki z numerami
  │     └─ select_frames_with_tags.py / select_numbers.py ─▶ dataset (YOLO / OCR)
  │           └─ make_yolo_dataset.py ─▶ train_yolo.py ─▶ eval_yolo.py
  │
  ├─ play_stitch.py / speed_analyse.py ─▶ panorama wagonów, prędkość (CSV)
  ├─ render_movie.py ──────────────── film z prostowaniem i detekcjami
  └─ evaluate_ocr.py / mmocr_networks.py ─▶ OCR numerów
```

## Środowisko 🟢

```bash
uv sync                                  # zależności podstawowe
uv sync --extra yolo-ultralytics         # torch, ultralytics, lap
uv sync --group dev --group test         # notebook, pandas, pytest
uv sync --group exe                      # pyinstaller

cd poc
uv run python <skrypt>.py --help
```

Framework `owl/` wymaga lokalnego serwera Redis i `supervisord` (uruchamianie przez `examples/<nazwa>/run.bat`).
