# Ambangile J Mwasalyanda — Personal Portfolio

Cloud Computing Assignment 1: Personal Portfolio Website Deployment.

- **Frontend** (Vercel): `frontend/`
- **Backend API** (Render): `backend/`

## Assignment sections included

1. Personal Profile  
2. About Me  
3. Skills (technical + tools)  
4. Qualifications  
5. Projects (including data science related)  
6. Personal Strengths  
7. Contact Information (+ contact form via API)

---

## Run locally

### Option A — Open directly (easiest)

Double-click `frontend/index.html` in File Explorer.  
All sections, styles, and content appear immediately (no server needed).

### Option B — Dev server (recommended)

From the **Ambangile** folder:

```bash
npm run dev
```

Or from `frontend`:

```bash
cd frontend
npm run dev
```

Open `http://localhost:5173`

### Backend API (optional, for contact form + assignment)

```bash
cd backend
npm install
npm start
```

API runs at `http://localhost:5000`

- `GET /api/health` — health check  
- `GET /api/portfolio` — all portfolio data  
- `POST /api/contact` — contact form (JSON: `name`, `email`, `message`)

---

## Deploy to Vercel (frontend)

1. Push this project to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import your repo.
3. Set **Root Directory** to `frontend`.
4. Build settings:
   - **Framework Preset**: Other
   - **Build Command**: leave empty (or `npm run build`)
   - **Output Directory**: `.` (the frontend folder itself)
5. Deploy. The site is static HTML/CSS — no build step required.
6. After deploying the backend on Render, edit `frontend/js/app.js` and set the API URL at the top if needed.

---

## Deploy to Render (backend)

1. Push this project to GitHub.
2. Go to [render.com](https://render.com) → **New** → **Web Service**.
3. Connect your repo.
4. Settings:
   - **Root Directory**: `backend`
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
5. Add environment variable:
   - `FRONTEND_URL` = your Vercel URL (e.g. `https://your-portfolio.vercel.app`)
6. Deploy and copy the service URL.

7. Update `API_URL` in `frontend/js/app.js` to your Render URL, then redeploy the frontend.

---

## Project structure

```
Ambangile/
├── frontend/          # Portfolio → Vercel
│   ├── index.html     # All content (works when opened directly)
│   ├── css/styles.css
│   ├── js/app.js
│   └── vercel.json
├── backend/           # Express API → Render
│   ├── server.js
│   └── data/portfolio.js
├── package.json       # npm run dev from root
└── README.md
```

---

## Submission checklist

- [ ] Frontend live on Vercel  
- [ ] Backend live on Render  
- [ ] Frontend loads data from `/api/portfolio`  
- [ ] Contact form posts to `/api/contact`  
- [ ] All required sections visible on the site
