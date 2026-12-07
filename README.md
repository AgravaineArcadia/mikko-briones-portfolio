<p align="center">
  <img src="assets/banners/portfolio-banner.svg" alt="Mikko Erron C. Briones – Computer Science portfolio" width="100%">
</p>

<p align="center">
  <a href="#projects-at-a-glance">Projects</a> ·
  <a href="#featured-projects">Details</a> ·
  <a href="#contact">Contact</a> ·
  <a href="https://github.com/AgravaineArcadia">GitHub</a>
</p>

---

Technical documentation of my main projects, written to complement my resume. Each project page covers the objectives, architecture, technologies, implementation, **my specific contributions**, testing and verified results, and known limitations.

> These pages contain documentation, diagrams and sanitized screenshots only. Source code is not included.

## Projects at a Glance

| Project | Type | My role | Main technologies |
|---|---|---|---|
| [Sona](projects/sona/README.md) | Individual project | Design and development of the whole system | Python, C#/WPF, OpenCV, Flask, pytest |
| [CyberSentry](projects/cybersentry/README.md) | Group undergraduate thesis | Frontend/UI and backend/system implementation, jointly with a groupmate; repaired and implemented the working traffic-simulation environment (not the detection algorithm or model training) | Python, Tkinter, Scapy, TensorFlow/Keras, scikit-learn |
| [T1 Win Prediction](projects/t1-win-prediction/README.md) | Group course project (3 members) | Mainly the dataset; secondary contribution to the machine-learning work | Python, pandas, scikit-learn, Optuna |
| [Washpresso](projects/washpresso/README.md) | Individual project for a real business | The entire project and its development | PHP, JavaScript, MySQL, SQLite, Inno Setup |

## Featured Projects

### 1. Sona – Personal AI Assistant
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](projects/sona/README.md)
[![C#](https://img.shields.io/badge/C%23%20WPF-512BD4?logo=dotnet&logoColor=white)](projects/sona/README.md)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)](projects/sona/README.md)
![Individual](https://img.shields.io/badge/individual-project-blue)
![Status](https://img.shields.io/badge/status-active%20development-orange)

A modular, local-first personal AI assistant for Windows with persistent memory, contextual awareness, reasoning, system and session awareness, camera-based face recognition, and conservative proactive behaviour.

- Designed a modular architecture (~90k lines of Python) with strict ownership boundaries, two controllers and fail-soft presentation layers.
- Built a supervised vision worker process with heartbeat-based hang detection and bounded restart back-off.
- Added privacy gates for anything that leaves the PC, plus a C# WPF desktop host that manages the Python backend's lifecycle.
- Maintains a 4,462-test suite (0 failures in the December 2026 run).
- **Note:** conversation, transcription and speech use the OpenAI and ElevenLabs APIs; memory, observation, vision and decisions run locally. AI coding tools assisted with writing and reviewing code.

**→ [Full documentation](projects/sona/README.md)**

### 2. CyberSentry – Network Intrusion Detection System
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](projects/cybersentry/README.md)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)](projects/cybersentry/README.md)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](projects/cybersentry/README.md)
![Thesis](https://img.shields.io/badge/undergraduate-thesis-blue)
![Group](https://img.shields.io/badge/group-project-blue)

*Research title: "Using MAD-GAN to Enhance the Detection of an Anomaly-Based Network Intrusion Detection System"*

A Tkinter desktop application that captures network traffic, builds per-connection flow features, and scores them with a MAD-GAN-inspired anomaly detector trained in Google Colab on the TON_IoT dataset.

- **Offline results (TON_IoT test split, 154,939 records):** 96.3 % recall, 0.979 ROC-AUC, 5.5 % false-positive rate, compared with 10.4 % for the LSTM-autoencoder + Isolation Forest baseline.
- The application's live pipeline uses separate capture, flow and inference threads, so it keeps up in real time.
- The project includes PDF/CSV reporting, a labelled replay demo and a safe traffic simulator.
- **Honest finding:** live detection on ordinary laptop traffic is *not* reliable, because of a training-data mismatch. This is documented with measurements.
- **My role:** with a groupmate, I developed the application's frontend/UI and its backend/system implementation, which integrates the existing detection model. I also debugged and repaired a non-working traffic-simulation environment provided by my groupmate and implemented the working heavy-traffic generator and traffic simulator. I did **not** develop the detection algorithm or train the models.

**→ [Full documentation](projects/cybersentry/README.md)**

### 3. T1 Win Prediction – Random Forest Analysis
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](projects/t1-win-prediction/README.md)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](projects/t1-win-prediction/README.md)
[![Optuna](https://img.shields.io/badge/Optuna-6E4FBF)](projects/t1-win-prediction/README.md)
![Group](https://img.shields.io/badge/group-project%20(3)-blue)

A Random Forest classifier that estimates T1's chance of winning a League of Legends game from 39 game-state features recorded at 14 minutes, across 345 games (2024–2025). Tuned with Optuna.

- Test accuracy 80.8 % and recall 90.9 %, on a 52-game test split, against a 63.5 % majority-class baseline.
- Gold difference at 14 minutes was the strongest predictor.
- The untuned model scored slightly higher (82.7 %) in the saved run. Both the small test set and this result are documented.
- **My role:** my primary responsibility was the dataset; I also contributed to the machine-learning work, to a lesser extent. Group project with two co-authors.

**→ [Full documentation](projects/t1-win-prediction/README.md)** · [Original repository](https://github.com/eienbshiro/rf-analysis-lol-t1-24-25) (hosted under the `eienbshiro` account)

### 4. Washpresso – Laundry Management System
[![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)](projects/washpresso/README.md)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](projects/washpresso/README.md)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)](projects/washpresso/README.md)
![Individual](https://img.shields.io/badge/individual-project-blue)
![Release](https://img.shields.io/badge/release-v1.2.0-green)

An independently developed business application, built for a real laundry business (service pricing and daily cash sales). It started as a PHP + MySQL web app and was then packaged as an offline Windows application with an embedded SQLite database.

- Built versioned SQLite migrations, a checksum-verified export/import format, and all-or-nothing transactional imports with safety copies.
- Built the per-user Inno Setup installer, a launcher, automatic daily backups and an owner manual.
- Wrote failure tests (process kills, I/O errors): 174 checks passed when re-run in December 2026.
- **Not yet verified:** a clean-machine install, and deployment at the business.

**→ [Full documentation](projects/washpresso/README.md)**

## Contact

- **GitHub:** [github.com/AgravaineArcadia](https://github.com/AgravaineArcadia)
- **Email:** mikkobriones912@gmail.com

---

<sub>Documentation only. Metrics and test results are taken from the projects' own evaluation outputs; limitations are reported alongside results.</sub>
