<div align="center">

**English**　 | 　[简体中文](README.zh-CN.md)　 | 　[Русский](README.ru.md)

<img src="assets/banner-en.svg" alt="Exam Device Check — camera, microphone dBFS, keyboard, pointer, speaker and network" width="100%">

# Exam Device Check

**A calm, independent preflight check for online-exam equipment.**

<code>MIT License</code>　 <code>Single HTML file</code>　 <code>Zero dependencies</code>　 <code>No telemetry</code>

<p>
  <a href="https://github.com/Emptydesire/urfu-exam-device-check/releases/latest/download/ExamDeviceCheck.seb"><img src="assets/download-en.svg" alt="Download ExamDeviceCheck.seb" height="56"></a>
  &nbsp; <a href="https://emptydesire.github.io/urfu-exam-device-check/"><img src="assets/open-en.svg" alt="Open the online device check" height="56"></a>
</p>

[Overview](#overview) · [Checks](#checks) · [Privacy](#privacy) · [Quick start](#quick-start) · [SEB guide](#seb) · [Contributing](#contributing) · [Donations](#support)

</div>

---

> [!IMPORTANT]
> **Unofficial community project.** This repository is not affiliated with, endorsed by, or operated by Ural Federal University (UrFU), Safe Exam Browser (SEB), ETH Zurich, or any proctoring provider. It is a pre-exam hardware and permission diagnostic — not an exam client, secure browser, proctoring service, or official exam result.

<a id="overview"></a>

## Overview

Online exams tend to fail for ordinary reasons: the camera is blocked by a privacy setting, the selected microphone is muted, the browser can hear the microphone but the user cannot hear the speaker, the network is behind a captive portal, or a keyboard layout types the wrong characters. **Exam Device Check** puts those checks on one page so they can be completed before exam day instead of being discovered while the clock is running.

The application is deliberately small. The complete interface, styling, diagnostic logic, and Chinese–English–Russian translations live in one readable <code>index.html</code> file. There is no framework, package manager, build pipeline, CDN, remote font, analytics library, or account system. The hosted check runs directly from GitHub Pages, so candidates can simply download the config and open it. Python remains optional as a loopback preview server for development and offline use.

The diagnostic separates **automatic checks** (environment, camera, microphone, exam-portal reachability) from **interactive checks** (keyboard, mouse/trackpad, speaker). A green automatic result means the browser received real data from that subsystem. A complete green result requires the user to finish the three interactive tests as well.

The interface uses a warm, light palette, generous spacing, quiet typography, and restrained motion. It was designed to remain readable under exam stress and to look at home beside macOS and Safe Exam Browser rather than imitating a dark “hacker dashboard”.

<a id="checks"></a>

## What it checks

| # | Area | Automatic or interactive | What is verified | What you see |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **System environment** | Automatic | Browser media interfaces, Web Audio support, platform, browser engine, display size, pixel ratio, color depth, measured display refresh rate, local clock and page focus | Live specification list and seven-item readiness ring |
| 2 | **Camera** | Automatic | Camera permission, a live track, presented video frames, negotiated resolution and measured frame rate | Mirrored real-time preview, camera name, resolution, FPS and video state |
| 3 | **Microphone** | Automatic | Input permission, an active audio track, real-time RMS level, peak level and sustained sound capture | Large **dBFS** reading, peak-hold dBFS, −60…0 dBFS meter and voice-response confirmation |
| 4 | **Keyboard** | Interactive | Individual key-down/up events, physical key codes, character entry and correction with Backspace | Short typing challenge <code>Exam 2026</code>, per-character progress, last keycap and key count |
| 5 | **Mouse / trackpad** | Interactive | Pointer-down events and wheel/two-finger scrolling | Click counter, scroll counter and pointer coordinates inside a dedicated test pad |
| 6 | **Speaker / headphones** | Interactive, user-confirmed | Web Audio output path and whether the user can actually hear a soft test tone | A quiet 587 Hz tone followed by an explicit “heard it / did not hear it” decision |
| 7 | **Network** | Automatic | Browser online state and an actual no-credentials HTTP request to the public UrFU exam portal | Reachability result and measured request latency in milliseconds |

All seven checks contribute to the readiness ring. A failed automatic check turns the relevant badge and overall state red. A pending interactive check stays amber until the user completes it.

### Typing challenge

The keyboard card asks for <code>Exam 2026</code>. The capital <code>E</code> must be typed as an uppercase letter, and the two parts are separated by **one ordinary Space key press**. A dashed blank in the target is labelled “Space” in the current interface language; it is not a character to type. Backspace works normally. The last physical key and the number of key-down events are shown for diagnostics.

### Mouse and trackpad

Click anywhere in the pointer pad, then scroll with a mouse wheel or a two-finger trackpad gesture. One click and at least one scroll event are required. Coordinates are displayed only to confirm pointer movement inside the pad.

### Speaker test

Clicking **Play tone** produces a low-volume 587 Hz sine tone for roughly 1.75 seconds. Browsers cannot reliably detect whether a human heard sound from the output device, so the page prompts you to confirm. Choose “heard it” only if the tone was actually audible. If not, check system volume, mute state, selected output device, headphones, and headphone connections.

<a id="languages"></a>

## Interface languages

The application supports three complete interface languages:

- **English**
- **简体中文**
- **Русский**

Use the segmented selector in the upper-right corner of the application. Only the selected language is displayed. Changing the language stores the preference locally, reloads the page, and reruns the diagnostic so labels, live badges, error messages and instructions stay consistent. Each language translation is embedded in the page; no online translation service is contacted.

<a id="privacy"></a>

## Privacy and data flow

Privacy is a design constraint, not an afterthought.

- **Camera:** Video tracks are attached only to the local <code>&lt;video&gt;</code> element and shown as a mirrored preview. Frames are counted and measured locally. They are never recorded, saved, uploaded, or sent to another peer.
- **Microphone:** Audio samples are analysed in memory with the Web Audio API to calculate RMS, peak amplitude and dBFS. No audio buffer is saved. No recording is created or transmitted.
- **Keyboard and pointer:** Key codes, counts and click coordinates are shown on the page for the current session. The typing challenge is not sent anywhere and is cleared when the page reloads.
- **Network:** The page itself makes one outbound request: a cache-bypassing, <code>no-cors</code>, credentials-free <code>GET</code> to <code>https://exam1.urfu.ru/login/index.php</code> with a cache-busting query parameter. It does not log in, read the response, submit data, or inspect cookies. The request exists only to measure whether that public host can be reached. Fork owners who do not want this request can remove the <code>checkNetwork()</code> call.
- **Local storage:** Only the selected interface language is written to <code>localStorage</code>, when available. No identifiers, readings, device names, or history are stored.
- **Server:** The optional Python server serves <code>index.html</code> from disk on the loopback interface. It has no database, upload handler, report endpoint, analytics, or access log output.

There are no third-party scripts, fonts, images, pixels, cookies, or telemetry services. The page is self-contained and works without a network connection for every check except the optional exam-portal probe.

<a id="quick-start"></a>

## Quick start

### Option A — recommended for SEB: download and open the config

1. Click **Download SEB config** above, or use the direct asset link: [ExamDeviceCheck.seb](https://github.com/Emptydesire/urfu-exam-device-check/releases/latest/download/ExamDeviceCheck.seb).
2. Save the small <code>.seb</code> file. No Python server or manual configuration is required.
3. Double-click the downloaded <code>ExamDeviceCheck.seb</code>. Safe Exam Browser launches and automatically opens the hosted HTTPS check at <https://emptydesire.github.io/urfu-exam-device-check/>.
4. The profile already enables camera and microphone capture for the hosted web application. On the first run, macOS may still show its own security prompt; choose **Allow** once for Safe Exam Browser. A downloaded configuration cannot silently change macOS privacy permissions — that confirmation is enforced by the operating system.
5. Speak, type the short phrase, click and scroll in the pointer pad, and confirm the test tone.

An internet connection is needed for the hosted page and the UrFU portal latency probe. If your system asks which application should open a <code>.seb</code> file, select Safe Exam Browser, or drag the downloaded file onto the Safe Exam Browser application.

### Option B — open the hosted page in a normal browser

Open <https://emptydesire.github.io/urfu-exam-device-check/> directly in a current desktop browser. Allow camera and microphone access when prompted, then complete the same checks. The page and its three-language dictionary are served from this repository's GitHub Pages site.

### Option C — optional local server for development or offline use

Requirements: Python 3.9 or newer. No third-party packages are needed. This route is useful when editing the page, testing a fork, or previewing without the hosted site.

~~~bash
git clone https://github.com/Emptydesire/urfu-exam-device-check.git
cd urfu-exam-device-check
python3 server.py
~~~

On Windows, <code>py server.py</code> is usually equivalent. Open <http://localhost:8765/>. The server listens only on <code>127.0.0.1:8765</code> by default, never exposes the page to the local network unless <code>--host</code> is explicitly overridden, and stops with <code>Ctrl+C</code>. The standalone <code>index.html</code> can also be opened directly from disk.

<a id="seb"></a>

## Running inside Safe Exam Browser

The official UrFU-style SEB quiz check is useful for validating a Moodle configuration, but it does not necessarily call the camera or microphone. This project exercises those hardware paths separately.

### One-click candidate workflow

1. Download [ExamDeviceCheck.seb](https://github.com/Emptydesire/urfu-exam-device-check/releases/latest/download/ExamDeviceCheck.seb).
2. Double-click the downloaded file. SEB opens the hosted check automatically.
3. On the first run only, allow SEB in the macOS camera and microphone privacy prompts if they appear. These switches can later be reviewed in **System Settings → Privacy & Security → Camera / Microphone**.
4. Speak normally until the microphone check turns green. Confirm that the dBFS reading, bar and peak move.
5. Complete the keyboard, pointer and speaker tests.

### What <code>ExamDeviceCheck.seb</code> does

This is a deliberately permissive **diagnostic profile**. It sets <code>startURL</code> to the project's GitHub Pages address, enables browser camera and microphone capture, uses classic kiosk mode, keeps reload and normal quitting available, and disables accessibility-app detection so local testing tools can continue to run. Camera and microphone are the only media permissions enabled; screen capture is not enabled by this profile.

> [!WARNING]
> The downloaded profile is not a hardened exam configuration. It has no URL filter, no quit password, and no remote-proctoring controls. Never use it to administer an assessed or proctored exam. For institutional use, create a configuration under your own security policy and point it at the exact origin you control.

For local development, make a private copy and replace <code>startURL</code> with your own hosted or loopback address. Do not publish an absolute path from another person's computer.

<a id="decibels"></a>

## Understanding the microphone decibel reading

The microphone card displays two decibel values:

- **Current input level** — short-term RMS level in dBFS, updated continuously.
- **Captured peak** — the largest instantaneous sample observed since the page opened, shown in dBFS.

**dBFS means decibels relative to full scale.** It is a digital level, not calibrated sound pressure in pascals or dB SPL. A value near 0 dBFS is close to digital clipping; quiet room noise may sit near −60 dBFS or below the display floor; ordinary speech should cause the reading to rise noticeably. No universal mapping from dBFS to physical loudness exists because microphone sensitivity, hardware gain, automatic gain control, browser processing and the environment all differ.

The meter spans −60 to 0 dBFS. A thin marker holds the peak position. Sustained microphone sound above the activity threshold marks the microphone check as working. Use the reading as a relative “is my voice reaching the browser?” instrument, not as a certified sound-level meter.

<a id="results"></a>

## Interpreting results

| Result | Meaning | Suggested action |
| :--- | :--- | :--- |
| Camera red / unavailable | Permission denied, no camera, or device busy | Close other camera apps; review macOS privacy permission; reconnect an external camera; press **Check again** |
| Camera green but FPS is low | Frames are arriving, but the browser negotiated a low rate or the machine is busy | Close heavy apps, check lighting, reconnect a USB camera, and retest |
| Microphone red | Permission, device, or audio-analysis failure | Check privacy permission and selected input device; close apps using audio input; rerun |
| Microphone amber | Access succeeded, but no sufficiently loud sound has been detected yet | Speak normally toward the microphone and watch dBFS rise |
| Speaker confirmation red | You reported no audible tone | Raise system volume, unmute, select the correct output, check headphones, and play again |
| Keyboard stays amber | The phrase is incomplete, has incorrect case, or used something other than a normal Space between words | Clear the field and type <code>Exam 2026</code> exactly |
| Pointer stays amber | Only clicking or only scrolling has been detected | Click once inside the test pad and then scroll with the wheel or a two-finger trackpad gesture |
| Network red / timeout | The exam portal probe failed or the browser reports offline | Check Wi-Fi/Ethernet, captive portal, VPN/proxy, DNS, and try **Test again** |
| Several device checks fail together | Browser-wide permission problem or media service conflict | Verify SEB/browser permissions, restart the browser, and check whether another app holds the device |

<a id="limits"></a>

## Accuracy, compatibility and limitations

- **Tested environment:** macOS 27.2.1 with Safe Exam Browser 3.7.2 (Build 88609), using its Safari 18.3/WebKit engine on a MacBook Air. In that environment the page opened the 1280×720 camera at roughly 30 frames per second, produced live dBFS readings, completed the exam-portal probe, and exposed the three language switches.
- **Other browsers:** The implementation uses standard <code>getUserMedia</code>, Web Audio, pointer, keyboard and DOM APIs expected to work in current Safari, Chrome, Edge and Firefox. Other combinations have not been exhaustively tested; reports are welcome.
- **SEB versions:** The bundled example was tested with SEB 3.7.2 on macOS. Config keys and kiosk behaviour differ on Windows and other versions. Do not assume the example config is portable to every SEB release.
- **Camera readings:** Resolution and FPS are what the WebView negotiates and what the page measures from presented frames. Low light or CPU load can reduce the rate.
- **Refresh rate:** Estimated from a short <code>requestAnimationFrame</code> sample. ProMotion/adaptive displays, background throttling and power saving can change it.
- **Network latency:** A single cold browser request is an availability signal, not a guarantee that the actual exam server will be fast, reachable or configured correctly later.
- **Speaker:** Physical audibility requires human confirmation.
- **System coverage:** A browser page cannot reliably enumerate every monitor, verify secure boot, inspect arbitrary native processes, or reproduce the official proctor’s checks.

This project helps catch common local problems. It does **not** replace the instructions, equipment test or trial provided by your university or exam provider.

<a id="troubleshooting"></a>

## Troubleshooting

### Camera or microphone is denied

Open **System Settings → Privacy & Security → Camera** and **Microphone** on macOS. Enable Safe Exam Browser for SEB testing, or the browser you are using. If the application is not listed, launch it once and trigger the relevant device from inside that application; macOS adds apps after they request access.

### The microphone level stays near −60 dBFS

Speak close enough to the input, verify the selected input device in system sound settings, unmute hardware controls, close apps using the microphone, and disable aggressive noise suppression or virtual-audio routing if present.

### The speaker test is silent

Check the macOS output device and volume, disconnect or reconnect headphones, disable mute, and play the tone again. Headphones are recommended when testing near other people.

### Network probe fails although websites open

VPNs, proxy rules, captive portals, private DNS and firewall policies may block <code>exam1.urfu.ru</code>. Test with the network policy you expect to use for the exam and follow the university’s VPN instructions if one is required.

### SEB opens the page but cannot see the server

Option C requires <code>server.py</code> to be running: confirm that <http://localhost:8765/> opens in an ordinary browser on the same computer and that your private local SEB config uses that host and port. The published <code>ExamDeviceCheck.seb</code> intentionally opens the hosted GitHub Pages site and does not need a local server.

<a id="structure"></a>

## Project structure

~~~text
urfu-exam-device-check/
├── index.html                 complete application and embedded i18n dictionary
├── server.py                  optional loopback-only static server
├── ExamDeviceCheck.seb        hosted diagnostic profile for one-click SEB launch
├── assets/                    localized SVG banners and download buttons
├── README.md                  English documentation
├── README.zh-CN.md            Simplified Chinese documentation
├── README.ru.md               Russian documentation
├── LICENSE                    MIT
└── .gitignore
~~~

All runtime code is in <code>index.html</code>. The three README files are complete native-language documents rather than mixed-language fragments.

<a id="contributing"></a>

## Contributing

Focused bug reports and pull requests are welcome in English, Chinese or Russian.

Useful contributions include:

- reproducible browser/OS/SEB compatibility findings;
- clearer wording or corrections in any of the three translations;
- accessibility, contrast, keyboard-navigation and responsive-layout improvements;
- small privacy-preserving checks that directly help exam readiness;
- documentation improvements.

Please keep the project dependency-free. Pull requests must not add analytics, recording, uploads, advertising, remote assets or hidden network requests. Changes to a visible string should normally update all three languages.

When reporting a problem, include operating system and version, browser or SEB version, which check failed, exact error text, and reproduction steps. Do not attach recordings, identity documents, exam questions, cookies, credentials, or personal screenshots.

<a id="support"></a>

## Legal notice and voluntary donations

### Legal notice

This project is an independent technical and educational utility. It is provided as-is without any warranty of fitness for a particular exam, institution or proctoring system. Users are responsible for following their university’s exam rules and applicable law. Nothing in this repository is legal, academic or security advice.

### Supporting maintenance

If you would like to support ongoing maintenance, voluntary donations are accepted **only in USDT or USDC** on the networks below. A donation is entirely optional, is not a purchase, and does not guarantee any service, priority support, feature or reward.

| Network | Asset accepted | Receiving address |
| :--- | :--- | :--- |
| **Ethereum (ETH)** | USDT or USDC only | <code>0xba16652ff3fa0d5b726ce1bb97e9c28bc9bc5efc</code> |
| **BNB Chain** | USDT or USDC only | <code>0xba16652ff3fa0d5b726ce1bb97e9c28bc9bc5efc</code> |
| **TRON Chain** | USDT or USDC only | <code>TFaTEkxQFtF6SV67qhHgg4kPqwHU4ZQgyb</code> |

> [!CAUTION]
> Before sending, confirm that both the **token/asset** and the **network** match. Check the complete address character by character. Do not use an address copied from an email, chat message or modified document. Blockchain transfers are generally irreversible, and tokens sent on the wrong network or unsupported assets may be lost. The same hexadecimal address is intentionally used on Ethereum and BNB Chain; they are different networks.

Only USDT or USDC is accepted. Do not send ETH, BNB, TRX, BTC or any other asset.

<a id="license"></a>

## License

Original project code and documentation are released under the [MIT License](LICENSE).

---

<div align="center">

**English**　 | 　[简体中文](README.zh-CN.md)　 | 　[Русский](README.ru.md)

Made for calmer exam mornings.

</div>
