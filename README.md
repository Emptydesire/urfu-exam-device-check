# Exam Device Check

A single-file, zero-dependency, trilingual pre-exam device check for Safe Exam Browser (SEB) and modern desktop browsers. It checks the things that commonly go wrong before an online exam and shows the result in a calm, light interface.

**中文简介：** 这是一个独立的考前设备自检页面，支持中文、English 和 Русский。它可以检查摄像头、麦克风与实时 dBFS 电平、扬声器、键盘、鼠标／触控板、显示器、刷新率、时间和 UrFU 考试入口的网络延迟。

**Кратко по-русски:** это автономная страница проверки оборудования перед онлайн-экзаменом с интерфейсом на китайском, английском и русском языках. Она проверяет камеру, микрофон и уровень dBFS, динамики, клавиатуру, мышь или тачпад, экран, сеть и другие параметры.

> **Unofficial project.** This repository is not affiliated with or endorsed by Ural Federal University (UrFU), Safe Exam Browser, or their developers. It is a preflight diagnostic, not an exam client, proctoring system, or official exam result.

## What it checks

| Area | What you get |
| --- | --- |
| Camera | Live mirrored preview, camera name, resolution and measured frame rate |
| Microphone | Real-time input level in **dBFS**, captured peak in dBFS, −60 to 0 dBFS meter and voice activity confirmation |
| Speaker / headphones | Quiet 587 Hz test tone followed by an explicit “heard it?” confirmation |
| Keyboard | A short typing task with per-character feedback, last key, physical key code and key-press count |
| Mouse / trackpad | Click counter, wheel/two-finger scroll counter and pointer coordinates |
| System | OS/platform label, browser engine, display size, pixel ratio, color depth, measured refresh rate and live clock |
| Network | Browser online state and measured HTTP reachability / latency to the UrFU exam portal |
| Overall readiness | Seven independent checks, progress ring and a single reset button |

The interface is available in:

- **中文**
- **English**
- **Русский**

Use the language selector in the upper-right corner. The choice is remembered locally; switching languages reloads the page and reruns the checks.

## Quick start

Requirements: Python 3.9 or newer for the optional local server. There are no third-party packages, build steps, fonts, trackers, or CDN assets.

```bash
git clone https://github.com/Emptydesire/urfu-exam-device-check.git
cd urfu-exam-device-check
python3 server.py
```

Open <http://localhost:8765/> in a current version of Safari, Chrome, Edge, or Firefox. Allow camera and microphone access when your browser asks.

You can also open `index.html` directly from disk. The bundled loopback server is recommended because it provides a stable secure-context origin for media access and matches the example SEB configuration.

## Run inside Safe Exam Browser

1. Start the local server with `python3 server.py`.
2. Open `seb-config.example.seb` with Safe Exam Browser.
3. On macOS, allow **Safe Exam Browser** to use the camera and microphone in **System Settings → Privacy & Security** if prompted.

The example configuration is a deliberately permissive **diagnostic** profile:

- starts at `http://localhost:8765/`;
- allows camera and microphone capture for web applications;
- uses classic kiosk mode;
- leaves reload and quitting available;
- disables accessibility-app termination so local automation/testing can continue.

It is **not** a hardened exam profile and must not be used to administer a proctored test. To use another URL, generate your own SEB configuration or replace `startURL` in a private copy. Institutional exam configurations remain under the control of the exam provider.

## Language support

All interface copy, changing badges, device-reading explanations, permission errors, and interaction feedback have English and Russian translations. The three-language dictionary is embedded in `index.html`, so the project remains a single portable file with no runtime translation service.

To add or improve a translation, search for `var I18N` inside `index.html`. Keys are the Chinese source strings; English and Russian values are plain strings. Missing keys fall back to the source text.

## Privacy and security

- Camera frames are rendered only in the local `<video>` element. Frames are never recorded or transmitted.
- Microphone samples are converted to RMS and peak values in memory to draw the dBFS meter. Audio is never recorded or transmitted.
- The page contains **no analytics, telemetry, cookies, third-party scripts, remote fonts, or report endpoint**.
- The only outbound request made by the application is a `no-cors`, no-credentials `GET` to `https://exam1.urfu.ru/login/index.php` used as a reachability probe. Remove `checkNetwork()` in a fork if you do not want that request.
- The language preference is stored in `localStorage` when the browser permits it. Nothing else is persisted by the page.
- The local Python server reads `index.html` from disk and serves only that page on loopback. It collects no data.

**dBFS is not dB SPL.** The decibel readout is relative digital input level. Converting it to calibrated sound pressure level would require a known microphone sensitivity and gain calibration, which a web page cannot assume. Quiet rooms read low; normal speech should make the value, bar, and peak move. This is sufficient for a microphone sanity check.

## Accuracy notes

- Camera resolution and frame rate are whatever the browser/SEB WebView actually negotiates; they are measured from presented frames.
- Display refresh-rate is estimated over a short `requestAnimationFrame` sample. The OS can throttle or vary it.
- HTTP latency is a single cold browser request to the public login page. It is an availability indicator, not a guarantee about the load or policy of the real exam server.
- Speaker output cannot be detected programmatically, so that check requires you to confirm honestly whether you heard the tone.
- A page cannot inspect every OS or hardware setting. It does not replace the exam provider’s official proctoring/equipment check.

## Project layout

```text
.
├── index.html                 # entire application: UI, checks, i18n, no dependencies
├── server.py                  # optional loopback-only static server
├── seb-config.example.seb     # permissive local diagnostic config for SEB
├── LICENSE                    # MIT
└── README.md
```

## Contributing

Bug reports and focused pull requests are welcome. Useful contributions include:

- clearer wording or fixes for English/Russian translations;
- additional privacy-preserving checks that are useful before exams;
- accessibility and responsive-layout improvements;
- tests for browser/SEB compatibility.

Please keep the project dependency-free and never add analytics, recording, uploads, or third-party requests.

## License

[MIT](LICENSE)
