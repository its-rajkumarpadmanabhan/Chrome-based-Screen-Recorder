
<img width="1918" height="993" alt="image" src="https://github.com/user-attachments/assets/8be4865e-03dc-45fc-a5c7-4e80c1370fbf" />
🎥 Capture — Screen Recorder Studio

A browser-based screen recorder that captures your screen, microphone, and webcam — entirely client-side, with no server, no upload, and no external libraries.

Built with plain HTML, CSS, and JavaScript, using the native MediaRecorder, getDisplayMedia, and getUserMedia Web APIs.


✨ Features


🖥️ Screen recording — capture any tab, window, or full display via getDisplayMedia()
🎤 Microphone recording — toggle on/off, mixed live with system audio using the Web Audio API
🧑‍💻 Webcam facecam bubble — optional circular overlay baked directly into the recording, switchable between bottom-left / bottom-right
⏯️ Full playback controls — Start, Pause, Resume, and Stop, backed by the native MediaRecorder state machine
👀 Live preview — see exactly what's being recorded while it happens
📊 Live mic level meter — animated waveform bars react to your voice in real time
⏱️ Elapsed-time ring — a circular progress indicator doubling as a simple pacing guide
💾 One-click download — exports a timestamped .webm file (VP9+Opus, with automatic fallback to VP8/Opus)
🔒 100% local — no backend, no analytics, no data ever leaves your browser



🖼️ Preview

The UI is a dark, dashboard-style studio: a live preview panel on the left, and a control panel on the right with the elapsed-time ring, mic level meter, and source toggles (Microphone / Camera).


🚀 Getting Started

Option 1 — Run it locally


Download screen-recorder.html (or clone this repo).
Rename it to index.html if you'd like a clean root URL (optional).
Open it directly in Google Chrome — no server required.


bashgit clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open index.html   # macOS
# or just double-click the file in Finder / Explorer

Option 2 — Host it on GitHub Pages


Push the file to a repository, named index.html at the repo root.
Go to Settings → Pages.
Under Build and deployment, set Source: Deploy from a branch, pick main and / (root).
Save. Your app will be live at:


   https://<your-username>.github.io/<your-repo>/


Give it a minute or two after each push for changes to propagate.



GitHub Pages serves over HTTPS by default, which is required for screen/mic/camera permissions to work in the browser.




🧭 How to Use


Choose your sources — toggle Microphone and/or Camera on or off in the Sources panel before you start.
Click Start Recording and choose the screen, window, or tab you want to share when Chrome prompts you.
Grant microphone/camera permission if prompted (only asked once per session, per source).
Use Pause / Resume any time — no data is lost, and the timer pauses with it.
Click Stop to end the recording. A preview player appears with your finished clip.
Click Download .webm to save the file to your device.
Click Record Again to reset and start a fresh recording.


You can also flip the webcam bubble between the bottom-left and bottom-right corners using the small arrow button on its edge, and toggle the camera on/off mid-recording.


🛠️ Tech Stack

LayerTechnologyStructureHTML5StylingCSS3 (custom properties, no frameworks)LogicVanilla JavaScript (ES6+)Screen capturegetDisplayMedia()Mic/camera capturegetUserMedia()Audio mixingWeb Audio API (AudioContext, MediaStreamDestination)RecordingMediaRecorderFacecam compositing<canvas> + canvas.captureStream()FontsSora, Inter, JetBrains Mono (Google Fonts)

No npm, no build step, no bundler — it's a single self-contained .html file.


🔍 How It Works (Under the Hood)


Screen + system audio are captured via getDisplayMedia({ video: true, audio: true }).
Microphone audio is captured separately via getUserMedia({ audio: true }), if enabled.
Mic and system audio are mixed into a single track using AudioContext.createMediaStreamDestination(), so both sources end up in one clean audio track.
If the camera is enabled, its video feed is drawn into a hidden <canvas> every animation frame, composited as a circular bubble on top of the screen feed — this canvas becomes the actual video source for the recording, so the webcam is baked directly into the output file rather than just floating over the live preview.
canvas.captureStream(30) supplies the video track, combined with the mixed audio track, into a single MediaStream passed to MediaRecorder.
MediaRecorder encodes it live as WebM (VP9 + Opus, falling back to VP8 + Opus if unsupported), collecting chunks via ondataavailable.
On stop, all chunks are combined into a Blob, an object URL is generated for preview/download, and all camera/mic/screen tracks are released.



🌐 Browser Support

BrowserSupportChrome / Edge (desktop)✅ Fully supportedFirefox (desktop)⚠️ Mostly supported (some codec fallback behavior may differ)Safari⚠️ Partial — screen capture support varies by versionMobile browsers❌ Screen capture APIs are not supported on mobile Chrome/Safari

Recording requires a secure context: https://, http://localhost, or a local file:// page (which Chrome treats as trusted).


⚠️ Known Limitations


Recordings are buffered entirely in memory until stopped — very long sessions (30+ minutes) can use significant RAM.
Screen-share and camera/mic permission prompts appear every time you press Start — this is a browser security requirement, not a bug.
If the browser's own "Stop sharing" control is used instead of the app's Stop button, the recording still ends gracefully and remains downloadable.
Output is WebM only; there's no built-in conversion to MP4 (this would require a transcoding library or server-side step).



📄 License

This project is free to use, modify, and distribute for personal or educational purposes.


🙋 Author

Rajkumar PR
© 2026 — Task 1 Project
