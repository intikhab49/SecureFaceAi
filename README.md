<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E1B4B,50:7C3AED,100:F472B6&height=180&section=header&text=SecureFace%20AI&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Face%20recognition%20access%20control%20with%20liveness%20detection&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="SecureFace AI — face recognition access control with liveness detection"/>

# Face Recognition with Liveness Detection & Anti-Spoofing — Biometric Access Control in Python

**Stops the oldest trick in biometrics — holding a photo or a phone video up to the camera — by proving there's a live human in front of the lens before matching the face.**

<p>
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12+"/>
  <img src="https://img.shields.io/badge/InsightFace-ArcFace-7C3AED?style=for-the-badge" alt="InsightFace ArcFace"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe"/>
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX Runtime"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" alt="ChromaDB"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
</p>

[How it works](#-how-it-works) · [Liveness checks](#-two-layer-liveness-detection) · [Getting started](#-getting-started) · [Structure](#-project-structure)

</div>

---

**SecureFace AI** is a **biometric access control system** I built for a research project. It combines **deep-learning face recognition** (InsightFace `buffalo_l`, ArcFace embeddings) with **multi-modal liveness detection** — an active head-pose challenge plus passive **rPPG pulse detection** — to verify users and block **presentation attacks** such as printed photos, screen replays and pre-recorded videos.

Face signatures are stored and matched in a **ChromaDB vector database**; every entry, denial and blocked spoof attempt is logged to SQLite and surfaced on a live analytics dashboard.

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🧑‍💼 | **Enrollment** | Register users and store 512-d ArcFace face embeddings in a persistent ChromaDB collection |
| 🎥 | **Live Scanner** | Real-time webcam verification in the browser (`streamlit-webrtc`), with face boxes, pose read-out and pulse overlay |
| 🔄 | **Active liveness** | Head-pose challenge: *center → look left → look right*, each pose held for 0.5 s, 15 s timeout |
| ❤️ | **Passive liveness (rPPG)** | Estimates pulse from subtle skin-colour changes on the forehead ROI, band-pass filtered to 42–240 BPM, shown live alongside the challenge |
| 🚫 | **Replay detection** | Flags physically implausible pose jumps (> 50°/frame) typical of video replays |
| 🎯 | **Tunable matching** | Cosine-similarity verification with an adjustable recognition threshold (default 0.5) |
| 📊 | **Analytics** | Access log, entries vs. denials, and a count of blocked spoof attempts |

## 🔍 How it works

```mermaid
flowchart LR
    CAM["🎥 Webcam frame"] --> DET["InsightFace buffalo_l<br/>detect + landmarks"]
    DET --> POSE["Head pose<br/>(pitch · yaw · roll)"]
    DET --> ROI["Forehead ROI"]
    POSE --> CH{"Active pose challenge<br/>center → left → right"}
    ROI --> PPG["rPPG pulse estimate<br/>42–240 BPM"]
    CH -- "passed" --> LIVE["✅ Live human"]
    PPG -. "supporting signal" .-> LIVE
    CH -- "timeout / impossible motion" --> SPOOF["🚫 Spoof attempt<br/>logged + blocked"]
    LIVE --> EMB["ArcFace embedding"]
    EMB --> VDB[("ChromaDB<br/>face vectors")]
    VDB --> MATCH{"cosine similarity<br/>≥ threshold?"}
    MATCH -- "yes" --> GRANT["🔓 Access granted"]
    MATCH -- "no" --> DENY["⛔ Access denied"]
    GRANT --> LOG[("SQLite access log")]
    DENY --> LOG
    SPOOF --> LOG
```

## 🛡️ Two-layer liveness detection

**1. Active liveness — pose challenge-response.** A state machine (`IDLE → CENTER → LOOK_LEFT → LOOK_RIGHT → SUCCESS / FAILED / TIMEOUT`) asks the user to turn their head. Yaw is estimated from facial landmarks; a pose counts when `|yaw| < 10°` (center) or beyond ±25° (left/right) and is held long enough. A flat photo can't turn its head, and a replayed video can't follow a live prompt.

**2. Passive liveness — remote photoplethysmography (rPPG).** A 100-frame buffer of forehead colour values is detrended and band-pass filtered; the dominant frequency between 0.7 Hz and 4.0 Hz becomes a heart-rate estimate with a signal-quality score. Printed photos and most screens don't have a pulse. In the current build the pose challenge is the pass/fail gate and the pulse reading is a live supporting signal.

| Default parameter | Value |
|---|---|
| Face model | InsightFace `buffalo_l` (ArcFace) |
| Match metric / threshold | cosine similarity / 0.5 |
| Yaw center / left / right | < 10° / > 25° / < −25° |
| Pose hold time / challenge timeout | 0.5 s / 15 s |
| rPPG buffer / band | 100 frames @ 30 fps / 0.7–4.0 Hz |
| Minimum face size | 100 px |

All thresholds live in `LivenessConfig` (`utils/liveness.py`).

## 🚀 Getting started

You'll need **Python 3.12 or newer**. A virtual environment is strongly recommended.

```bash
git clone https://github.com/intikhab49/secureface-liveness-detection.git
cd secureface-liveness-detection

python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

> [!NOTE]
> The first run downloads the InsightFace model pack, so give it a minute.

```bash
streamlit run app.py
```

It opens in your browser automatically — otherwise use the localhost URL printed in the terminal. Go to **Enrollment** to register a face, then **Live Scanner** to verify.

### Troubleshooting

- **Camera not showing?** Allow webcam access for the localhost page in your browser.
- **Want GPU inference?** Install the GPU build of `onnxruntime` (`onnxruntime-gpu`). CPU works fine for a single camera.
- **Pulse reading unstable?** rPPG needs steady, even lighting and a still face for a few seconds.

## 🗂️ Project structure

```
app.py                  # Command Center — landing page and system status
pages/
├── Enrollment.py       # Register users and their face embeddings
├── Live_Scanner.py     # Real-time liveness + recognition over WebRTC
└── Analytics.py        # Access logs, denials, blocked spoof attempts
utils/
├── ai_engine.py        # InsightFace engine, pose estimation, embedding comparison
├── liveness.py         # Pose-challenge state machine + rPPG pulse extractor
└── database.py         # SQLite (users, access logs) + ChromaDB (face vectors)
data/                   # Local SQLite DB and ChromaDB store
requirements.txt
```

## 🧰 Tech stack

**Computer vision:** InsightFace 0.7 · OpenCV 4.10 · MediaPipe · ONNX Runtime · SciPy signal processing
**Storage:** ChromaDB 0.5 (vector search) · SQLAlchemy 2 + SQLite
**App:** Streamlit 1.40 · streamlit-webrtc · PyAV · pandas

## ⚠️ Research disclaimer

This is a research prototype, not a certified security product. Liveness detection raises the cost of an attack; it does not make one impossible. Evaluate against your own threat model before protecting anything that matters, and handle biometric data according to the privacy laws that apply to you.

---

<div align="center">

**Built by [Intikhab Azam](https://github.com/intikhab49)** — AI engineer · computer vision · AI agents · automation

<sub>Keywords: face recognition · liveness detection · face anti-spoofing · presentation attack detection · rPPG heart rate · InsightFace ArcFace · biometric authentication · access control · OpenCV · Streamlit · Python</sub>

</div>
