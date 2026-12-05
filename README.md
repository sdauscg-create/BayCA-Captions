# BayCA Captions

32,304 machine-generated English caption annotations for GID (10,477), Potsdam (19,573), and Vaihingen (2,254).

## Files and matching

Download `caption_annotations.zip`, or use `gid.jsonl`, `potsdam.jsonl`, and `vaihingen.jsonl` directly. Only caption annotations and matching metadata are included.

Each caption describes a 512 x 512 region of a source scene, rather than the entire original tile. To locate that region in the official dataset, use these fields:

| Field | Meaning |
|---|---|
| `source_scene` | Original scene/tile identifier |
| `source_image_basename` | Expected official source-image filename (see naming notes below) |
| `source_bands` | RGB for GID/Potsdam; original IRRG order for Vaihingen |
| `crop_box_xyxy` | Pixel box [left, top, right, bottom], zero-based, right/bottom exclusive |
| `caption` | English description of this region |
| `id`, `image`, `split` | Provenance keys from our prepared crops; these are not official original-image paths or official splits |

Coordinates use the upper-left origin: x increases rightward and y downward. Match the original scene first, then extract the listed box without resizing or reordering channels. Border crops may extend past the original tile and contain black padding. Do not assign a regional caption to the whole source scene.

Source filename conventions: GID uses its GF2 scene identifier with the preparation-only `_label_y..._x...` or `_y..._x...` suffix removed; Potsdam uses `top_potsdam_<tile>_RGB.tif`; Vaihingen uses `top_mosaic_09cm_area<area>.tif`. Archive folder names, capitalization and extensions may differ; match by scene identifier when necessary.

The source-scene names and pixel boxes were parsed and checked for all 32,304 prepared filenames. The official full-resolution originals are not stored in this release workspace, so source-to-crop pixel equality has not been independently verified. The explicit mapping makes that distinction visible instead of presenting prepared paths as original paths.

## Original datasets

Obtain the source imagery directly from the providers under their terms:

- [GID](https://x-ytong.github.io/project/GID.html)
- [Potsdam](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/2d-sem-label-potsdam.aspx)
- [Vaihingen](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/2d-sem-label-vaihingen.aspx)

## Usage

```python
import json
from PIL import Image

item = json.loads(open("potsdam.jsonl", encoding="utf-8").readline())
source = Image.open("/path/to/originals/" + item["source_image_basename"])
region = source.crop(tuple(item["crop_box_xyxy"]))
caption = item["caption"]
```

## Citation and license

See `CITATION.cff` for the dataset citation. Please also cite the original datasets and [Qwen3-VL](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct). Caption annotations and documentation are available under CC BY 4.0 to the extent of the maintainer's rights; source imagery, labels and model weights retain their respective terms. Maintainer: sdauscg-create.
