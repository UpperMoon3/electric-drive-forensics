# electric-drive-forensics

Code and data for:

> O. Konakbayev, L. Rzayeva, M. Beisenbi, M. Shayakhmetov, K. Kayisli.
> **Record Integrity in Industrial Control Systems: Visibility Envelopes and Channel Cross-Checks
> for Forensic Reconstruction of Sensor and Actuator Discrepancies.**
> Submitted to *Information* (MDPI), manuscript `information-4757680`.

Preserved sensor, command and actuator records of an electric drive are treated as digital
evidence. Established residual generators are compared with independent channel cross-checks to
establish which channels disagree, when the disagreement began and ended, and what the records
cannot show.

## Contents

Both archives are attached to the [latest release](../../releases/latest).

| Archive | Size | Contents |
|---|---|---|
| `Electric_Drive_Forensics_Code_S1_revised.zip` | 17 MB | simulator, residual generators, experiment drivers, analysis scripts, unit tests, calibration files, 2250 per-episode JSON reports, result tables and figures, draw.io sources, SHA-256 manifests |
| `Electric_Drive_Forensics_Data_S1.zip` | 338 MB | 2250 observation records (`observations/*.npz`), 2250 simulator-truth records (`truth/*.npz`), `evidence_manifest.json` |

## Reproducing

Python 3.10 or later with numpy, scipy, pandas and matplotlib; versions are pinned in
`requirements_v3.txt` inside the code archive.

    python run_v3.py --output results_v3 --workers 7
    python stress_v3.py results_v3
    python envelope_v3.py results_v3
    python extension_v3.py results_v3 results_v3/extension 7
    python analysis_v3.py results_v3
    python analysis_ext_v3.py results_v3
    python -m unittest discover -s tests -v

`run_v3.py` regenerates the entire contents of Data S1 from the seeds listed in the manuscript, so
the data archive is a convenience rather than a requirement. On an 8-core machine the run takes
about 95 seconds.

### Verification

The observation records are reproducible bit for bit. Each of the 2250 per-episode reports carries
the SHA-256 digest of the record it was derived from, and `evidence_manifest.json` lists all 2250
digests. After a fresh `run_v3.py` on a different machine, all 2250 digests matched the archived
reports and `metrics.csv` was byte-identical to the archived copy.

## External datasets

The two recorded datasets are public and are not redistributed here:

- HAI 21.03 industrial control testbed: https://github.com/icsdataset/hai (folder `hai-21.03`)
- Paderborn "Electric Motor Temperature": https://www.kaggle.com/datasets/wkirgsn/electric-motor-temperature (file `measures_v2.csv`)

The transfer studies take the path to these files as a command-line argument; see the README inside
the code archive for the exact invocations.
