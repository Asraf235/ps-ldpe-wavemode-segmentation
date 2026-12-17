# Microscopy Hackathon 2026 – Project 1.13: data segmentation in force spectroscopy

Segmenting Nanosurf **WaveMode nanomechanical (WM-NMA)** maps of a **PS–LDPE polymer blend** into regions and estimating how many materials are present.
7 scans (512 × 512 px, one 612-sample force curve per pixel; 20 µm and 5 µm; file names labelled 95.4–106 °C), forward and backward.

## Sample: PS–LDPE polymer blend
A blend of two immiscible polymers, so it phase-separates into domains of one polymer inside a matrix of the other.

| | polystyrene (PS) | low-density polyethylene (LDPE) |
|---|---|---|
| structure | amorphous, glassy | semicrystalline: crystalline lamellae in an amorphous matrix, branched chains |
| glass transition T_g | ≈ 100 °C | ≈ −120 to −100 °C |
| melting T_m | none | ≈ 105–115 °C |
| Young's modulus (room temperature) | ≈ 3 GPa | ≈ 0.1–0.3 GPa |
| expected in WaveMode maps | stiffer, less dissipative | softer, more dissipative; lamellae can appear as thin stiffer lines |

These are typical literature values, not measured here. The blend ratio and the polymer grades are not given in the dataset.

**In these scans:** the minority phase (droplets and larger domains, 8–34 % of the image) is stiffer than the matrix and is assigned to PS; the matrix to LDPE.
The thin fibres inside the matrix of the 95–96.5 °C scans are consistent with LDPE crystalline lamellae: they are stiffer and less dissipative than their surroundings
and almost disappear at 106 °C, inside the LDPE melting range. The file names give a value in "deg" (95.4–106) that is read as the sample temperature in °C;
the files themselves do not record it, so this is not confirmed.

**Measurement:** Nanosurf WaveMode NMA in air at 4.9 kHz, MikroMasch SelfAdjust-Air probe (calibrated spring constant ≈ 0.31 N/m, resonance ≈ 78 kHz),
612 samples per force curve, 512 × 512 pixels, 20 µm and 5 µm scans.

## Results (short)
* **Two phases** (droplets/domains vs matrix): GMM-silhouette gives k = 2 in all 14 scans; 11 phase segmentation methods and 4 fibre detectors compared.
* **Fibre network** inside the matrix of the 5 µm, 95–96.5 °C scans (~24–25 % of the matrix), essentially absent at 106 °C (≤ 2.4 %).
  Found with a label-free segment-level GMM on Hessian ridge segments; reproducible between scan directions.

## Contents
| path | content |
|---|---|
| `analysis/PS_LDPE_WaveMode_segmentation.ipynb` | main analysis notebook: force curves, features, phase segmentation, number of materials |
| `analysis/Segmentation_method_comparison.ipynb` | 11 phase methods, artifact fixes, consensus map, 4 fibre methods, three complete pipelines side by side |
| `analysis/segmentation_results/` | result figures and tables: one segmentation figure and class table per scan, `summary.csv`, method-comparison and fibre figures |
| `agent.md` | instructions for a local-model agent (text model + vision model) that interprets a new scan |
| `analysis/analyze_scan.py` | the agent's tool: analyses one `.nhf` scan of any size and writes `summary.json` and figures (`python analysis/analyze_scan.py <scan.nhf>`) |
| `analysis/nhf_reader.py` | reads `.nhf` (HDF5) files with pyfive, needed by `analyze_scan.py` |
| `data/README.md` | where to download the raw data |

The notebooks are saved with all their outputs, so they can be read here directly. The supporting code the notebooks import is not part of this repository.

## Data
The raw `.nhf` files are not in the repository (~690 MB each). Download them from the challenge dataset
([Google Drive](https://drive.google.com/drive/folders/1unetbnQ4xjkuG20zNpOVhn8xD7q-akBs?usp=drive_link));
[`data/README.md`](data/README.md) lists the files.
An additional scan (a different polymer material coated on a Si substrate) for testing the agent is on [Dropbox](https://www.dropbox.com/scl/fi/y5rot6dfoxrgd1u2g8p30/2026-12-16_22-55-11_Mode_Probe_Sample.nhf?rlkey=6jsbrgm3lrh591qmmci8d90m4&st=lwdazki1&dl=0).

Python for `analyze_scan.py`: numpy, scipy, scikit-learn, matplotlib, pyfive.
