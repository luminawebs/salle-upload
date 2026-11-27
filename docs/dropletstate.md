# Remote Droplet Current State & Architecture Source of Truth

This document outlines the exact environment, reverse-proxy mappings, hardware constraints, and service configurations for the live deployment on the DigitalOcean Droplet. Read this file before recommending any script execution, dependency upgrades, or configuration changes.

---

## 1. Hardware Constraints & Emergency Virtual Memory
* **CPU/RAM:** 2 vCPU / 2 GB RAM / 25 GB SSD (DigitalOcean Basic, Regular, $18/mo). Resized on 2026-11-26 from 1 vCPU / 1 GB (originally 512 MB): a course run took 79 min, mostly the single CPU rendering Moodle pages. The hostname still says `512mb`.
* **Downscale possible:** The resize was "CPU and RAM only" (disk kept at 25 GB), so the Droplet can be scaled back down to a smaller plan.
* **Swap:** A **2GB Swap File** is mounted permanently at `/swapfile`. Since the resize it sits unused (0 MB) in normal operation; heavy swap use during a run means RAM is short again.
* **Constraint:** Avoid spiking parallel processes (multi-threaded browser automation, heavy npm builds) while a course run is active.
* **Browser:** Chrome refuses 3D model files (`*.glb`, `*.gltf`, e.g. the theme's `personaje.glb`) via `core/driver_setup.py`; the automation never needs them.

---

## 2. Monolithic Application Architecture (Unified App Setup)
The original split architecture has been consolidated. The `salle-upload` project now serves as an all-in-one unified production platform handling both the documentation analysis and Moodle background automation workflows simultaneously.

* **Repository Active Root:** `/var/www/salle_automate`
* **Active Git Branch:** `salleAI-ui-consolidation` (deploy: `git pull && systemctl restart salle-automate`)
* **Isolated Runtime:** Virtual environment initialized at `/var/www/salle_automate/venv` (Python 3.12).

---

## 3. Nginx Reverse Proxy Routing Matrix
Nginx handles traffic on public port `80` and splits requests between static compiled assets and the FastAPI application layer based on structural URL prefixes:

| Public URL Path | Proxy/Alias Target | Purpose | Connection Rules |
| :--- | :--- | :--- | :--- |
| `http://157.230.50.37/` | `/var/www/salle_automate/frontend/dist/` | Vite Production Frontend App | Served directly as static files. |
| `http://157.230.50.37/automate/api` | `http://127.0.0.1:8000/api` | FastAPI Python Backend Engine | Reverse proxy traffic forwarder. |

### Critical SSE Configuration for `/automate/api`
To allow the live log stream interface (`/api/logs`) to function through Server-Sent Events (SSE) without buffer timeout crashes, Nginx has buffering disabled and extended timeouts locked in:
```nginx
proxy_set_header Connection '';
proxy_http_version 1.1;
chunked_transfer_encoding off;
proxy_buffering off;
proxy_read_timeout 3600s;
client_max_body_size 50M; # Overrides Nginx 1MB default file upload restriction



### 🛑 CRITICAL REPOSITORY GUARDRAIL: DO NOT INSTALL CHROMIUM

```bash
# NEVER RUN THESE COMMANDS ON THIS PRODUCTION SERVER:
sudo apt-get install -y chromium-browser chromium-chromedriver

Why it is strictly forbidden (Systemic Reasons):

    Severe Storage Exhaustion & Terminal Locks (No space left on device): The Droplet operates on a constrained hard drive (/dev/vda1; 10 GB originally, 25 GB now). When running standard Ubuntu package managers (apt), installing chromium-browser triggers the downloading and structural deployment of the Snapd core ecosystem. This process completely consumes all remaining available disk blocks, throwing a fatal No space left on device exception. This explicitly breaks the low-level dpkg state machine file handles (/var/cache/debconf/templates.dat-new), locks the frontend installer, and freezes terminal input entirely.

    Snapd Daemon Memory Throttling: Ubuntu's Snap subsystem wraps target binaries in heavily containerized, isolated sandbox environments. On small hardware like this (originally 1 vCPU / 512 MB RAM), running the snap background layers consumes massive amounts of RAM and forces an uncontrollable snapd restart loop. This creates extreme resource exhaustion, choking out the 2GB Swap space file and causing the kernel's Out-Of-Memory (OOM) killer to drop active production connections.

    Redundant Engine Conflict: The Droplet already features a perfectly clean, native installation of Google Chrome Stable (google-chrome-stable) acting as the global system binary. Forcing a concurrent Chromium/Snap installation is completely redundant and causes binary mapping confusion inside the automation scripts.

Correct Action for AI Agents / Maintainers:

    Leave System Packages Intact: Do not try to solve browser dependency issues via apt or snap.

    Rely on Selenium Manager: The automated Python architecture utilizes Selenium 4's built-in Selenium Manager. It automatically discovers, couples, and routes the lightweight, native Google Chrome installation on the Droplet dynamically at runtime without any hardcoded driver binary strings or .env path keys required.

    Maintain Low-RAM Headless Flags: Keep browser operational arguments locked to --headless=new, --disable-gpu, --no-sandbox, and --disable-dev-shm-usage to protect server persistence.

    What is actually installed and running on Droplet is Google Chrome Stable (the official, native browser from Google) instead of the community-maintained Chromium build.