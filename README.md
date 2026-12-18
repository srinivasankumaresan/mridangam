# Mridangam (மிருதங்கம்) — Acoustic Physics & Carnatic Web Simulator

An interactive, physically modeled Tamil Carnatic **Mridangam** web application built with the Web Audio API and 21-point MediaPipe AI hand tracking—running completely client-side with zero backend required.

## Highlights

- **C.V. Raman Loaded-Membrane Acoustics**: Real-time modal synthesis modeling the 3-layer **Valanthalai** (*Vettu Thattu*, *Kottu Thattu*, *Ull Thattu*) and graded iron-oxide/rice **Karanai** patch (`r/R ≈ 0.414`, `ρ ≈ 8.9×`), aligning 9 vibration modes into 5 harmonic overtones (`1.07f₀`, `2f₀ Sa`, `3f₀ Pa`, `4f₀ Sa'`, `5f₀ Ga'`). Includes a live **Loaded vs. Unloaded (Bessel)** comparison toggle and FFT spectrum analyzer.
- **Kuchi (குச்சி) vs. Kappi (கப்பி) Construction**: Switch between traditional reed-splint *Kuchi* harmonic buzz and crushed-stone *Kappi* focus.
- **Idanthalai / Thoppi (Left Bass Head)**: Adjustable **Maavu / Ravai** semolina paste weight, open *Thom*, flat palm *Tha*, and continuous pitch-bending *Gumki*.
- **Authentic Carnatic Sruti & Tambura Drone**: Full **0.5 Kattai (B2)** to **7 Kattai (B3)** tuning (*Thaggu* & *Sthaayi Sruti* barrel sizes), fine *Pullu* tension adjustment (±50¢), and synthesized 4-string *Pa–Sa–Sa–sa* Tambura drone.
- **Hands-Free Playing Interfaces**:
  - **Vertical Barrel (Palm) Webcam Mode**: Place a shoebox or firm pillow horizontally in front of your webcam (or play in air) and strike sideways inward (`→ ←`) with real Mridangam palm posture—tracked via MediaPipe 21-point AI hand landmarks.
  - **Hybrid Cam + Mic Fusion**: Combines `< 15 ms` microphone impact timing with webcam Left/Right palm & height-zone detection.
  - **Flat Desk (Fingers) Mode**, **Direct Canvas Touch/Click**, and **Keyboard Shortcuts**.
- **Carnatic Tala & Korvai Sequencer**: Built-in editable patterns for *Adi Talam*, *Mohra/Korvai*, *Rupaka*, *Misra Chapu*, and *Khanda Chapu*.

## Deploying to Vercel

This is a static zero-build web app (`index.html` + `vercel.json`):

1. Import this repository in [Vercel](https://vercel.com/new).
2. Leave **Framework Preset** as `Other` and **Build Command** empty.
3. Click **Deploy** — Vercel serves it over HTTPS, enabling native camera, microphone, and MediaPipe AI hand tracking on desktop and mobile browsers.

## Running Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
