# 🕺 MoveBeat — Avatar Dance Workout

An AI-powered dance workout application with interactive 3D avatars,
real-time motion detection and video-based dance practice.

## 📊 Infographic

<p align="center">
  <img src="MoveBeat-Infographic.png" width="600"
       alt="MoveBeat Avatar Dance Workout Infographic">
</p>

## 🎬 Video Demo

[▶ Watch Demo Video](MoveBeat-App-Demo.mp4)

## 🖥️ Preview

![MoveBeat Application](desktop.png)

## ✨ Features

- 🎭 Cartoon and Human-like 3D Avatars
- 📷 Real-time Camera Tracking
- 🤖 AI Motion Detection
- ⏱️ Customizable Workout Timer
- 🎵 Music and Dance Synchronization
- 🎥 Video Clip Upload
- 📈 Movement Accuracy Scoring
- 📱 Responsive Design
- 🌐 English and Thai Support

## 🏃 Workout Modes

| Mode | Description |
|------|-------------|
| Follow Avatar | Dance along with a 3D coach |
| Live Mirror | Avatar follows your movements |
| Video Workout | Practice using your own video |

## 🧠 How It Works

```mermaid
flowchart TD
    A[Camera or Video] --> B[MediaPipe Pose Detection]
    B --> C[Body Landmark Tracking]
    C --> D[Motion Analysis]
    D --> E[3D Avatar Animation]
    D --> F[Movement Comparison]
    F --> G[Workout Score]
    G --> H[Workout History]
```

## 📊 Accuracy Scoring

| Body Part | Weight |
|-----------|--------|
| Arms | 55% |
| Legs | 45% |
| Total | 100% |

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| React | User Interface |
| TypeScript | Application Logic |
| Three.js | 3D Avatar Rendering |
| MediaPipe | AI Pose Detection |
| Web Audio API | Music |
| Vite | Development and Build |

## 🚀 Installation

### Requirements

- Node.js 24+
- npm
- WebGL 2 compatible browser
- Webcam for live tracking

### Install Dependencies

```bash
npm ci
```

### Run Application

```bash
npm run dev -- --port 5179
```

Open http://localhost:5179

### Production Build

```bash
npm run build
npm start
```

## 📁 Project Structure

```text
movebeat/
├── public/
│   ├── models/
│   ├── wasm/
│   └── studio.png
├── src/
│   ├── avatar.ts
│   ├── dance.ts
│   ├── engine.ts
│   ├── vision.ts
│   ├── music.ts
│   ├── main.tsx
│   └── style.css
├── tests/
├── MoveBeat-Infographic.png
├── MoveBeat-App-Demo.mp4
├── desktop.png
├── mobile.png
├── package.json
└── README.md
```

## 🔒 Privacy

Camera frames, videos and face photos are processed
locally in the browser. Workout history is stored
on the user's device.
