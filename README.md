# Deadliner

<div align="center">
  <img src="docs/assets/logo.png" alt="Deadliner Logo" width="120" height="120" style="border-radius: 20px;">
  <h3>Academic Hub, Desktop Workspace &amp; Google Calendar Sync</h3>
  <p>
    <strong>Never miss a university deadline or class again.</strong><br>
    Unified, local-first aggregation of Moodle, Google Classroom, and KSE Schedule directly into your Google Calendar.
  </p>

  <p>
    <a href="https://github.com/vkatsel/deadliner/actions"><img src="https://img.shields.io/badge/tests-202%20passed%20(100%25)-brightgreen?style=flat-square" alt="Tests"></a>
    <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square" alt="Python Version"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-purple?style=flat-square" alt="License"></a>
    <a href="https://vkatsel.github.io/deadliner/"><img src="https://img.shields.io/badge/docs-GitHub%20Pages-039be5?style=flat-square" alt="Docs"></a>
    <a href="https://github.com/vkatsel/deadliner/releases/latest"><img src="https://img.shields.io/badge/release-v2.0.0-57d296?style=flat-square" alt="Release"></a>
  </p>
</div>

---

## 🎯 What is Deadliner?

Students often navigate fragmented platforms: **Moodle LMS** for assignments, **Google Classroom** for seminar tasks, and **KSE Schedule** for university timetable updates.

**Deadliner** is an ADHD- and anxiety-informed, local-first CLI & desktop tool that brings all academic obligations into a single, color-coded Google Calendar.

### ✨ Key Features

- 🎯 **All-in-One Academic Aggregation:** Collects upcoming deadlines from Moodle & Google Classroom and class schedules from `schedule.kse.ua`.
- 🖥️ **Native Desktop GUI Workspace (`deadliner gui`):** Bilingual (EN/UA) PyWebView desktop interface for inspecting deadlines, KSE timetable, 1-click sync, and service setup.
- 🎨 **Strict Visual Color Coding in Google Calendar:**
  - 🔴 **Tomato Red (`#D50000`, Color #11):** Pending deadlines & coursework (with unambiguous midnight cutoff indicators, e.g., `23:59 (midnight cutoff)`).
  - ✅ **Basil Green (`#0B8043`, Color #10):** Submitted Moodle & Classroom assignments (`[✓ SUBMITTED]`).
  - 🟢 **Sage Green (`#33B679`, Color #2):** KSE Lectures & standard academic classes.
  - 🔵 **Peacock Blue (`#039BE5`, Color #7):** KSE Practices, labs, and interactive seminars.
- ⚡ **Native SSO Login:** Embedded PyWebView login for KSE Schedule (`deadliner login kse`) and Moodle SSO (`deadliner login moodle --webview`) with automatic token refresh.
- 🧹 **Cancellation & Rescheduling Reconciliation:** Cancelled or moved KSE classes and rescheduled Moodle/Classroom deadlines are automatically pruned or updated in place.
- ⏰ **24h Background Auto-Sync & OS Notifications:** Automated daily background synchronization via native Windows Task Scheduler (`pythonw.exe`) or Unix `crontab`, with native desktop alerts on auth/sync errors.
- ⚙️ **Granular Controls:** Toggle Google Classroom sync independently (`deadliner config classroom off`).
- 🔒 **Zero-Knowledge Privacy:** All credentials and tokens (`~/.deadliner.json`, `~/.deadliner_google_token.json`, `~/.deadliner/`) stay strictly on your machine. No telemetry, no remote servers.

---

## 📋 Prerequisites

Before installing, make sure you have:

1. **Python 3.10 or newer** — download from [python.org/downloads](https://www.python.org/downloads/).
   - **Windows:** During installation, check **"Add python.exe to PATH"**. Verify in PowerShell with `python --version`.
   - **macOS / Linux:** Verify in terminal with `python3 --version`.
2. **Git** *(optional)* — required only if cloning via `git clone` or installing via `git+https://...`. Otherwise, download and unzip the source archive from [GitHub Releases](https://github.com/vkatsel/deadliner/releases/latest).
3. **WebView Runtime** *(only for `deadliner gui` and `--webview` SSO)*:
   - **Windows 10/11:** Microsoft Edge WebView2 is pre-installed.
   - **macOS:** Built-in WebKit is used automatically.
   - **Linux:** Install GTK/WebKitGTK bindings (e.g., on Ubuntu/Debian: `sudo apt install python3-gi gir1.2-webkit2-4.1`).

---

## 🚀 Quickstart & Installation

> [!TIP]
> **Using a virtual environment (`.venv`) is strongly recommended.**
> It works identically on Windows, macOS, and Linux, installs all dependencies cleanly (`requests`, `google-auth`, `pywebview`, etc.), and avoids macOS/Linux PEP 668 (`externally-managed-environment`) errors.

### Option A: Standard Python `venv` (Recommended)

*Already cloned or unzipped the repository on your machine? Skip `git clone` and start from `cd deadliner`.*

#### Windows (PowerShell)

```powershell
git clone https://github.com/vkatsel/deadliner.git
cd deadliner
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

> **PowerShell blocked `Activate.ps1`?** Run once:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```
> Or skip activation completely and invoke Deadliner directly via `.\.venv\Scripts\python.exe -m deadliner`.

#### macOS / Linux (bash / zsh)

```bash
git clone https://github.com/vkatsel/deadliner.git
cd deadliner
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

---

### Option B: Alternatives (`uv` or Direct Git Install)

- **Using [`uv`](https://docs.astral.sh/uv/):**
  ```bash
  # From inside the cloned repository (uses uv.lock)
  uv sync
  uv run deadliner
  ```
  Or install as a standalone global CLI tool via `uv`:
  ```bash
  uv tool install git+https://github.com/vkatsel/deadliner.git
  ```

- **Direct install from GitHub without cloning** *(inside an activated virtual environment or via `pipx`)*:
  ```bash
  # With pipx (creates an isolated venv and adds `deadliner` to PATH automatically)
  pipx install git+https://github.com/vkatsel/deadliner.git

  # Or inside an already-activated venv
  python -m pip install git+https://github.com/vkatsel/deadliner.git
  ```

---

### 2. First Launch & Global `PATH` Setup

While your `.venv` is activated, you can run `deadliner` immediately:

```bash
deadliner          # Open the interactive CLI menu
deadliner gui      # Open the native Desktop GUI Workspace
```

If you want to type `deadliner` from **any** new terminal without activating `.venv` first, launch once via Python:

```bash
python -m deadliner
```

On first launch, Deadliner detects if its executable is missing from your system `PATH` and offers a 1-click setup prompt:

```text
==========================================================
  💡 Deadliner is not in your system PATH yet.
==========================================================
  Adding it allows you to type 'deadliner' from any terminal,
  without needing 'python -m deadliner'.
==========================================================
  Add 'deadliner' to PATH automatically? [Y/n]:
```

Press **Enter** (`Y`):
- **Windows:** Permanently appends the Scripts directory (`.venv\Scripts` or Python's `Scripts\`) to `HKCU\Environment\Path` and broadcasts `WM_SETTINGCHANGE`.
- **macOS / Linux:** Appends the `export PATH=...` entry to `~/.bashrc` and/or `~/.zshrc`.

**Open a new terminal window** (or run `source ~/.bashrc` / `source ~/.zshrc` on Unix), then run `deadliner` from anywhere:

```text
==========================================================
  DEADLINER — Academic Hub & Calendar Sync
==========================================================
[ Deadlines & Coursework ]
  1. Fetch upcoming deadlines (Moodle & Classroom)
  2. Sync deadlines to Google Calendar [Red]

[ KSE University Schedule ]
  3. Fetch KSE class schedule (Next 7 days)
  4. Sync KSE class schedule to Google Calendar [Green]

[ Automation & All-in-One ]
  5. Sync Everything [Deadlines + KSE Schedule]
  6. Auto-Sync Background Scheduler       [Active @ 08:00]

[ Account & Settings ]
  7. Login / Configure Services (Moodle / Google / KSE)
  8. Exit
  0. Launch Desktop GUI Workspace [Native Window]
==========================================================
Select an option [1-8]:
```

---

## 🔐 Authentication & First Sync

Configure all services in one place via `deadliner menu` &rarr; **Option 7** (or in the Desktop GUI via `deadliner gui`), or run the standalone commands below:

### 1. Moodle LMS
```bash
deadliner login moodle
```
- **Default (`--credentials`):** Enter your Moodle URL (`https://teaching.kse.org.ua` by default), your Moodle **username** (e.g. `vkatsel` — **not** your full `@kse.org.ua` email), and your local Moodle password. Deadliner authenticates via `POST /login/token.php` and saves your `moodle_mobile_app` token locally to `~/.deadliner.json`.
- **Alternative login modes:**
  - `deadliner login moodle --webview` (`--clean` to reset cached browser profile) — open native Google SSO WebView.
  - `deadliner login moodle --manual` — paste a Moodle Security Key directly from `/user/managetoken.php`.
  - `deadliner login moodle --url https://your.moodle.edu` — connect a custom Moodle portal.

### 2. Google OAuth (Calendar & Classroom)
```bash
deadliner login google
```

Deadliner uses a **Local-First / BYOK (Bring Your Own Key)** architecture for maximum privacy and zero shared cloud dependencies. Each user connects their own free personal Google Cloud Desktop OAuth credentials (`client_secret.json`):

> [!NOTE]
> **Personal Google Cloud Project (BYOK):**
> Creating Desktop OAuth credentials in Google Cloud is completely free and requires no billing information or domain verification.
> - 🌐 [Web Setup Guide (English)](https://vkatsel.github.io/deadliner/google_setup_guide.html)
> - 🌐 [Web Setup Guide (Ukrainian)](https://vkatsel.github.io/deadliner/uk/google_setup_guide.html)
> - 📖 [Local Markdown Guide](docs/specs/google_setup_guide.md)
> - *Direct import wizard:* `deadliner menu` &rarr; Option `7` &rarr; `e` (supports pasting raw JSON, drag-and-drop file path, or manual Client ID/Secret entry).

### 3. KSE University Schedule
```bash
deadliner login kse
```
- Opens an embedded native browser window displaying `schedule.kse.ua`.
- Click **"Sign in with Google"** with your `@kse.org.ua` account — Deadliner automatically captures your session, closes the window, and rotates refresh tokens in the background.
- **Options & fallbacks:**
  - `deadliner login kse --clean` — wipe cached browser profile and force a fresh login.
  - `deadliner login kse --clipboard` — 1-click clipboard sync fallback.
  - `deadliner login kse --manual` — manual token entry fallback.

### 4. Run Your First Full Sync
```bash
deadliner sync-all
```

---

## 💻 Complete CLI Reference

| Command | Description |
|---|---|
| `deadliner` or `deadliner menu` | Open the interactive navigation menu |
| `deadliner gui [--debug]` | Launch the native Desktop GUI Workspace (`--debug` enables WebView inspector) |
| `deadliner fetch` | Print upcoming deadlines from Moodle and Google Classroom |
| `deadliner sync` | Sync deadlines to Google Calendar as Tomato Red / Basil Green events |
| `deadliner schedule fetch [--days N \| --from YYYY-MM-DD --till YYYY-MM-DD]` | Print upcoming KSE classes (default: next 7 days) |
| `deadliner schedule sync [--days N \| --from YYYY-MM-DD --till YYYY-MM-DD]` | Sync KSE classes to Google Calendar (Green lectures, Blue practices) |
| `deadliner sync-all` | Run complete sync: deadlines + KSE class schedule |
| `deadliner config classroom [on\|off\|status]` | Enable, disable, or check Google Classroom sync state |
| `deadliner cron enable [--time HH:MM]` | Enable automated daily background synchronization (default: `08:00`) |
| `deadliner cron status` | Check status of the background scheduler and next run time |
| `deadliner cron disable` | Remove background sync task |
| `deadliner logs` (or `deadliner cron logs`) | View recent auto-sync execution logs (`~/.deadliner/sync.log`) |
| `deadliner login moodle [--webview\|--clean\|--manual\|--credentials\|--url URL]` | Connect Moodle via credentials (default), Google SSO WebView, or Security Key |
| `deadliner login google [--client-secrets PATH]` | Authenticate Google Calendar & Classroom via OAuth2 |
| `deadliner login kse [--clean\|--clipboard\|--manual]` | Connect KSE schedule account via WebView, clipboard, or manual token |
| `deadliner setup-path` | Permanently add `deadliner` to user `PATH` (Windows / Linux / macOS) |

---

## ⏰ 24h Background Auto-Sync

Deadliner integrates natively with your OS task scheduler so your calendar stays up to date automatically:
- **Windows:** Configured via `schtasks` using `pythonw.exe` (runs silently without popping up a console window).
- **macOS / Linux:** Configured via native `crontab`.

```bash
# Enable daily sync every morning at 08:00
deadliner cron enable --time 08:00

# Inspect recent background execution logs
deadliner logs
```

---

## 🛠️ Architecture & Development

Deadliner follows Clean Architecture and Single Responsibility principles:

```text
src/deadliner/
├── auth.py              # Moodle web service auth, WebView SSO & token validation
├── calendar_sync.py     # Google Calendar sync, deduplication, color coding & reconciliation
├── classroom_fetcher.py # Google Classroom Coursework & submission status API client
├── cli.py               # CLI argument parser, interactive menu & subcommands
├── formatter.py         # Terminal formatting & midnight cutoff calculations
├── google_auth.py       # Google OAuth2 InstalledAppFlow & secrets import
├── gui.py               # Native Desktop GUI window launcher (PyWebView)
├── gui_bridge.py        # Python <-> JS API bridge for the Desktop GUI
├── kse_auth.py          # KSE schedule WebView login, token extraction & auto-refresh
├── kse_fetcher.py       # KSE schedule REST API client
├── models.py            # Dataclasses (Assignment, ScheduleClass, AuthError, etc.)
├── moodle_fetcher.py    # Moodle core_calendar & mod_assign API client
├── notifier.py          # Cross-platform OS desktop notifications
├── path_util.py         # Cross-platform PATH configuration & executable detection
├── scheduler.py         # OS-native task scheduler (Windows schtasks / Unix cron)
├── storage.py           # Local storage abstraction layer
└── ui/                  # Desktop GUI static assets (index.html, styles.css, app.js)
```

### Setting Up for Development & Running Tests

Inside your activated `.venv`, install dev/test tools (`pytest`, `responses`, `ruff`) and run the test suite:

```bash
python -m pip install -r requirements.txt
python -m pip install -e .
pytest
ruff check src/ tests/
```

The test suite (202 tests) runs completely offline with zero external network calls (mocked via `responses` and `monkeypatch`).

---

## ❓ FAQ & Troubleshooting

### Q: `ModuleNotFoundError: No module named 'deadliner'` (or `'requests'` / `'webview'`)?
**A:** You either haven't installed the package into your current Python environment yet, or you forgot to activate `.venv`. From the project folder, activate your virtual environment and run:
- **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  python -m pip install -e .
  ```
- **macOS / Linux:**
  ```bash
  source .venv/bin/activate
  python -m pip install -e .
  ```

### Q: `deadliner: command not found` / `The term 'deadliner' is not recognized`?
**A:** Make sure your `.venv` is activated, OR add Deadliner permanently to your system `PATH` by running:
```bash
python -m deadliner setup-path
```
Then **close and open a new terminal window** so your shell reloads `PATH`.

### Q: On Windows, `python` opens the Microsoft Store or `pip` is not recognized?
**A:** Disable the Windows App Execution Alias (**Settings &rarr; Apps &rarr; Advanced app settings &rarr; App execution aliases** &rarr; turn off `python.exe` and `python3.exe`), reinstall Python 3.10+ from [python.org](https://www.python.org/downloads/) with **"Add python.exe to PATH"** checked, and always use `python -m pip` instead of bare `pip`.

### Q: On Linux / macOS, `pip install` fails with `error: externally-managed-environment` (PEP 668)?
**A:** Modern Linux distros and Homebrew Python block global `pip install`. Follow **Option A** above to install inside a `.venv` (or use `pipx` / `uv tool install`).

### Q: PowerShell says `Activate.ps1 cannot be loaded because running scripts is disabled`?
**A:** Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once in PowerShell, or run Deadliner without activating via `.\.venv\Scripts\python.exe -m deadliner`.

### Q: KSE credentials expired or login window closes immediately?
**A:** Deadliner automatically detects and purges expired tokens during `deadliner login kse`. To force a fresh session or switch Google accounts, run:
```bash
deadliner login kse --clean
```
You can also use `deadliner login kse --clipboard` as a 1-click fallback.

### Q: Google displays "Google hasn't verified this app" during login?
**A:** Because you created a personal Google Cloud project (BYOK), Google shows this warning for unverified desktop apps. Click **Advanced** &rarr; **Go to Deadliner (unsafe)** &rarr; Grant calendar/classroom permissions. All tokens remain strictly local on your machine.

### Q: `Error 403: access_denied` during Google login?
**A:** In your Google Cloud Console, open **OAuth Consent Screen &rarr; Test Users** and verify that your email address is added to the list.

### Q: Can I use Deadliner without Google Classroom?
**A:** Yes! Run `deadliner config classroom off`. Deadliner will only fetch and sync Moodle deadlines and KSE classes.

---

## 📄 Legal & Compliance

- **Privacy Policy:** [docs/privacy.html](https://vkatsel.github.io/deadliner/privacy.html)
- **Terms of Service:** [docs/terms.html](https://vkatsel.github.io/deadliner/terms.html)
- **License:** [MIT License](LICENSE)
