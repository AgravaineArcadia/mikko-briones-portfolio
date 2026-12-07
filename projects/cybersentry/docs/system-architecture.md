[← Back to CyberSentry](../README.md)

# System Architecture

## Overview

```mermaid
flowchart TB
    subgraph Colab["Google Colab (training – outside the app)"]
        DS[(TON_IoT CSV)] --> TR[Train generator, discriminator,<br/>scalers, Isolation Forest] --> ART[(Model artefacts<br/>+ config.json)]
    end
    subgraph App["CyberSentry desktop application (inference only)"]
        LOGIN[Login] --> DASH
        subgraph Live["Live pipeline v2"]
            CAP["Capture thread<br/>Scapy sniff, header parsing"] --> PQ[[bounded packet queue]]
            PQ --> FW["Flow worker<br/>FlowTracker"] --> FQ[[bounded flow queue]]
            FQ --> IW["Inference worker<br/>batched MAD-GAN scoring"] --> AA[Alert aggregator]
        end
        ART --> IW
        AA --> DASH["Dashboard<br/>alerts, decisions, charts"]
        IW --> STORE[(data store + flow log)]
        OFF["Offline evaluation<br/>TON_IoT test split"] --> REPORTS["Reports<br/>confusion matrix, metrics,<br/>PDF / CSV export"]
        REPLAY["TON_IoT replay demo"] --> IW
        ENV["Detection Environment<br/>(optional generator process)"]
    end
    SIM["Traffic simulator<br/>(separate app)"] -. loopback traffic .-> CAP
    ENV -. loopback traffic .-> CAP
```

## Components

| Component | Responsibility |
|---|---|
| Login | Verifies a single local account; credentials stored as salted PBKDF2-SHA256 (200,000 iterations) |
| Capture | Scapy `sniff` on the selected interface; parses IP/TCP/UDP/ICMP headers only and enqueues them – never blocks |
| Flow tracker | Builds connection records; finishes a TCP flow on RST, two-sided FIN (after a grace period) or idle timeout; UDP/ICMP on idle timeout; long flows on an active timeout |
| Inference pipeline | Loads model artefacts and the feature list from `config.json` (warning if they do not match the expected columns), computes the 18 features, scores batches of finished flows |
| Alert aggregator | Groups anomalous flows by host pair, protocol and activity kind (probes vs. established sessions vs. ICMP) within a time window; raises an incident when enough flows or enough volume accumulate; suppresses duplicates |
| Suspected category | After an alert is confirmed, applies explicit evidence rules to name a *possible* behaviour (e.g. repeated refused connections); otherwise "Unclassified Anomaly" |
| Offline evaluation | Rebuilds the exact training splits, checks them against the saved scaler, scores the held-out test split and stores metrics with dataset and model hashes |
| Reports | Displays the stored evaluation; exports detection sessions and evaluation results to PDF and CSV |
| Replay demo | Feeds held-out, labelled TON_IoT test records through the same inference call as live monitoring and compares with ground truth (reproducible by seed) |
| Detection Environment | Starts/stops the simulator's mixed scenario as a separate process on 127.0.0.1; never passes ground truth to the detector |
| Pipeline/model selection | A settings file chooses pipeline v1/v2 and the model directory; the deployed model directory is never modified |

## Design decisions

| Decision | Reason |
|---|---|
| Score **finished** flows instead of in-progress flows | The model was trained on finished connection records; in-progress features differ, and short flows were never scored in v1 |
| Use the trained threshold directly (no live calibration) | Calibrating on the first 30 live scores raised the threshold above attack scores and hid detections |
| Separate threads with bounded queues | v1 ran inference synchronously in the capture callback and fell minutes behind |
| Count every dropped packet/flow | Silent loss would make any detection rate meaningless |
| Keep v1 selectable | Allows before/after comparison during evaluation |
| Label offline metrics explicitly | Prevents offline TON_IoT results from being read as live performance |

## Data handled

- Live monitoring uses packet headers only; payloads are not inspected or stored.
- The laptop-traffic experiments stored flow metadata only (no payloads, no IP addresses).
- Logs and reports are local files; no cloud service is used at run time.
