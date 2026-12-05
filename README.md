# CapVLA Captions

32,304 machine-generated English captions paired by original image path with GID (10,477), Potsdam (19,573), and Vaihingen (2,254) 512 x 512 image crops.

## Splits
| Dataset | Train | Validation | Test |
|---|---:|---:|---:|
| GID | 8672 | 1805 | 0 |
| Potsdam | 10051 | 2116 | 7406 |
| Vaihingen | 1811 | 227 | 216 |

## Files and matching
Each dataset JSONL contains one record per image. `id` is dataset plus original relative path; `image` is relative to that dataset root. Preserve split directories when matching files. Captions are complete original model outputs after special-token removal and trimming. `protocol.json` records exact prompts, model revision and generation settings.

## Generation and limitations
Qwen3-VL-8B-Instruct revision 0c351dd01ed87e9c1b53cbc748cba10e6187ff3b; BF16, greedy decoding, seed 2026, maximum 192 new tokens. Batch size changed from 8 to 64 after throughput testing. Vaihingen retains original IRRG channel order. Captions were generated on 2026-12-03.

These are synthetic descriptions, not human-verified ground truth. All 32,304 records are nonempty and ended normally. 172 captions fall outside the requested 45-65 words and are retained with flags. Sixty image-caption pairs were spot-checked for association, prompt and channel handling; this does not establish factual accuracy of every description. Caption hallucinations and out-of-ontology mentions remain possible. No downstream segmentation improvement is claimed by this release.

One damaged GID PNG (train/images/GF2_PMS1__L1A0000647768-MSS1_label_y2048_x1024.png) was reconstructed from overlapping neighboring crops of the same scene. Independent horizontal and vertical reconstructions matched pixel-for-pixel. Its original filename remains the pairing key.

## Original imagery and attribution
This release contains caption annotations and image identifiers only. Original images and segmentation labels are not distributed. Researchers must obtain source imagery under the original providers' terms and reproduce the corresponding crops. The crop identifiers encode source scene and crop coordinates. Matching requires the corresponding prepared 512 x 512 crops; arbitrary alternative splits are not interchangeable.

- GID: https://x-ytong.github.io/project/GID.html
- Potsdam: https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/2d-sem-label-potsdam.aspx
- Vaihingen: https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/2d-sem-label-vaihingen.aspx
- Caption model: https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct

Please cite the original datasets and model as well as this annotation release. The caption annotations and documentation are released under CC BY 4.0 to the extent of the maintainer's rights. This license does not cover source images, labels, model weights, or third-party material. Maintainer: sdauscg-create. See CITATION.cff for a dataset citation.

## Quick start
```python
import json
from pathlib import Path
root = Path("/path/to/GIDDataset")
for line in open("gid.jsonl", encoding="utf-8"):
    item = json.loads(line)
    image_path = root / item["image"]
    caption = item["caption"]
```
