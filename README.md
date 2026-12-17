# MoveBeat · Avatar Dance Workout

Follow a 3D dance coach, control an avatar with your webcam, or practice a routine from a video on your device. MoveBeat runs in the browser and supports English and Thai.

[Watch the 18-second app demo](MoveBeat-App-Demo.mp4) · [View the workout infographic](MoveBeat-Infographic.png) · [See the mobile layout](mobile.png)

![MoveBeat desktop view with the cartoon coach, workout modes, timer and music controls](desktop.png)

## Choose a workout

| Mode | What the avatar does | Camera |
| --- | --- | --- |
| **Follow avatar** | Leads a six-move routine at 100, 120 or 136 BPM | Optional for scoring |
| **Live mirror** | Copies your movements in real time | Required, no score |
| **Video workout** | Follows a dancer in a local clip while it plays on repeat | Optional for scoring |

To try it without a camera, leave **Follow avatar** selected, choose **1m** and press **Start workout**. After a three-second countdown, the coach changes moves every eight beats. Click the music title before starting to change tempo.

- Pick **Cartoon** or **Human-like**. **Add a face photo** maps a front-facing portrait to a stylized 3D head. The body and clothing use a fixed rig.
- Select a preset or use the pencil to set a duration from 5 seconds to 60 minutes. The square ends a session and saves the result. The curved arrow resets it.
- For video practice, use a clip with one dancer visible from head to toe. Playback depends on browser codec support. Try H.264 MP4 if a MOV file will not play.

## Run locally

Use Node.js 24 or newer, npm and a browser with WebGL 2. From the project directory run

```sh
npm ci
npm run dev -- --port 5179
```

Open [MoveBeat on localhost](http://127.0.0.1:5179/). The app bundles the tracking models, fonts and studio assets. It needs no API key.

### Production build

```sh
npm run build
npm start
```

Open the local address printed in the terminal. The server starts on port 4287 and serves only the built files in `dist/`. On macOS you can also double-click **Open MoveBeat.command** after building. Press Control-C in the terminal to stop the server.

### Tests

Leave the development server running on port 5179. With Google Chrome installed, run `npm test` in a second terminal. The tests check choreography, timers, session history and browser controls. You can point `PHOTO` at a full-body JPEG to simulate a webcam, or set `CLIP` to a local video to exercise video playback. Both are optional.

## How matching works

MediaPipe estimates the pose and Three.js animates the avatar. MoveBeat compares the directions of the upper arms, forearms, thighs and lower legs with recent coach poses. The arms contribute 55% of the match score and the legs 45%. Only frames with usable tracking count toward the average. The percentage is a practice cue. It does not evaluate exercise safety or form.

## Privacy

Video frames, clips and face photos are processed in the browser. The app requests camera access when you enable it and never requests a microphone. It stores preferences and up to 100 session summaries in local browser storage. Clear those summaries in **History**.

## Project guide

| File | Responsibility |
| --- | --- |
| [src/main.tsx](src/main.tsx) | React interface, English and Thai controls, session history |
| [src/engine.ts](src/engine.ts) | Countdown, workout playback and tracking updates |
| [src/vision.ts](src/vision.ts) | MediaPipe pose detection and face fitting |
| [src/avatar.ts](src/avatar.ts) | Three.js characters, lighting and rendering |
| [src/dance.ts](src/dance.ts) | Choreography, motion mapping and scoring |
| [src/music.ts](src/music.ts) | Original music generated with Web Audio |

## Assets and acknowledgments

The project includes the MediaPipe [Pose Landmarker Lite](https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task) and [Face Landmarker](https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task) models. See [third-party notices](public/licenses/) for bundled libraries and fonts. The studio backdrop was created with built-in imagegen using [this prompt](STUDIO-PROMPT.txt).
