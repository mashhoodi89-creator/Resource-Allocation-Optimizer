# P90 Parts Supply Optimizer

A web application that rebuilds the original `P90_VBA_Solver_Enhanced.xlsm` workbook as a multi-user web tool. It optimizes which cars to complete given missing-parts data, in three modes:

| Mode | Source of parts | Use when |
|---|---|---|
| **1 — Cannibalization** | Strip parts from un-completed cars | You can only reshuffle the cars you already have |
| **2 — External supply** | Pull from a fixed external pool | You have new parts coming in, no donors allowed |
| **3 — Hybrid** | Both | You want the maximum possible throughput |

The solver was validated against the original Excel's Solver output: Mode 1 = 55, Mode 2 = 33, Mode 3 = 65 completed cars on the embedded default dataset (119 VINs, 22 parts).

---

## Quick start (local)

```bash
npm install
npm start
```

Then open <http://localhost:3000>. Click **Create account**, choose a username and password (≥ 8 chars), and you're in. The default dataset loads automatically.

> The first user to sign up gets no special privileges. Anyone who can reach the URL can register their own account.

### Requirements

- Node.js ≥ 18
- A C++ toolchain for `better-sqlite3` and `bcrypt` native modules:
  - **macOS:** `xcode-select --install`
  - **Linux:** `sudo apt install build-essential python3`
  - **Windows:** install [windows-build-tools](https://github.com/felixrieseberg/windows-build-tools) or use WSL

---

## Deploying it online

The whole app is a single Node.js process plus one SQLite file. Two easy hosts that work out of the box:

### Option A — Render (recommended for non-technical users)

1. Push this folder to a new GitHub repo.
2. Go to <https://render.com> → New → Web Service → connect your repo.
3. Render auto-detects Node. Use these settings:
   - **Build command:** `npm install`
   - **Start command:** `npm start`
4. Under **Environment**, add two variables:
   - `SESSION_SECRET` — a long random string (run `openssl rand -hex 32` in a terminal to generate one).
   - `NODE_ENV` — set to `production`.
5. Under **Disks**, add a disk mounted at `/var/data` (1 GB is more than enough). Then add one more env var:
   - `DB_PATH` — set to `/var/data/p90.db`. This keeps user accounts across deploys.
6. Click Deploy. After ~2 minutes, you'll get a URL like `https://your-app.onrender.com`.

The free tier sleeps after 15 minutes of inactivity (cold-start takes ~30 seconds). For always-on, upgrade to the $7/month tier.

### Option B — Railway

1. <https://railway.app> → New project → Deploy from GitHub.
2. Add a Volume mounted at `/data`.
3. Add env vars `SESSION_SECRET`, `NODE_ENV=production`, `DB_PATH=/data/p90.db`.
4. Deploy. Done.

### Option C — Your own VPS

Standard Node.js deployment. Set the three env vars, run `npm install && npm start`, put it behind nginx or Caddy with HTTPS.

---

## How users work with it

1. **Sign in** (or create an account).
2. Pick a **mode** (Cannibalization, External, Hybrid).
3. Either keep the default 119-VIN dataset, or upload your own CSV / paste it in.
4. Edit the **external supply** numbers per part if needed.
5. (Optional) Save the current dataset under a name — only you can see it.
6. Click **Run optimization**.
7. Review:
   - Total cars completed (the big number).
   - Which VINs to complete vs. cannibalize (with CSV export).
   - Per-part utilization, supply, slack.
   - Labor hours (computed from per-part removing+installing times).

### CSV format

One header row, then one row per VIN:

```
VIN,Part1,Part2,Part3,...,Part22,DwellTime
NAPP930AAS1000087,0,0,1,1,1,1,1,1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,246
```

- **`1` in a part column** = the car needs that part (it is missing).
- **`0` in a part column** = the car already has that part (could donate it).
- `DwellTime` is optional (in seconds); used to prioritize longer-waiting cars when several allocations are equally optimal.

---

## Project structure

```
.
├── package.json
├── server/
│   ├── index.js           Express server, auth, API endpoints
│   ├── db.js              SQLite schema (users, datasets)
│   ├── solver.js          Optimization logic (closed-form + LP)
│   ├── csv.js             CSV parsing
│   └── default-data.json  Embedded default dataset (119 VINs)
└── public/
    ├── index.html         Login + main app UI
    ├── style.css          Dark industrial styling
    └── app.js             Frontend logic
```

## How the solver works

For each unique missing-parts pattern ("signature"), the model chooses how many cars of that signature to complete (`x_s`) so as to maximize `Σ x_s` subject to per-part supply constraints.

For **modes 1 and 3**, the math collapses (because a signature either has or needs each part — exclusive) to a single bottleneck:
- Mode 1: `total ≤ min_k(# cars that have part k)`
- Mode 3: `total ≤ min_k(ext_k + # cars that have part k)`

For **mode 2** the constraints don't collapse (external supply is not tied to which cars exist), so we solve an integer linear program using `javascript-lp-solver`.

Within each mode, the allocation across signatures prioritizes longest-waiting cars (highest avg dwell time), then easiest cars (fewest parts to install).

---

## Security notes

- Passwords are hashed with **bcrypt** (cost 12).
- Sessions use signed, httpOnly, sameSite=lax cookies; signing key from `SESSION_SECRET`.
- Each user only sees their own saved datasets (enforced by user_id at the DB query level).
- SQLite + WAL is fine for tens of concurrent users. If you need many more, swap `server/db.js` to Postgres — only the connection layer changes.
- The first user to sign up is **not** an admin. There are no admin accounts. If you need an invitation-only setup, edit `app.post('/api/signup', …)` in `server/index.js` to require an invite code.

---

## License & attribution

Internal tool. Use freely. Original Excel model © its author.
