# GNSS semantic mask images for cloud training

This package contains only the single-channel PNG mask images used by the
Jiale F9p-SD DD-WLS PKBD-projection model runs. It intentionally excludes
RGB frames, feature CSVs, H5 index files, and training code — those are
provided by the full cloud-training bundle. Only the masks are shipped here
so they can be cloned quickly on a cloud instance.

## Contents

- Mask root: `masks/`
- Images: **9,518** PNG files (single-channel, grayscale three-class)
- Source mask encoding: `raw_epoch_frames_mask255_160_80_0`
- Total on-disk size: **55,970,804 bytes** (~53.4 MiB)
- SHA-256 manifest: `SHA256SUMS.csv` (columns: `sha256,relative_path`;
  paths relative to the repo root, forward slashes, sorted)

### Layout (preserve exactly)

```
masks/
  20260422_09444408/panorama_masks/   (377)
  20260422_09525300/panorama_masks/   (7)
  20260422_09535502/panorama_masks/   (4253)
  20260423_09025315/panorama_masks/   (4268)
  20260423_10144359/panorama_masks/   (613)
```

The per-run `<timestamp>` directory names, the `panorama_masks`
subdirectory, and the original file modification times are part of the data
contract — keep them intact.

## Usage

After cloning, pass the cloned `masks` directory to the training script as
`--mask-root`:

```bash
git clone <this-repo-url> masks_repo
python train_dd_direction_pkbd_projection.py \
  --image-source mask \
  --mask-root /path/to/masks_repo/masks \
  ...
```

`--mask-root` resolves each mask as
`<mask-root>/<run_name>/panorama_masks/<frame>_mask.png`. The frame index
itself comes from the full bundle's `--image-root` (`epoch_images.csv`) and
`--h5-dir`; this package supplies only the mask pixels.

## Verify integrity

```bash
cd masks_repo
python -c "
import csv, hashlib
from pathlib import Path
ok = True
for sha, rel in csv.reader(open('SHA256SUMS.csv', encoding='utf-8')):
    if sha == 'sha256':
        continue
    h = hashlib.sha256(Path(rel).read_bytes()).hexdigest()
    if h != sha:
        print('MISMATCH', rel); ok = False
print('SHA256 OK' if ok else 'FAILED')
"
```
