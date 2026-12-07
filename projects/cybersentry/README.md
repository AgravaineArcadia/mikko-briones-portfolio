[← Back to portfolio](../../README.md)

# CyberSentry – Anomaly-Based Network Intrusion Detection System

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Isolation%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Tkinter](https://img.shields.io/badge/UI-Tkinter-informational)
![Type](https://img.shields.io/badge/project-undergraduate%20thesis-blue)
![Group](https://img.shields.io/badge/group-project-blue)

**Research title:** *Using MAD-GAN to Enhance the Detection of an Anomaly-Based Network Intrusion Detection System*

CyberSentry is a Python desktop application (Tkinter) that captures network traffic, builds per-connection flow features, and scores each flow with a **MAD-GAN-based anomaly detector** (GAN generator reconstruction + Isolation Forest). Models are trained in Google Colab on the **TON_IoT** network dataset; the desktop application performs **inference only**.

The project includes the detection application, an offline evaluation and reporting module, a labelled-replay demo, a safe traffic simulator for lab testing, and a set of experiments that measure – honestly – how a model trained on TON_IoT behaves on ordinary laptop traffic.

> This repository contains documentation and sanitized screenshots only. Source code, trained models and datasets are not included.

---

## Results at a Glance

| Question | Answer | Evidence |
|---|---|---|
| Does the model separate normal and attack records in TON_IoT? | **Yes.** Test split (154,939 records): accuracy 96.2 %, recall 96.3 %, false-positive rate 5.5 %, ROC-AUC 0.979 | In-app offline evaluation, recomputed from the deployed model |
| Is it better than the original baseline (LSTM autoencoder + Isolation Forest)? | **Lower false-positive rate** (5.5 % vs 10.4 %) and higher ROC-AUC (0.979 vs 0.975) on the same split design | Colab notebooks + in-app evaluation |
| Does the GAN discriminator add measurable value? | **Not measurably** in a 3-seed ablation: MAD-GAN mean F1 0.9795 vs. autoencoder-only 0.9792 | Baseline-comparison experiment |
| Does it work on live laptop traffic? | **No reliable live detection.** The deployed model flags ~90–95 % of real laptop Wi-Fi flows as anomalous; in lab simulations it flags attack-like flows but also ~72 % of normal simulated flows | Live validation and acceptance tests |

See [docs/methodology.md](docs/methodology.md) for the research design and [docs/system-architecture.md](docs/system-architecture.md) for the application.

## Problem Statement

Signature-based intrusion detection cannot recognise attacks it has no signature for. Anomaly-based detection learns what *normal* traffic looks like and flags deviations, but tends to produce many false positives. The study investigates whether a MAD-GAN (Multivariate Anomaly Detection with GAN) approach can improve on a baseline anomaly detector, and implements the result in a usable desktop monitoring tool.

## Objectives

1. Train and evaluate a MAD-GAN-based anomaly detector on TON_IoT network flows and compare it with a baseline (LSTM autoencoder + Isolation Forest).
2. Build a desktop application that monitors a selected network interface and reports anomalous flows.
3. Provide reporting (confusion matrix, metrics, PDF/CSV export) and visualisation.
4. Test the system under simulated normal and attack-like traffic.

## Key Features (implemented)

| Area | Feature |
|---|---|
| Monitoring | Interface selection (Wi-Fi, Ethernet, loopback), On / Pause / Off control, live packet and flow counters, optional alert sound |
| Detection | Per-flow MAD-GAN anomaly score against the trained threshold; DR-Score shown as a diagnostic value |
| Alerting | Alert aggregator groups anomalous flows into deduplicated incidents (repeated refused connections, unanswered attempts, high-volume transfers, etc.) |
| Post-detection hints | Rule-based "Possible …" behaviour category for confirmed alerts, with evidence strength; never presented as a confirmed attack type |
| Reports | Offline TON_IoT evaluation: confusion matrix, accuracy, precision, recall, F1, ROC-AUC, per-attack-type detection rates; **PDF and CSV export** |
| Demo | Labelled TON_IoT replay: held-out test records fed through the real inference pipeline and compared with ground truth |
| Detection Environment | Optional "heavy traffic" generator (separate process, loopback only) for demonstrations |
| Access | Login screen; password stored as salted PBKDF2-SHA256 hash |
| Traffic simulator | Separate GUI tool that generates rate-limited normal and attack-like flow shapes against a local lab server |

## System Architecture

```mermaid
flowchart LR
    NIC["Network interface<br/>(Npcap + Scapy)"] --> Q1[[packet queue]]
    Q1 --> FT["Flow tracker<br/>finish on RST / FIN / idle / timeout"]
    FT --> Q2[[flow queue]]
    Q2 --> INF["Inference worker<br/>18 features → scaler → generator<br/>→ reconstruction error → Isolation Forest"]
    INF --> AGG["Alert aggregator<br/>incidents, deduplication"]
    AGG --> UI["Tkinter dashboard<br/>alerts, tables, charts"]
    INF --> LOG[(flow log / CSV)]
    MODEL[("Trained artefacts from Colab<br/>generator, discriminator,<br/>scalers, Isolation Forest, threshold")] --> INF
    EVAL["Offline evaluation<br/>(TON_IoT test split)"] --> REP["Reports page<br/>PDF / CSV export"]
```

Capture, flow building and inference run on separate threads connected by bounded queues so that the UI never blocks; dropped packets or flows are counted, never silent.

## Technologies and Tools

| Area | Tools |
|---|---|
| Language | Python 3 |
| Machine learning | TensorFlow/Keras (GAN, autoencoder), scikit-learn (Isolation Forest, scalers, metrics), NumPy, pandas, joblib |
| Training environment | Google Colab |
| Packet capture | Scapy with Npcap (Windows) |
| Desktop UI | Tkinter, Pillow, Matplotlib |
| Reporting | ReportLab (PDF), Python `csv` |
| Packaging (simulator) | PyInstaller |
| Dataset | TON_IoT (network flows) |

## Implementation Details

**Detection model (deployed).** 18 flow features (ports, protocol, duration, bytes and packets per direction, plus engineered rates, ratios and average packet sizes) are log-transformed and scaled. A dense encoder–generator reconstructs the flow; the reconstruction error is scaled and passed to an Isolation Forest. A flow is anomalous when its Isolation-Forest anomaly score exceeds a threshold chosen on the validation split (the test split was never used for any choice). A discriminator, trained adversarially with the generator, contributes to the DR-Score, which is displayed but does not drive the decision.

**Live pipeline (v2, current default).** The original pipeline scored connections *while in progress* on every packet from the 5th onward, with a 30-event live calibration and a 4-of-5 vote. Validation showed this could never alert on short connections (most scans and floods are 1–6 packets) and fell behind real time (≈ 191 ms inference per packet). The redesign builds **finished** connection records – matching the finished Zeek records the model was trained on – scores them in batches on a worker thread, uses the trained threshold directly, and groups anomalous flows into incidents. Measured result: 0 dropped packets, ≈ 55–65 ms inference per flow, ≈ 4–6 s average decision latency (dominated by the idle timeout that finishes a flow). The original pipeline remains selectable for comparison.

**Evidence-first engineering.** Each claim in the application is backed by a stored artefact: the evaluation file records the dataset SHA-256 and model hashes; the replay demo verifies that it only uses held-out test rows; reports are labelled "offline TON_IoT test split" so they are not mistaken for live results.

## Testing and Validation

- **Automated tests:** 14 test modules in the application (authentication store, live extraction, v2 pipeline, offline evaluation, dataset evaluation, replay, reports, severity, suspected category, alert sound, usability helpers, etc.) plus simulator tests. *These were not re-run during portfolio preparation.*
- **Offline evaluation** of the deployed model on the full TON_IoT test split (below).
- **Live validation** with the traffic simulator on the loopback interface: 18 profiles × 2 passes for the original pipeline, and four acceptance runs (Low/Medium intensity) for the v2 pipeline.
- **Real-traffic study:** ~57 minutes of real Wi-Fi traffic from a laptop used for the project (flow metadata only – no payloads, no IP addresses) collected in two sessions to measure the false-positive rate on genuine normal traffic.

## Results

### Offline – TON_IoT test split (deployed model)

| | Predicted normal | Predicted anomaly |
|---|---|---|
| **Normal (10,000)** | 9,455 | 545 |
| **Attack (144,939)** | 5,366 | 139,573 |

Accuracy 96.18 % · Precision 99.61 % · Recall 96.30 % · F1 97.93 % · ROC-AUC 0.979 · FPR 5.45 % · FNR 3.70 %

Precision is high partly because the test split is 94 % attacks; the false-positive rate (5.45 %) is the more informative figure for normal traffic. Per attack type, detection ranges from 71.8 % (MITM) and 82.6 % (DDoS) to ≥ 99 % (backdoor, scanning, injection, password, ransomware).

### Model comparison (same 18 features and splits)

| Model | Test F1 | Test FPR | ROC-AUC |
|---|---|---|---|
| Baseline: LSTM autoencoder + Isolation Forest hybrid (original notebook) | 0.960 | 10.4 % | 0.975 |
| Isolation Forest alone | 0.979 | 22.9 % | 0.899 |
| Autoencoder without discriminator (mean of 3 seeds) | 0.979 | 6.1 % | 0.977 |
| MAD-GAN retrained (mean of 3 seeds) | 0.980 | 6.0 % | 0.978 |
| **MAD-GAN deployed** | **0.979** | **5.5 %** | **0.979** |

The baseline row comes from a separate notebook run whose preprocessing may differ slightly; the other rows share one pipeline.

### Live / real-traffic findings

| Scenario | Outcome |
|---|---|
| Original pipeline, 12 attack-like simulation profiles | 0 dashboard alerts from the simulation's own traffic (live gate and processing lag) |
| v2 pipeline, original model, simulated attack-like flows | 100 % flagged as anomalous; incidents raised |
| v2 pipeline, original model, simulated **normal** flows | ~72–73 % also flagged (false alarms) |
| Original model on real laptop Wi-Fi flows (two sessions) | 90–95 % flagged |
| Experimental model retrained with laptop normal traffic (not deployed) | Simulated normal FPR 2 %, attack-like 85 % detected; but 51 % FPR on a laptop session from another day and lower TON_IoT ROC-AUC (0.927) |

**Interpretation.** The model works on data that resembles its training distribution. TON_IoT's normal class is dominated by tiny, one-way UDP/DNS flows from an IoT testbed; ordinary laptop traffic (HTTPS sessions, downloads) does not look like that, so the model treats most of it as anomalous. **Successful live attack detection on real networks is therefore not claimed.**

## Limitations

- **Distribution mismatch** between the TON_IoT testbed and everyday laptop traffic causes a very high false-positive rate on real traffic.
- **Binary detection only** – the model does not identify attack families; the "Possible …" labels are post-hoc rules.
- **Flow statistics only** – payloads, DNS names and TCP flags are not used.
- **Laboratory testing on one PC** – simulations ran over the loopback interface with rate limits; ransomware and MITM were deliberately not simulated (unsafe or not reproducible).
- **No multi-host network simulation.** A Mininet + Dijkstra simulation phase appeared in early versions of the research plan but was removed from the study's scope; testing used a single-PC loopback traffic simulator instead.
- **No live training** – models must be retrained in Colab and copied into the application.

## Future Improvements

- Train or fine-tune on representative normal traffic of the target network, then re-validate on held-out days.
- Per-network threshold calibration with a documented false-positive budget.
- A second-stage classifier for attack families, evaluated separately.
- Network-topology simulation (e.g. Mininet) to test multi-host attacks safely.

## My Contributions

CyberSentry is a **group** undergraduate thesis project. My groupmate and I built the application: its frontend/UI and its backend/system implementation, meaning the application logic that uses and integrates the existing detection model. **We did not develop the detection algorithm or train the machine-learning models**; those were the work of other group members.

| Part of the project | Contribution |
|---|---|
| Frontend / UI (Tkinter dashboard, reports, login, replay and environment pages, charts) | **Joint** – my groupmate and I |
| Live detection pipeline (capture, flow and inference threads) | **Joint** – my groupmate and I |
| Flow tracker | **Joint** – my groupmate and I |
| Inference worker (loads the trained model files and scores flows; integration, not model development) | **Joint** – my groupmate and I |
| Alert aggregator | **Joint** – my groupmate and I |
| Offline evaluation module (scores the existing model on the test split) | **Joint** – my groupmate and I |
| Labelled replay demo | **Joint** – my groupmate and I |
| PDF/CSV report export | **Joint** – my groupmate and I |
| Login and salted password storage | **Joint** – my groupmate and I |
| Traffic simulation environment (heavy-traffic generator and traffic simulator) | **Original environment provided by my groupmate**, in a non-working state. **I** debugged and repaired it, fixed the non-functional components, and implemented the working heavy-traffic generator and the working traffic simulator. |
| Detection algorithm (MAD-GAN-inspired detector) and baseline model | **Other group members** – not my work |
| Model training in Google Colab, including the retraining experiments (3-seed comparison, discriminator ablation, laptop-retrained models) | **Other group members** – not my work |

The evaluation results, model comparisons and live-traffic findings on this page describe the **project** as a whole. They are not a claim that I designed or trained the model.

## Screenshots

Sanitized: the Wi-Fi network name in the header and the Windows taskbar were removed.

| Dashboard (idle) | Reports – offline evaluation |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Reports](screenshots/reports-evaluation.png) |

## Credits

Group undergraduate thesis project. The application's frontend/UI and backend/system implementation were developed jointly by Mikko Erron C. Briones and a groupmate; the working traffic simulation environment was repaired and implemented by Mikko Erron C. Briones from an original, non-working environment provided by the groupmate; the detection algorithm and model training were done by other group members. TON_IoT dataset: UNSW Canberra Cyber, used for research purposes. MAD-GAN concept: Li et al., *MAD-GAN: Multivariate Anomaly Detection for Time Series Data with Generative Adversarial Networks* (2019).
