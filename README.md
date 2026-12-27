# NutriTech Dashboard — Plant Intelligence Portal

A lightweight Flask and static-HTML gateway portal for the **NutriTech** precision agriculture platform. Designed for both desktop browsers and 7-inch kiosk touchscreens (`1024×600`), it provides a centralized module launcher, Supabase-authenticated access gates for experiment entry and hardware control, and a built-in on-screen virtual keyboard.

---

## Use Case & How It Works

NutriTech spans multiple surfaces—an open analytics dashboard, a restricted experiment entry app, a hardware control interface, and a physical soil-moisture circuit station. This repository serves as the unified **entry portal and authentication gate**:

1. **Session Reset on Landing (`/`)**: Whenever `landing/index.html` loads, it calls `sbClient.auth.signOut()` via Supabase JS v2 and clears `localStorage.getItem('nt_token')` so kiosk sessions do not persist across users.
2. **Module Selection**: The landing page presents four system modules with collapsible step-by-step instruction drawers (`toggleInfo`):
   - **Data Dashboard** *(Open Access)* — Opens the external analytics dashboard (`https://nutritech-rpi-dashboard-0qd4.onrender.com/`) directly, or via Flask's `/dashboard` redirect.
   - **Experiment Entry** *(Authorized)* — Routes through `/login?redirect=%2Fentry` (where `/entry` redirects to `/login`) to authenticate before continuing.
   - **Control Panel** *(Authorized)* — Routes through `/login-control?redirect=<control-url>` for hardware administration access.
   - **Circuit Panel** *(Circuit Board)* — Guides operators to read live capacitive soil moisture values directly on the physical hardware station (no software action).
3. **Kiosk Authentication & Redirect (`/login`, `/login-control`)**:
   - Both login pages use a split-screen layout (instructions on the left, credential form on the right) and load `landing/assets/virtual-keyboard.js` when any text, email, or password field receives focus.
   - Submitting the form calls `client.auth.signInWithPassword({ email, password })` against Supabase Auth, stores the returned `access_token` in `localStorage` (`nt_token`), and redirects to the `redirect` query parameter (defaulting to `https://experiments-rpi.onrender.com/` on `login.html` and `https://hierocratical-kaylie-semivocal.ngrok-free.dev` on `login-control.html`).
4. **Backend Token Verification (`/api/auth`)**:
   - `main.py` exposes `POST /api/auth`, which validates a Supabase `access_token` against `${SUPABASE_URL}/auth/v1/user` using `requests` and stores the verified user (`email`, `id`) in a permanent Flask `session`.

```mermaid
flowchart LR
    User([Operator / Kiosk]) --> Hub["/ — landing/index.html<br/>(Signs out & clears nt_token)"]
    Hub -->|Open Access| Dash["/dashboard or External URL<br/>Analytics Dashboard"]
    Hub -->|Authorized| Login["/login — landing/login.html<br/>(+ virtual-keyboard.js)"]
    Hub -->|Authorized| LoginCtrl["/login-control — landing/login-control.html<br/>(+ virtual-keyboard.js)"]
    Hub -->|Physical| Circuit["Circuit Panel<br/>(Hardware Station Readout)"]

    Login -->|signInWithPassword| Supa[(Supabase Auth)]
    LoginCtrl -->|signInWithPassword| Supa
    Supa -->|access_token -> nt_token| Redirect["Redirect Target<br/>(Experiment Entry / Control Panel)"]
    User -.->|Optional server session| ApiAuth["POST /api/auth<br/>main.py -> /auth/v1/user"]
```

---

## Screenshots

### Main Platform Hub (`landing/index.html`)
![NutriTech Platform Hub](docs/screenshots/preview.png)

### Authorized Login & Control Panel Login (`landing/login.html` & `landing/login-control.html`)
| Experiment & General Login (`/login`) | Hardware Control Login (`/login-control`) |
| :---: | :---: |
| ![Secure Login Portal](docs/screenshots/login.png) | ![Hardware Control Panel Login](docs/screenshots/login-control.png) |

---

## Tech Stack

Verified from `requirements.txt`, `main.py`, and `landing/`:

- **Backend**: Python, [Flask 3.0.2](https://flask.palletsprojects.com/), [Gunicorn 21.2.0](https://gunicorn.org/), `requests`
- **Frontend**: Vanilla HTML5, CSS3 (responsive grid + `@media (max-height: 650px)` 7-inch display layout), Vanilla JavaScript
- **Authentication**: [Supabase JS v2](https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2) (`signInWithPassword`, `signOut`) + Supabase `/auth/v1/user` REST verification
- **Typography & Icons**: Google Fonts (`Inter`, `Space Grotesk`, `JetBrains Mono`, `Material Symbols Outlined`)

---

## Repository Structure

```text
Nutritech-Dashboard/
├── main.py                         # Flask server, static serving, redirects, /api/health & /api/auth
├── requirements.txt                # Python dependencies (flask==3.0.2, gunicorn==21.2.0, requests)
├── build.sh                        # Deployment build script (upgrades pip & installs requirements)
├── landing/
│   ├── index.html                  # Main NutriTech module hub & session reset
│   ├── login.html                  # Split-screen Supabase login page (Experiment Entry / general)
│   ├── login-control.html          # Split-screen Supabase login page (Hardware Control Panel)
│   └── assets/
│       └── virtual-keyboard.js     # Touch-friendly on-screen virtual keyboard for kiosk input
└── docs/
    └── screenshots/                # UI screenshots embedded in documentation
        ├── preview.png
        ├── login.png
        └── login-control.png
```

---

## Setup & Usage

### Prerequisites

- Python 3
- `pip`

### Local Development

1. **Clone the repository and install dependencies**:
   ```bash
   git clone https://github.com/Royson-salis-18/Nutritech-Dashboard.git
   cd Nutritech-Dashboard
   pip install -r requirements.txt
   ```

   *(Or run `./build.sh` to upgrade `pip` and install `requirements.txt`.)*

2. **Start the Flask server**:
   ```bash
   python3 main.py
   ```
   By default, `main.py` binds to `0.0.0.0` on port `5000` (overridable via the `PORT` environment variable). Open `http://127.0.0.1:5000/` in your browser.

3. **Production / Render Start Command**:
   ```bash
   gunicorn main:app
   ```

### Environment Variables & Configuration

| Variable | Default | Where Used | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `5000` | `main.py` | TCP port passed to `app.run(host="0.0.0.0", port=port)` |

> **Note:** `SUPABASE_URL`, `SUPABASE_KEY` (anon key), `app.secret_key`, and the external module target URLs are currently configured directly in `main.py`, `landing/index.html`, `landing/login.html`, and `landing/login-control.html`.

### Routes & Endpoints (`main.py`)

| Method | Path | Behavior |
| :--- | :--- | :--- |
| `GET` | `/` | Serves `landing/index.html` |
| `GET` | `/dashboard` | Redirects to `https://nutritech-rpi-dashboard-0qd4.onrender.com` |
| `GET` | `/login` | Serves `landing/login.html` |
| `GET` | `/login-control` | Serves `landing/login-control.html` |
| `GET` | `/entry` | Redirects to `/login` |
| `GET` | `/assets/<filename>` | Serves static files from `landing/assets/` |
| `GET` | `/api/health` | Returns `{"status": "ok"}` (`200`) |
| `POST` | `/api/auth` | Validates JSON `{"access_token": "..."}` via Supabase `/auth/v1/user` and sets `session["user"]` |
