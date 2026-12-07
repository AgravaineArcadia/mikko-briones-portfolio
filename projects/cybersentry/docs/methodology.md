[← Back to CyberSentry](../README.md)

# Research Methodology and Experimental Findings

This document separates three things that are easy to blur together:
1. **Research methodology** – how the models were built and evaluated.
2. **Offline results** – performance on labelled TON_IoT records.
3. **Live / real-traffic findings** – what happened on actual network traffic.

## 1. Dataset

| Property | Value |
|---|---|
| Source | TON_IoT network dataset (UNSW Canberra), train/test network CSV |
| Records | 211,043 (50,000 normal, 161,043 attack) |
| Attack categories | scanning, DoS, DDoS, backdoor, password, injection, XSS, ransomware, MITM |
| Record type | Finished connection records (Zeek-style), one row per connection |

### Preprocessing and features
- 18 flow-level features: source/destination port, protocol, duration, source/destination bytes and packets, IP-level bytes, plus engineered features – total bytes and packets, byte rate, packet rate, average packet size per direction, byte and packet ratios.
- Payload-, DNS-, HTTP- and TLS-specific columns are not used, so the same features can be computed from live packet headers.
- `log1p` transform and standard scaling fitted on normal training data.
- The categorical `type` label is used only for per-category reporting, never as a model input.

### Splits
| Split | Content | Use |
|---|---|---|
| Train | 30,000 normal records | Model fitting (anomaly detection learns normal behaviour only) |
| Validation | 20 % of normal + 10 % of attacks (26,104) | Threshold selection |
| Test | Remaining 20 % of normal + 90 % of attacks (154,939) | Final evaluation only; never used for any choice |

## 2. Models

### Baseline – LSTM autoencoder + Isolation Forest (Colab)
A sequence autoencoder learns to reconstruct normal traffic; its reconstruction error and an Isolation Forest score are normalised and fused with weights selected on validation data.

### Proposed – MAD-GAN-based detector (Colab)
- **Encoder/generator:** dense network (256-128-64 → latent → 64-128-256) that reconstructs a flow.
- **Discriminator:** dense network trained adversarially to distinguish real from reconstructed flows.
- **Scoring:** reconstruction MSE → scaler → Isolation Forest (1,000 trees) → anomaly score; flow is anomalous if the score exceeds the validation-selected threshold.
- **DR-Score:** 0.5 × normalised reconstruction component + 0.5 × discriminator component; displayed for interpretation, not used for the decision.

Note: the original MAD-GAN paper uses LSTM networks over time windows. This implementation scores each flow independently with dense networks, i.e. it is *MAD-GAN-inspired* (adversarially trained reconstruction) rather than a direct reproduction.

### Training environment
Models were trained in Google Colab (TensorFlow 2.x, scikit-learn). Trained artefacts (Keras models, scalers, Isolation Forest, threshold, `config.json` with library versions) are copied into the desktop application, which only loads them for inference.

## 3. Offline evaluation (labelled TON_IoT)

### Deployed model, test split
| Metric | Value |
|---|---|
| Accuracy | 96.18 % |
| Precision | 99.61 % |
| Recall | 96.30 % |
| F1 | 97.93 % |
| ROC-AUC | 0.979 |
| False-positive rate | 5.45 % |
| False-negative rate | 3.70 % |

Per category (share of test records flagged): backdoor 99.96 %, scanning 99.73 %, injection 99.57 %, ransomware 99.46 %, password 99.41 %, XSS 98.77 %, DoS 92.17 %, DDoS 82.64 %, MITM 71.76 %; normal 5.45 % (false positives).

These figures were recomputed inside the application from the deployed artefacts (status "VERIFIED", dataset SHA-256 recorded). The original Colab run of the MAD-GAN notebook reported very similar values (accuracy 96.54 %, F1 98.12 %, ROC-AUC 0.974, FPR 4.97 %).

### Baseline (LSTM-AE + IF hybrid), Colab notebook
Accuracy 92.69 %, precision 99.24 %, recall 92.90 %, F1 95.97 %, ROC-AUC 0.975, FPR 10.36 %.

### Ablation and robustness checks
| Check | Finding |
|---|---|
| MAD-GAN vs. autoencoder without discriminator (3 seeds each) | Mean test F1 0.9795 vs 0.9792; mean FPR 5.95 % vs 6.14 %. No meaningful difference. |
| Discriminator alone as a detector | ROC-AUC 0.66; mean validity ≈ 0.49 for normal and ≈ 0.48 for attack records – the discriminator barely separates the classes |
| Isolation Forest on raw features | Similar recall but FPR 22.9 % |
| Train/test duplicates | 3,024 test rows are identical to training rows (almost all normal). Excluding them: recall unchanged, FPR rises from 5.45 % to 7.35 %, ROC-AUC 0.974 |
| Single-feature ROC-AUC | Protocol alone reaches 0.78 – TON_IoT normal traffic is mostly UDP while attacks are mostly TCP, which the model partly exploits |
| Threshold reproducibility | Threshold re-derived from validation data matches the saved value exactly |

**Takeaway:** the improvement over the baseline is real in false-positive rate, but it comes mainly from the reconstruction-error + Isolation Forest design; the adversarial discriminator does not add measurable detection power in this setup.

## 4. Live and real-traffic experiments

### Setup
- Windows 11 laptop, Npcap, CyberSentry monitoring the loopback adapter.
- A purpose-built traffic simulator (Python standard library only) reproduces the *flow shapes* of TON_IoT categories against local lab services, with rate and volume caps, inert payload markers and no traffic to public addresses. Ground truth stays in the simulator's logs and is matched afterwards by 5-tuple.
- Real normal traffic: two sessions of Wi-Fi traffic from a laptop used for the project (≈ 11 and 45 minutes), stored as flow metadata only.

### Original pipeline (v1)
- Every simulated flow reached the adapter and produced valid 18-feature vectors – capture and feature extraction work.
- Every scored event, normal or attack-like, was above the trained threshold.
- Dashboard alerts: **0 of 12** attack-like profiles; **3 of 6** normal profiles produced false alarms.
- Causes measured: 5-packet minimum and 4-of-5 vote (short flows can never alert), live calibration raising the threshold, and synchronous per-packet inference (~191 ms) that fell further behind background traffic.

### Redesigned pipeline (v2) – acceptance runs (Low 60 s, Medium 240 s)
| Model | Simulated normal flows flagged | Simulated attack-like flows flagged | Confirmed alerts on attack-like traffic / false alerts |
|---|---|---|---|
| Deployed (original) | 71.8 % – 73.3 % | 100 % | 1–3 / 2–4 per run |
| Experimental (retrained with laptop normal traffic, not deployed) | 2.0 % | 85.2 % (HTTP flood missed) | 4 / 3 |

### Real laptop Wi-Fi traffic
| Model | Flows flagged (all genuinely normal) |
|---|---|
| Deployed | 95.0 % (held-out time block), 89.9 % (other day) |
| Experimental laptop model | 16.3 % (held-out block), 50.6 % (other day) |

### Distribution mismatch
TON_IoT normal traffic is dominated by very small, mostly one-way UDP flows (63 % UDP, 58 % DNS, median 2 packets, 77 % with no reply) from an IoT testbed. Laptop traffic is dominated by HTTPS sessions (port 443 accounts for most flows), downloads and long-lived connections. Because the detector learned "normal" from the testbed, it treats typical laptop traffic as anomalous. Retraining on the laptop's own traffic reduced false positives in the short term but did not generalise to another day and weakened performance on TON_IoT.

## 5. Conclusions

1. On TON_IoT, the MAD-GAN-based detector achieves a lower false-positive rate than the LSTM-AE baseline at similar recall.
2. The adversarial component itself did not measurably improve detection in the ablation.
3. The application's capture, flow-building, inference and reporting work end to end, and the redesigned pipeline keeps up in real time on a laptop.
4. Live detection on ordinary networks is **not** reliable with a model trained only on TON_IoT; representative normal traffic of the target network is required.

## 6. Not implemented

Early versions of the research plan included a Mininet network simulation with Dijkstra's shortest-path routing. That phase was removed from the study's scope (recorded in the manuscript revision notes), and no Mininet or Dijkstra code exists in the project. Heavy-traffic and port-scan scenarios were instead produced with the single-PC loopback simulator described above, as part of software testing.
