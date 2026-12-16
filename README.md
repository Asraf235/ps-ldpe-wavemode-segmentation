# Microscopy Hackathon 2026 – Project 1.13: data segmentation in force spectroscopy

Segmenting Nanosurf **WaveMode nanomechanical (WM-NMA)** maps of a **PS–LDPE polymer blend** into regions and estimating how many materials are present.
7 scans (512 × 512 px, one 612-sample force curve per pixel; 20 µm and 5 µm; file names labelled 95.4–106 °C), forward and backward.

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

Python for `analyze_scan.py`: numpy, scipy, scikit-learn, matplotlib, pyfive.
