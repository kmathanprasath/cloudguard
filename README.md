# CloudGuard v1

An AI-powered cloud threat detection system that fuses multi-source security logs, detects anomalies using machine learning, maps threats to MITRE ATT&CK TTPs, enriches alerts with NVD CVEs, and uses Claude as an automated SOC analyst for plain-English alert triage.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                      Data Ingestion                         │
│  AWS CloudTrail ──┐                                         │
│  BETH (K8s)    ───┼──► Unified Log Schema (CSV)            │
│  Linux Auth    ──┘                                          │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                   Feature Engineering                        │
│  hour, day_of_week, is_offhours, is_failed,                 │
│  is_rare_ip, user_enc, action_enc, action_count_1h          │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│              Isolation Forest (Primary Detector)            │
│              AUROC: 0.8935 | contamination: 0.00254         │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│              MITRE ATT&CK TTP Mapping + NVD CVE Enrichment  │
│  T1110 Brute Force | T1530 Cloud Enumeration                │
│  T1078 Privilege Escalation | T1485 Data Destruction        │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│              Claude SOC Analyst (claude-3 via API)          │
│  → Plain-English explanation of the anomaly                 │
│  → Attack technique identification                          │
│  → Recommended responder action                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Features

- Multi-source log fusion across AWS CloudTrail, BETH (K8s syscalls), and Linux SSH auth logs
- Anomaly detection using Isolation Forest (unsupervised, handles class imbalance well)
- MITRE ATT&CK TTP mapping with 4 rule-based detectors
- NVD CVE enrichment via the NIST API for flagged events
- Claude-powered SOC analyst that returns structured JSON: explanation, attack technique, and recommended action
- Threshold tuning grid search to optimize Precision / Recall / F1

---

## Datasets

| Source | Dataset | Description |
|---|---|---|
| AWS CloudTrail | [flaws.cloud logs](http://summitroute.com/downloads/flaws_cloudtrail_logs.tar) | Real-world misconfigured AWS environment logs |
| K8s / Syscalls | [BETH Dataset (Kaggle)](https://www.kaggle.com/datasets/katehighnam/beth-dataset) | Labelled Linux kernel syscall logs with `evil` column |
| Linux Auth | [LogHub Linux_2k.log](https://github.com/logpai/loghub/tree/master/Linux) | Real SSH authentication logs with brute-force patterns |

---

## Model Performance

| Model | AUROC | Notes |
|---|---|---|
| Isolation Forest | 0.8935 | Primary detector, n_estimators=200, contamination=0.005 |
| LSTM Autoencoder | ~0.49 | Experimental only, not used in final pipeline |

Best threshold sweep result (Isolation Forest):

```
Threshold    Precision    Recall     F1         Flagged
0.60         best values found via grid search across 0.5 → 0.95
```

---

## Project Structure

```
CloudGuard_v1.ipynb     # Main notebook — run top to bottom in Colab
requirements.txt        # Python dependencies
README.md
.gitignore
```

### Notebook Sections

| Cells | What it does |
|---|---|
| 0 | Install dependencies |
| 1–5 | Download datasets (CloudTrail, BETH, Linux auth) |
| 6–8 | Parse each source into unified schema |
| 9–11 | Fuse sources, engineer features, train/test split |
| 12–20 | Label fixing, data validation, re-runs |
| 21–23 | Train Isolation Forest, evaluate, threshold tuning |
| 24–28 | LSTM Autoencoder (experimental) |
| 29 | Finalize models |
| 30 | NVD CVE enrichment function |
| 31 | MITRE ATT&CK TTP mapping rules |
| 32–33 | Claude SOC analyst setup |
| 34 | End-to-end test: DeleteBucket at 3AM from foreign IP |

---

## Setup

This project runs on **Google Colab** with a T4 GPU (Runtime → Change runtime type → T4 GPU).

### 1. Add Colab Secrets

Click the key icon in the Colab left sidebar (Secrets) and add:

| Secret Name | Where to get it |
|---|---|
| `KAGGLE_USERNAME` | Your Kaggle username from [kaggle.com/settings](https://www.kaggle.com/settings) |
| `KAGGLE_KEY` | Kaggle API key — kaggle.com/settings → API → Create New Token |
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) → API Keys |

### 2. Open in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

Upload `CloudGuard_v1.ipynb` and run cells top to bottom.

### 3. Install dependencies (Cell 0)

```bash
pip install anthropic scikit-learn tensorflow keras pandas numpy
pip install fastapi uvicorn requests python-dotenv kaggle mitreattack-python
```

---

## Example Output

```
TTP detected: T1485 — Data Destruction
CVEs found: 3

=== Claude SOC Analysis ===
Explanation   : DeleteBucket was called at 3:14 AM from an IP not previously
                seen in this account, targeting the production backup bucket.
                This combination of off-hours timing, rare source IP, and
                destructive action is a strong indicator of compromised credentials.

Attack Tech   : T1485 - Data Destruction (MITRE ATT&CK)

Action        : Immediately revoke the admin IAM credentials, enable S3 versioning
                and MFA delete on all buckets, and review CloudTrail for any
                prior reconnaissance activity from 103.21.44.18.
```

---

## Security

No credentials are hardcoded in this notebook. All secrets are loaded at runtime via `google.colab.userdata` — see Setup above. Never commit API keys to source control.

---

<<<<<<< HEAD
## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Mathanprasath K

You are free to use, modify, and distribute this project, but you must include the original copyright notice and give credit to the author.

---

=======
>>>>>>> a5e2fe2c5b8a75770b5a082b22b8bc8460f544c2
## Tech Stack

- Python 3.12
- scikit-learn (Isolation Forest)
- TensorFlow / Keras (LSTM Autoencoder)
- Anthropic Claude API
- mitreattack-python (MITRE ATT&CK)
- NIST NVD REST API (CVE enrichment)
- pandas, numpy
- Google Colab (T4 GPU)
