<div align="center">

# ❄️ Gorengan WOS Bot
### *Automated Discord Utility for Whiteout Survival Alliances*

A specialized Python bot designed to automate alliance management, track giftcodes, and process OCR captcha data for Whiteout Survival.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Discloud](https://img.shields.io/badge/Deploy-DisCloud-5865F2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Development-4EAA25?style=for-the-badge)

<br/>

[![Join Discord](https://img.shields.io/badge/Gorengan_Server-Join_Discord_Server-7289DA?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/khDkWVSK4)

</div>

---

### 🚀 Features & Capabilities

* 🎁 **Giftcode Redeemer & Logs:** Automated tracking and distribution logs for server giftcodes.
* 🧩 **Captcha Recognition:** Integrated image processing (`captcha_images`) for automated verification.
* 🛡️ **Alliance Management:** Modular cogs system for tracking troop milestones and server commands.
* 💾 **Backup & State Management:** Automated database state logging and local backups.

---

### 🏗️ Project Structure

```text
Gorengan-WOS-Bot /
├── backups/          # Local database & state backups
├── captcha_images/   # OCR & Verification templates
├── cogs/             # Modular bot commands & listeners
├── db/               # SQLite / local storage databases
├── docker/           # Container configurations
├── fonts/            # Custom fonts for image generation
├── giftcode_logs/    # Giftcode execution logs
├── log/              # Bot runtime logs
├── models/           # Data models & schemas
├── discloud.config   # Deployment configuration
└── main.py           # Core bot entry point
