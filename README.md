# Poleulizer

*A master's project by Giles Lemmon.*

A pipeline that **finds and tracks utility poles in Vermont dashcam footage**. It takes route annotations from VAIL, in which each pole is labeled once, and turns them into a pole-centric dataset: for every physical pole, every street-view frame it appears in and the bounding box that is that pole.

## The problem

VAIL labels each pole only once, at the frame where the vehicle is beside it. In that frame the pole is outside the forward camera's view. Poleulizer therefore works **backwards** through earlier frames:

```
route XML ─► download images ─► pole catalog ─► localization ─► detection ─► matching ─► export / evaluate
```

1. **Catalog:** each labeled pole gets a stable ID from a 9-character geohash of its location.
2. **Localization:** using each frame's GPS position and heading, find the earlier frames where the pole falls inside the camera's field of view, and predict the pixel column where it should appear.
3. **Detection:** run zero-shot [Grounding-DINO](https://huggingface.co/IDEA-Research/grounding-dino-base) ("utility pole") to box every pole in those frames.
4. **Matching:** assign each localized pole to a detected box near its predicted column (pixel gate 225 px, maximum bearing ±18°, minimum detector score 0.3).
5. **Export:** per-pole CSVs and image folders with the matched box highlighted, for the full route and for the subset of frames where a pole is *isolated* (alone in the frame).

## Results

Scored against a hand annotation of the St Johnsbury route (US-5):

| Metric | All poles (763) | Isolated poles (176) |
|---|---|---|
| Detector recall | 97.0% | 99.2% |
| Match precision | 62.3% | 81.7% |
| Match recall | 54.0% | 81.1% |
| Match F1 | 57.8% | 81.4% |

Grounding-DINO finds nearly every visible pole. The hard part is deciding **which** box is which pole when several are in view. When a pole is alone in the frame, matching is reliable (F1 81%). Predicted pole positions land a median of about 53 px from the matched box. Calibrated camera intrinsics would tighten that further and are the natural next step. Full reports: [`reports_for_presentation/`](reports_for_presentation/).

## Running it

```bash
pip install -r requirements.txt
```

All generated data lives **outside** the repository, in `../data/`, which is created on the first run.

1. **Get a route.** Download a route's annotation XML from the [maplyzer annotation tool](https://maplyzer-annotation.vercel.app), or use one of the samples in [`example_routes/`](example_routes/). Put it in `../data/route_annotations/new_routes/`.
2. **Run the full pipeline** from the repository root:
   ```bash
   python3 -m pipelines.onboard_new_routes
   ```
   This creates the data directories, downloads the route's street images, then builds the catalog, localizes, detects, matches and exports. Results go to `../data/routes/<route name>/`, and the exported per-pole folders are in `pole_export/`.
3. **Optional: evaluate.** The first run writes `evaluation/ground_truth_template.csv`. Copy it to `ground_truth.csv`, fill in the correct `true_box_index` for each pole, and re-run to score the matches. You can also score directly with `python3 -m matching.evaluate --batch <route> compare`.

Individual stages can be re-run on an onboarded route with `--batch <route name>`, for example `python3 -m matching.visualize_matches --batch <route>` to overlay matches on a frame. Detection runs on Apple Silicon (MPS) by default; set `DEFAULT_DEVICE` in `detection/detection_util.py` to `"cuda"` or `"cpu"` for other hardware.

## Layout

```
pipelines/onboard_new_routes.py  main entry point: runs every stage for one route
project_setup/                   creates ../data/ directories
scripts/                         image download, pole catalog
localization/                    field-of-view walk-back
detection/                       Grounding-DINO wrapper and bbox cache
matching/                        pole↔box matching, export, evaluation, visualization
dataset_util/, util/             XML parsing, geometry, geohash
config/                          paths and constants
example_routes/                  sample VAIL route annotations
reports_for_presentation/        evaluation reports
```

## AI disclosure

Generative AI was used heavily to write documentation after the relevant code was finished, and the documentation was reviewed after generation. The documentation is extensive so that a future student can take over this work. LLMs were also used for research: understanding APIs that have no documentation, and crawling state websites for needed information. They were also used to generate `requirements.txt`.
