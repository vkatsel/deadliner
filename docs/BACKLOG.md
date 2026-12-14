# Deadliner Product Backlog & Engineering Roadmap

_Last Updated: 2026-12-14_  
_Current Milestone: Deadliner v2.0_  
_Total Automated Tests: 202 passing_

---

## 🏆 1. Completed in Deadliner 2.0 (Shipped Milestones)

| Feature / Issue                           | Description                                                                                                                                                                                 | Component                                                       | Status     |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ---------- |
| **Native KSE Web Login**                  | Embedded secure WebView (Edge WebView2 / WebKit) for `schedule.kse.ua` with Google OAuth popup handling and desktop Chrome User-Agent spoofing. Eliminates all DevTools/F12 manual pasting. | `kse_auth.py`                                                   | 🟢 Shipped |
| **Native Moodle Google SSO Login**        | Embedded PyWebView Google SSO handshake via `admin/tool/mobile/launch.php` with custom-scheme interception (`moodlemobile://token=`), `/user/managetoken.php` fallback, and Desktop GUI integration. | `auth.py`, `kse_auth.py`, `gui_bridge.py`                       | 🟢 Shipped |
| **Safety-Net OAuth Code Exchange**        | Automatic listener for GIS `authorization_response` postMessage + direct exchange with `api.kse.today/auth/google`.                                                                         | `kse_auth.py`                                                   | 🟢 Shipped |
| **Token Rotation & 401 Auto-Retry**       | Handles KSE `refreshToken` rotation, mixed camelCase/snake*case payloads, and automatic 401 session recovery in `fetch_kse_schedule`. *(From TO*FIX #1)*                                    | `kse_auth.py`, `kse_fetcher.py`                                 | 🟢 Shipped |
| **Event Type Safeguard & Reconciliation** | Tag events with `extendedProperties.private.deadliner_type` (`deadline` vs `schedule`) to ensure class schedule sync never prunes deadline events. _(From TO_FIX #2)_                       | `calendar_sync.py`                                              | 🟢 Shipped |
| **Moodle Submission Detection**           | Detects submitted assignments via Moodle API and highlights them in terminal and calendar metadata.                                                                                         | `moodle_fetcher.py`, `formatter.py`                             | 🟢 Shipped |
| **Classroom & Moodle Calendar Coloring**  | End-to-end submitted assignment tracking (Moodle upcoming + strict `mod_assign` API check, Google Classroom `studentSubmissions`) turning events into Basil Green (`[✓ SUBMITTED]`).        | `moodle_fetcher.py`, `classroom_fetcher.py`, `calendar_sync.py` | 🟢 Shipped |
| **Native OS Desktop Notifications**       | Cross-platform desktop alerts (Windows WinRT Toast with app logo, macOS osascript, Linux notify-send) for critical sync errors and authentication warnings.                                 | `notifier.py`, `cli.py`                                         | 🟢 Shipped |
| **Automatic Deadline Rescheduling**       | Detects when professors change due dates in Moodle/Classroom and patches existing calendar events while logging `(old_due ➜ new_due)` in `~/.deadliner/sync.log`.                           | `calendar_sync.py`, `cli.py`                                    | 🟢 Shipped |
| **Windowless Background Auto-Sync**       | Daily 24h background sync using Windows Task Scheduler (`pythonw.exe` windowless execution) and native UNIX `crontab`.                                                                      | `scheduler.py`                                                  | 🟢 Shipped |
| **All-in-One CLI Control Center**         | Guided interactive CLI menu (`deadliner` / `deadliner menu`, options 1-8) with quick access to all sync operations and credential management.                                               | `cli.py`                                                        | 🟢 Shipped |
| **Landing Page Responsive Overhaul**      | Mobile drawer navigation, navbar overflow resolution in Ukrainian, language switcher fix (EN/UA bidirectional toggle), and AI-slop cleanup.                                                 | `docs/index.html`, `style.css`                                  | 🟢 Shipped |
| **185+ Mocked Unit Tests**                | Comprehensive test coverage with 0 network dependencies running in under 6 seconds.                                                                                                         | `tests/`                                                        | 🟢 Shipped |

---

## 🎯 2. Current Sprint (Shipped in v2.0)

- [x] **Rollback Checkpoint:** Tagged `v2.0-checkpoint-pre-webview` and branch `checkpoint-pre-webview` at commit `5b3e248`.
- [x] **Documentation & Guides Synchronization:** Update `README.md`, `docs/index.html`, and `docs/uk/index.html` to reflect native KSE login and 175 unit tests.
- [x] **Google Verification Appeal Package:** Created `docs/legal/google_oauth_verification_appeal.md` for submission to Google Trust & Safety explaining student pet-project context and `github.io` constraints.
- [x] **Technical Specification v2 (`docs/specs/v2_spec.md`):** Consolidated PRD and Design Doc into an authoritative, modern specification reflecting all v2.0 capabilities.
- [x] **Agent & Skills Modular Architecture:** Refactored into specialized modular agent roles and skills in `.agents/skills/` (`deadliner-cli`, `deadliner-web`, `deadliner-legal`, and quality rules).
- [x] **Landing Page Vector Icons & Copy Polish:** Replaced all emojis with sharp inline SVGs, eliminated clinical ADHD terminology from public web pages, and redesigned hero pill.
- [x] **Documentation Hub Restructuring:** Removed deprecated `TO_FIX.md`, indexed all subfolders (`docs/specs/README.md`, `docs/legal/README.md`), and refreshed `docs/README.md`.
- [x] **Interactive Hourglass & Kinetic Sand Engine:** Implemented scroll-linked vector hourglass HUD with dynamic sand physics, 00:00 midnight cutoff countdown, 3D time inversion back-to-top, and ambient kinetic sand particle stream in `docs/assets/sand_timer.js`.
- [x] **Professional UX Copy Polish:** Purged internal engineering jargon ("DevTools hacking", "JSON copying", console scripts) from public landing pages and `README.md`.
- [x] **Submission Tracking & Calendar Green Checkmark:** End-to-end integration of Moodle upcoming events, strict ground-truth submission verification, Google Classroom coursework submission states, and Basil Green calendar updates.

---

## 📋 3. Future Backlog (v2.1+)

### 🔥 P0 — Top Priority: Standalone Binaries (Zero-Python Distribution)

- [ ] **Pre-Compiled Standalone Executables (`Deadliner.exe` / macOS / Linux):**
  - **Why P0:** Eliminates Python installation, `venv`, `PATH`, `tzdata`, and `pywebview` setup friction for non-technical students ("download & double-click").
  - **Scope:** Bundle Deadliner (`cli` + native PyWebView `gui`, `src/deadliner/ui/`, `assets/logo.png`, and `tzdata`) via PyInstaller / Nuitka into standalone executables (`Deadliner.exe` for Windows, `deadliner` for Linux/macOS).
  - **Automation:** Add a GitHub Actions release workflow that builds and attaches OS binaries automatically to every GitHub Release (`v2.1.0+`) and update Quickstart in `README.md` / landing pages to make binary download the #1 recommended path.

### 🧹 P1 — Architecture & Codebase Refactoring (De-Monolith)

- [ ] **Break Down Monolithic Modules (>500–1300 LOC):**
  - `src/deadliner/cli.py` (~1,083 LOC) → split into `cli/parser.py`, `cli/menu.py`, `cli/commands/` (`deadlines.py`, `schedule.py`, `cron.py`, `auth.py`).
  - `src/deadliner/gui_bridge.py` (~965 LOC) → split into domain controllers/handlers (`deadlines`, `schedule`, `auth`, `settings`) instead of one giant API class.
  - `src/deadliner/kse_auth.py` (~804 LOC) & `src/deadliner/auth.py` (~560 LOC) → extract shared WebView/EdgeWebView2 bootstrap into `webview_util.py` and separate token storage, API verification, and interactive UI flows.
  - `src/deadliner/ui/app.js` (~1,372 LOC) & `styles.css` (~1,255 LOC) → modularize into ES modules / component stylesheets.
- [ ] **Lint & Strict Typing Hygiene:** Resolve all remaining `ruff check` warnings (`E402`, `E501`, `F401`, `F541`) and enforce clean `ruff check` + `ruff format --check` in CI.

### 📦 Distribution & Packaging

- [ ] **PyPI Official Release:** Configure `twine` and GitHub Actions workflow to publish official releases to PyPI (`pip install deadliner`).
- [ ] **Automated Version Update Check:** Lightweight version check (`deadliner update` or startup notification if newer GitHub release is available).

### 🔔 Notifications & Alerts

- [ ] **Proactive Deadline Countdown Alerts:** Trigger OS-native notifications 2 hours and 30 minutes before critical pending deadlines (Windows Toast / macOS Notification Center).

### ⚙️ Multi-Profile & Customization

- [ ] **Custom Color Palette Configuration:** Allow students to customize Google Calendar event colors (e.g. Tomato Red, Flamingo, Grape) via config file.

### 🖥️ Native Desktop GUI & Local Persistence

- [x] **Full Native Desktop Interface (GUI):** Develop a lightweight, distraction-free desktop application (`deadliner gui` via PyWebView native window) with bilingual EN/UA academic command workspace, deadlines table, KSE schedule timeline, 1-click calendar sync, and service configuration.
- [ ] **Embedded Local Database:** Implement a lightweight local storage engine (`SQLiteStore` implementing `DataStore` in `storage.py`) for historical velocity metrics, offline event caching, and deadline shift audit logs.

### 🔐 Public Authentication & Zero-Setup OAuth

- [ ] **Centralized 1-Click Google OAuth:** Seamless out-of-the-box browser login for personal Google accounts without requiring students to create a personal Google Cloud Console project (`client_secret.json`).
