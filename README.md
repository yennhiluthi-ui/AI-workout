# Safe Home Workout Assistant

A browser-based AI workout companion that provides real-time posture tracking, repetition counting, form-error alerts, and adaptive session planning directly on desktop and mobile devices—no installation or backend server required.

**Live Demo:** [https://yennhiluthi-ui.github.io/AI-workout/](https://yennhiluthi-ui.github.io/AI-workout/)

---

## Key Features

\- **Stage 1 – Pre-Workout Setup:** Collects basic profile metrics, pain/discomfort areas, and checks camera/space readiness to generate a safe set–rep plan.<br>
\- **Stage 2 – AI-Guided Training:** Tracks body landmarks in real time using MediaPipe Pose (BlazePose) for **Squats**, **Push-ups**, and **Jumping Jacks**. Displays a color-coded skeleton overlay, high-contrast status banner, voice cues, and an always-accessible emergency stop button.<br>
\- **Stage 3 – Post-Session Review:** Summarizes completed repetitions, active duration, posture score, and detected form errors. Logs RPE (Rate of Perceived Exertion) and pain feedback locally to adjust future sessions.<br>
\- **Privacy-First & Offline-Friendly:** All pose inference and session logs run locally in the browser (`localStorage`), with optional local video recording.

## Core Technologies

\- **Pose Estimation:** MediaPipe Pose (BlazePose)<br>
\- **Web APIs:** `getUserMedia` (Camera), `SpeechSynthesis` (Voice guidance), `MediaRecorder` (Local recording), Screen Wake Lock API, `localStorage`<br>
\- **Deployment:** Static single-page web application hosted on GitHub Pages

## How to Use

### Option 1: Run Online (Recommended)
1. Open the [Live Demo](https://yennhiluthi-ui.github.io/AI-workout/) in **Chrome** (Android/Desktop) or **Safari** (iOS). *(Avoid opening inside Zalo/Messenger built-in browsers, as they may block camera access.)*
2. Grant **Camera** permission when prompted and turn on device audio for voice cues.
3. Place the camera 2–2.5 m away so your full body is visible in the frame.

### Option 2: Run Locally
Because browser camera access requires a secure origin (`https://` or `localhost`), serve `index.html` using a local HTTP server:

```bash
git clone [https://github.com/yennhiluthi-ui/AI-workout.git](https://github.com/yennhiluthi-ui/AI-workout.git)
cd AI-workout
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Pilot Evaluation Summary ($n = 3$)

| Evaluation Task | Scope | Metric | Pilot Result |
| :--- | :--- | :--- | :--- |
| Angle accuracy | Squat (side view, 60 reps) | MAE | $4.17^\circ$ (bias $-1.37^\circ$, SD $4.96^\circ$) |
| Repetition counting | Squat, push-up, jumping jack (12 sets) | Exact-set accuracy | 83.3% (10/12 sets; 98.8% rep-level) |
| Error detection | Trunk, heel, shallow, valgus (130 labels) | Precision / Recall / $F_1$ | 87.0% / 85.1% / 86.0% |
| System usability | Full workflow | SUS score (0–100) | $82.5 \pm 5.0$ |

*Note: Results are from a small-scale pilot test and serve as preliminary proof-of-concept validation.*

## Course & Team

\- **Course:** Introduction to Engineering (AS1001) – Ho Chi Minh City University of Technology (HCMUT – VNU-HCM)<br>
\- **Team Members:** *Dương Hà Phương, Lữ Thị Yến Nhi, Trần Nguyễn Bảo Châu, Nguyễn Kế Huy, Nguyễn Vũ Khánh Vy*
