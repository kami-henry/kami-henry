![Kami Henry Banner](./assets/banner.png)

# Kami Henry

**Independent Software Engineer · Biomedical & Edge Telemetry DSP Simulation · Acoustic Diagnostics**

I architect **local-first digital signal processing (DSP) simulators**, **spatial audio engines**, and **API-first Python/JavaScript/Android tools** for teams working in biomedical telemetry, acoustic hardware diagnostics, spatial audio, and edge signal processing.

My work uses mathematical isomorphism to run hardware-accurate baseband DSP, adaptive interference cancellation, and acoustic modeling directly in zero-dependency browser sandboxes (`Web Audio API` / `AudioWorklet` / `HTML5 Canvas`) alongside **Python/FastAPI** microservices and native **Kotlin Android** builds—giving engineering teams fast, air-gapped prototyping without expensive hardware-in-the-loop lock-in.

---

### Contracting Capabilities & Commercial Niches

* **Biomedical RF & Edge Telemetry Simulation:** FCC MedRadio MMN (`413.07 / 418.08125 / 418.1375 MHz`) and WBAN (`IEEE 802.15.6`) baseband modeling, Clear Channel Assessment (CCA), Cole-Cole dielectric tissue-loss simulation, and `453.225 MHz` LMR near-far interference suppression.
* **Acoustic Hardware Diagnostics & Spatial Audio:** First-Order Ambisonics (FOA ACN/SN3D) to binaural HRTF/MagLS decoding, swept-sine impulse response (`RT60` / Sabin-Eyring), transducer polarity verification, and real-time FFT/Lissajous instrumentation.
* **API-First DSP & Edge Integration:** Packaging signal pipelines behind clean **FastAPI** REST/WebSocket endpoints for external I/Q ingestion, live filter-weight telemetry, and asynchronous delivery.
* **Air-Gapped / Zero-Telemetry Architecture:** Client-side execution with zero remote round-trips or third-party tracking—built for IP-sensitive, HIPAA/FDA-adjacent, and unclassified defense digital twin prototyping.

---

### Flagship Repositories (Contracting Anchors)

* **[Project #14 — Real-Time Ambisonics-to-HRTF MagLS Decoder (`foa-hrtf-binaural-dsp`)](#)**  
  Modular vanilla JS + Web Audio API spatial acoustic bench featuring ACN/SN3D B-format encoding, live `W, X, Y, Z` `AnalyserNode` metering, virtual 8-speaker cube decoding, Magnitude Least-Squares (MagLS) binaural rendering, HTML5 Canvas radar, and swept-sine `RT60` room diagnostics.
* **[Project #12 — Real-Time Telemetry RX/TX Adaptive DSP (`edge-telemetry-biomedical-dsp`)](#)**  
  64-tap variable step-size **NLMS** adaptive interference canceller with calibrated MedRadio MMN presets (`413.07`, `418.08125`, `418.1375 MHz`), `453.225 MHz` LMR interferer suppression, analytic baseband routing, and FastAPI I/Q microservice interoperability.
* **[Project #13 — Geodetic & MGRS EW / SIGINT Suite (`geodetic-mgrs-sigint-sim`)](#)** *(Standalone Isolated Repo)*  
  ESM/ELINT spectrum modeling, geodetic-to-MGRS coordinate projection, and pulse descriptor simulation for unclassified aerospace and sovereign defense digital twins.

---

### Complete 14-Project DSP Simulation Ecosystem

| Track | Projects | Core DSP & Physics Primitives | Commercial Alignment |
| :--- | :--- | :--- | :--- |
| **Biomedical Telemetry, WBAN & BCI Middleware** | **#1** Breathing Biometric & Cymatic Engine<br>**#3** Sonified Biophysical Coherence Modeling<br>**#5** Toroidal Hemi-Sync<br>**#7** Cognitive Entrainment Matrix | Differential ingestion, 50/60 Hz notch & anti-phase kernels, Lissajous synchrony, Cole-Cole dielectric tissue loss, closed-loop ANS/HRV & EEG-aligned stimulus routing | WBAN / MedRadio prototyping, Wireless BCI middleware, neuro-telemetry |
| **Acoustic Diagnostics & Spatial Audio** | **#2** Bioacoustics Frequency Lab<br>**#4** Local Audio Lab<br>**#9** Audiovisual Synth Engine<br>**#10** 8-Octant Spatial Audio Matrix<br>**#14** FOA-to-HRTF MagLS Decoder | 96 kHz ultrasonic transducer sweeps, 180° polarity & THD+N checks, polyrhythmic LFOs, 3-axis zero-point HRTF panning, FOA ACN/SN3D MagLS binaural decoding | Acoustic hardware diagnostics, ultrasonic/vibroacoustic testing, XR & spatial audio SDKs |
| **Adaptive RF, Telecom & Defense Digital Twins** | **#6** Tactical SIGINT & Counter-Wave Synth<br>**#8** Sovereign Minimalist Shield<br>**#11** Optical-Acoustic Phase Bench<br>**#12** Real-Time Telemetry RX/TX Adaptive DSP<br>**#13** Geodetic & MGRS EW / SIGINT Suite | DSSS panspreading & Doppler lock, SSCG/LFSR masking, SFP/QSFP eye-diagram jitter sonification, 64-tap NLMS adaptive filtering, geodetic-to-MGRS projection | MedRadio coexistence, EMI/EMC simulation, telecom hardware & sovereign defense digital twins |

---

### Technical Stack & Workflow

* **Languages:** Python, JavaScript (ES6+), Kotlin (Android), HTML5, CSS3, Bash
* **DSP, Audio & APIs:** Web Audio API (`AudioWorklet`, `AnalyserNode`, `BiquadFilterNode`, HRTF `PannerNode`), FastAPI / Uvicorn, NumPy / SciPy, HTML5 Canvas, WebSockets / REST
* **Engineering Workflow:** Git & GitHub (atomic commits, branch isolation, SSH remotes, CI validation), Linux CLI (Termux & desktop), Google IT Automation with Python

---

### Contracting & Contact

Available for **asynchronous software engineering contracts**, **DSP/telemetry proof-of-concept builds**, and **interactive diagnostic web/Android prototypes**.

* **Email:** kamihenry@proton.me
* **Focus:** Biomedical & Edge Telemetry DSP · Acoustic Diagnostics · Spatial Audio · FastAPI / Client-Side Simulation Tools
