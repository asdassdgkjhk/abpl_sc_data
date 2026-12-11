# GNSS masks + SC feature data for cloud training

This package ships the data needed to reproduce the latest experiments in
`docs/SC_调参记录.md` (rounds 11 & 12): the single-channel PNG mask images and
the GNSS feature / label CSVs they consume. RGB frames, the LOS/NLOS H5
index, and training code are **not** included here — obtain them from the
full cloud-training bundle if you need a from-scratch run.

- Masks: `masks/` (9,518 PNGs, ordinary git)
- GNSS features & labels: `datasets/feature/...` and `output/...` (two feature
  CSVs are stored with **Git LFS** because they exceed GitHub's 100 MB limit)

## 1. Mask images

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

Pass the cloned `masks` directory to the training script as `--mask-root`:

```bash
python train_dd_direction_pkbd_projection.py \
  --image-source mask \
  --mask-root /path/to/masks_repo/masks \
  ...
```

## 2. GNSS feature & label data (SC rounds 11/12)

These are the exact files referenced by `run_config.json` of SC tuning-record
rounds 11 and 12 (`--train-csv` / `--test-csv` / `--train-valid-epochs-csv` /
`--test-valid-epochs-csv` / `label_rho_csv`). Paths below are relative to the
repo root and mirror the original project layout, so you can point the CLI
straight at them after cloning.

```
datasets/feature/rtd_target_minus_reference/
  features_changsha_20260422_rtd_los_reference_only_train_jiale_weight_f9p_sd_dd_wls.csv   (~138 MiB, LFS)
  features_changsha_20260423_rtd_los_reference_only_train_jiale_weight_f9p_sd_dd_wls.csv   (~148 MiB, LFS)
  changsha_20260422_valid_epoch_keys_level2.csv   (4,393 level-2 valid epochs + header)
  changsha_20260423_valid_epoch_keys_level2.csv   (4,195 level-2 valid epochs + header)
output/sc_rho_labels_axis_parallel_jiale_weight_f9p_sd/
  rho_labels_0422_0423_E_N_U_axis_parallel_jiale_weight_f9p_sd.csv   (9,517 rows; rho_min_ENU label)
```

- The two `features_*.csv` files exceed GitHub's 100 MB per-file limit and are
  stored via **Git LFS** (see `.gitattributes`). The key CSVs and the rho-label
  CSV are small and live in ordinary git, so a plain `git clone` still gets
  them even if LFS is not installed.
- Feature CSV epoch counts: 0422 = 108,645 data rows (4,637 epochs),
  0423 = 119,043 data rows (4,880 epochs) before level-2 filtering.
- Round 11 trains on 0422 (4,393) and tests on 0423 (4,195); round 12 swaps
  the two days. Both use `lambda_theta=20`, axis-parallel `rho_min_ENU`
  labels, and the whitened-observation direction space.

## Clone

The large feature CSVs require Git LFS. On the cloud machine:

```bash
git lfs install          # one-time, per machine
git clone https://github.com/asdassdgkjhk/abpl_sc_data.git sc_data
cd sc_data
# if you cloned before installing lfs, fetch the LFS objects now:
git lfs pull
```

A shallow clone is fine: `git clone --depth 1 https://github.com/asdassdgkjhk/abpl_sc_data.git sc_data`.

> GitHub free-tier LFS includes 1 GiB storage and 1 GiB bandwidth per month.
> This repo uses ~286 MiB of LFS storage; each full clone/pull consumes the
> same amount of LFS bandwidth. If you hit the bandwidth cap, either wait for
> the monthly reset or purchase a GitHub LFS data pack.

## Verify integrity

Masks:

```bash
cd sc_data
python -c "
import csv, hashlib
from pathlib import Path
ok = True
for sha, rel in csv.reader(open('SHA256SUMS.csv', encoding='utf-8')):
    if sha == 'sha256': continue
    h = hashlib.sha256(Path(rel).read_bytes()).hexdigest()
    if h != sha: print('MISMATCH', rel); ok = False
print('SHA256 masks OK' if ok else 'FAILED')
"
```

GNSS feature & label files (run after `git lfs pull` so the LFS objects are
materialized):

```bash
python -c "
import csv, hashlib
from pathlib import Path
ok = True
for sha, rel in csv.reader(open('SHA256SUMS_gnss_features.csv', encoding='utf-8')):
    if sha == 'sha256': continue
    if not Path(rel).exists():
        print('MISSING (run git lfs pull?)', rel); ok = False; continue
    h = hashlib.sha256(Path(rel).read_bytes()).hexdigest()
    if h != sha: print('MISMATCH', rel); ok = False
print('SHA256 gnss OK' if ok else 'FAILED')
"
```
