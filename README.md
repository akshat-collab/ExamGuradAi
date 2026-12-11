# ExamGuard AI

Enterprise-style **AI-powered online exam proctoring**: secure assessments, real-time integrity signals, admin analytics, and optional email alerts.

## Repository

| | |
|---|---|
| **GitHub** | [**akshat-collab / ExamGuradAi**](https://github.com/akshat-collab/ExamGuradAi) |
| **Clone** | `git clone https://github.com/akshat-collab/ExamGuradAi.git` |

After cloning, your project folder is **`ExamGuradAi`**. Use that path in the commands below instead of `project_exhibition` if you are working from GitHub.

---

## Screenshots

| Landing (light theme) — hero | Admin — Overview (dark) |
|:---:|:---:|
| ![Landing hero — light theme](docs/screenshots/landing-hero-light.png) | ![Admin dashboard — overview charts](docs/screenshots/admin-overview-dark.png) |

| Platform — feature cards (light) |
|:---:|
| ![Landing — Student exam, Admin, Detection lab](docs/screenshots/landing-features-light.png) |

*Use the **Light** toggle in the nav (or header on exam/admin) to switch themes. Preference is saved in the browser (`localStorage`).*

---

## Highlights

- **Marketing home** (`/`) — SaaS-style landing: hero, capabilities, dashboard preview, trust strip, footer.
- **Student flow** (`/student` → `/exam`) — registration login, **privacy & proctoring notice** (required checkboxes), **MCQ + short answer + written** items, webcam monitoring, timer, security restrictions (with paste allowed in text answers).
- **Admin** (`/admin`) — Overview **KPIs + Chart.js** (violations & submissions over 14 days, score distribution, top violation types); tabs for **Violations**, **Students**, **Exam results**; per-row **delete**; **clear table** / **purge all** data (with typed confirmation); CSV export; evidence viewer.
- **Detection lab** (`/test`) — isolated vision pipeline demo.
- **API** — `GET /api/health`, `GET /api/dashboard`, `GET /api/admin/analytics`, roster/results JSON, etc.

---

## Quick start

### 1. Dependencies

```bash
cd ExamGuradAi    # or: cd project_exhibition (local copy)
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Heavy ML packages (TensorFlow, Keras, MediaPipe, dlib, face-recognition) in `requirements.txt` are optional for a minimal run: no code in this repository currently imports them. The core app needs at least **Flask**, **flask-cors**, **OpenCV** and **numpy** (see `app.py` and `advanced_detector.py`). **python-dotenv** is optional too: it only loads `.env`, so without it you must set the variables from the next step in your shell instead.

### 2. Environment (optional email)

Copy `.env.example` → **`.env`** (gitignored):

```env
SENDER_EMAIL=your@gmail.com
SENDER_PASSWORD=your-gmail-app-password
RECEIVER_EMAIL=admin@gmail.com
SECRET_KEY=long-random-string-for-sessions
```

Aliases: `EXAMGUARD_EMAIL`, `EXAMGUARD_EMAIL_PASSWORD`, `EXAMGUARD_ALERT_EMAIL`.

Use a [Gmail App Password](https://myaccount.google.com/apppasswords) (2-Step Verification required). Without `.env`, the app runs but **skips SMTP**.

### 3. Run

Use the same interpreter that installed dependencies (activated venv or `.venv/bin/python`) so imports match:

```bash
python app.py
```

> **Note:** `python app.py` starts Flask in **debug mode** and listens on **all network interfaces** (`0.0.0.0:5000`), and `/admin` has no login. Run it only on a trusted network, or edit the last line of `app.py` (for example `app.run(debug=False, host='127.0.0.1', port=5000)`) before letting anyone else reach it.

| URL | Purpose |
|-----|---------|
| http://127.0.0.1:5000/ | Landing & entry points |
| http://127.0.0.1:5000/student | Candidate login |
| http://127.0.0.1:5000/exam | Exam (after login) |
| http://127.0.0.1:5000/admin | Operations dashboard |
| http://127.0.0.1:5000/test | Detection lab |
| http://127.0.0.1:5000/api/health | JSON health check |

---

## Technology stack

| Layer | Stack |
|-------|--------|
| UI | HTML, CSS (`style.css`, `landing.css`, `theme.css`), vanilla JS |
| Backend | Flask, SQLite |
| Vision | OpenCV, custom `advanced_detector` (DNN / cascades when models present) |
| Charts | Chart.js (admin overview) |
| Email | SMTP (Gmail-compatible) |

---

## Security & proctoring (student exam)

- Webcam frames analyzed server-side; **snapshots** may be stored under `violations/` on flags.
- Tab visibility, focus loss, blocked shortcuts, right-click, etc. logged as security events.
- **Privacy gate** before the exam documents camera, AI analysis, logging, and answer storage.
- **Admin has no authentication** in this demo — do **not** expose `/admin` publicly without adding login / network controls.

---

## Admin data management

- Delete individual **violations** (removes DB row + evidence file when applicable), **students**, or **exam results**.
- **Clear all** per table (typed confirmation) or **Purge all platform data** (`PURGE_ALL_EXAMGUARD_DATA`) — irreversible.

---

## AI / integrity signals

Examples of what the pipeline can flag (depends on configuration and models):

- Multiple faces or no face in frame  
- Head pose / lighting heuristics  
- Combined with browser-side **tab switch** and similar events  

---

## Docs in repo

- `EMAIL_SETUP.md` — SMTP / Gmail notes  
- `SECURITY_FEATURES.md`, `AI_MODEL_INFO.md`, `INSTALL_ADVANCED.md` — deeper technical detail  

---

## Contributors

- **Akshat Singh** — project author & maintainer ([ExamGuradAi](https://github.com/akshat-collab/ExamGuradAi))

---

## License / use

Use and harden for your institution’s policies (privacy, retention, access control). Replace placeholder branding and contact emails on the landing page for production.

### Push updates to GitHub (`main`)

From your local clone of [ExamGuradAi](https://github.com/akshat-collab/ExamGuradAi) (after copying in this `README.md`, `docs/screenshots/`, and any code changes):

```bash
git checkout main
git add README.md docs/screenshots/
git status
git commit -m "docs: refresh README with screenshots and ExamGuard AI overview"
git push origin main
```

Add other modified files to `git add` as needed. Ensure **`docs/screenshots/*.png`** is committed so images render on GitHub.

## Documentation Status
Last documentation review: 17 November 2026
Last documentation review: 16 November 2026
Last documentation review: 15 November 2026
Last documentation review: 14 November 2026
Last documentation review: 13 November 2026
Last documentation review: 12 November 2026
Last documentation review: 11 November 2026
Last documentation review: 10 November 2026
Last documentation review: 9 November 2026
Last documentation review: 8 November 2026
Last documentation review: 7 November 2026
Last documentation review: 6 November 2026
Last documentation review: 5 November 2026
Last documentation review: 4 November 2026
Last documentation review: 3 November 2026
Last documentation review: 2 November 2026
Last documentation review: 1 November 2026
Last documentation review: 31 October 2026
Last documentation review: 30 October 2026
Last documentation review: 29 October 2026
Last documentation review: 28 October 2026
Last documentation review: 27 October 2026
Last documentation review: 26 October 2026
Last documentation review: 25 October 2026
Last documentation review: 24 October 2026
Last documentation review: 23 October 2026
Last documentation review: 22 October 2026
Last documentation review: 21 October 2026
Last documentation review: 20 October 2026
Last documentation review: 19 October 2026
Last documentation review: 18 October 2026
Last documentation review: 17 October 2026
Last documentation review: 16 October 2026
Last documentation review: 15 October 2026
Last documentation review: 14 October 2026
Last documentation review: 13 October 2026
Last documentation review: 12 October 2026
Last documentation review: 11 October 2026
Last documentation review: 10 October 2026
Last documentation review: 9 October 2026
Last documentation review: 8 October 2026
Last documentation review: 7 October 2026
Last documentation review: 6 October 2026
Last documentation review: 5 October 2026
Last documentation review: 4 October 2026
Last documentation review: 3 October 2026
Last documentation review: 2 October 2026
Last documentation review: 1 October 2026
Last documentation review: 30 September 2026
Last documentation review: 29 September 2026
Last documentation review: 28 September 2026
Last documentation review: 27 September 2026
Last documentation review: 26 September 2026
Last documentation review: 25 September 2026
Last documentation review: 24 September 2026
Last documentation review: 23 September 2026
Last documentation review: 22 September 2026
Last documentation review: 21 September 2026
Last documentation review: 20 September 2026
Last documentation review: 19 September 2026
Last documentation review: 18 September 2026
Last documentation review: 17 September 2026
