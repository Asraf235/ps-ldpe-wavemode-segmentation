# Data

The raw scans are not in this repository (about 690 MB each). Download them from the dataset link of challenge 1.13
("Data segmentation in force spectroscopy", Nanosurf) on the Microscopy Hackathon 3 Miro board, and put the `.nhf` files in this folder.

- **Dataset (Google Drive):** https://drive.google.com/drive/folders/1unetbnQ4xjkuG20zNpOVhn8xD7q-akBs?usp=drive_link
- **Additional scan (Dropbox):** [`2026-12-16_22-55-11_Mode_Probe_Sample.nhf`](https://www.dropbox.com/scl/fi/y5rot6dfoxrgd1u2g8p30/2026-12-16_22-55-11_Mode_Probe_Sample.nhf?rlkey=6jsbrgm3lrh591qmmci8d90m4&st=lwdazki1&dl=0)

Files used in the analysis (Nanosurf WaveMode NMA, PS–LDPE blend, 512 × 512 px, 612 samples per force curve):

| file | scan size |
|---|---|
| `fast_WNMA_self_adjust_air_PS-LDPE_104.875deg_2026-02-22_19-28-08.nhf` | 20 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_106.0deg_2026-02-22_12-31-40.nhf` | 20 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_95.41176470588235deg_2026-02-22_17-05-32.nhf` | 20 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_106.0deg_2026-02-23_09-00-56.nhf` | 5 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_106.0deg_2026-02-23_12-57-24.nhf` | 5 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_95.41176470588235deg_2026-02-23_11-41-17.nhf` | 5 µm |
| `fast_WNMA_self_adjust_air_PS-LDPE_96.47058823529412deg_2026-02-22_22-28-13.nhf` | 5 µm |

The code reads only files whose name contains `PS-LDPE`, so other scans in this folder are ignored.

## Additional scan
`2026-12-16_22-55-11_Mode_Probe_Sample.nhf` ([Dropbox](https://www.dropbox.com/scl/fi/y5rot6dfoxrgd1u2g8p30/2026-12-16_22-55-11_Mode_Probe_Sample.nhf?rlkey=6jsbrgm3lrh591qmmci8d90m4&st=lwdazki1&dl=0)), a further WaveMode scan of a different polymer material coated on a silicon (Si) substrate, for testing the analysis on new data.
It is not used in the notebooks (its name does not contain `PS-LDPE`); analyse it with
`python analysis/analyze_scan.py data/2026-12-16_22-55-11_Mode_Probe_Sample.nhf` (see `agent.md`).
