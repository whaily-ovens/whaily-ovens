<h1 align="center">Maxim Kuchin — whaily_ovens</h1>

<p align="center">
  Aspiring offensive-security specialist · web pentesting &amp; security tooling<br>
  <sub>1st-year Cybersecurity student @ SPbPU · learning in public, building my own tools</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Web%20Security-36e0a0?style=flat-square">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=c&logoColor=white">
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white">
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white">
</p>

---

### 👋 About

I'm a first-year cybersecurity student at **Peter the Great St. Petersburg Polytechnic University (SPbPU)**, teaching myself **offensive web security** with the goal of landing a security internship. I learn by doing — solving labs, then turning what I learn into my own tools and write-ups.

- 🔭 **Currently:** PortSwigger Web Security Academy — SQL injection, XSS (reflected / stored / DOM), filter &amp; WAF bypass
- 🛠️ **Toolbox:** Python, C/C++, Burp Suite, Kali Linux, Git
- 🎯 **Goal:** security internship → pentester / AppSec
- 📫 **Reach me:** [Telegram @whaily_ovens](https://t.me/whaily_ovens)

---

### 🔐 Featured: security tooling

**[blind-sqli-extractor](https://github.com/whaily-ovens/blind-sqli-extractor)** — a blind SQL injection data extractor in Python.
Pulls data out of a target one yes/no question at a time, rebuilding each character with a **binary search** (~7 requests/char instead of ~95). Boolean / time-based / status oracles, multi-threaded, 5 database engines, ships with a safe local demo target.

> `python blind_sqli.py --dbms postgresql -u "https://target/" --cookie "TrackingId=x*" -q "SELECT password FROM users WHERE username='administrator'"`

**[writeups](https://github.com/whaily-ovens/writeups)** — my notes &amp; walkthroughs of the labs and challenges I solve.

---

### 🧰 Other projects (hardware &amp; systems tinkering)

| Project | What it is |
|---|---|
| **flipper-base-converter** | Flipper Zero app — number-base converter |
| **flipper-wav-playlist** | Flipper Zero — WAV playlist tool |
| **USBBAD** | USB HID / BadUSB experiments |
| **linux-PID-analyzer** | Linux process analyzer (C++) |
| **firmware** | ESP32 firmware (Bruce fork) tinkering |

---

<p align="center"><sub>Learning offensive security the honest way — one lab, one tool, one write-up at a time.</sub></p>
