# ReLogix — Team Management App

A full-stack React + Express + MongoDB app.

---

## 🖥️ Local Development

### Prerequisites
- Node.js 18+
- MongoDB running locally OR a MongoDB Atlas URI

### 1. Start the Backend (Express API)
```bash
cd server
npm install
# Create server/.env (copy from below)
npm run dev
```

**server/.env** (create this file):
```
MONGODB_URI=mongodb://127.0.0.1:27017/relogix
JWT_SECRET=any_random_secret_string_here
PORT=5000
```

### 2. Start the Frontend (React/Vite)
```bash
# In the root folder (relogix-app)
npm install
npm run dev
```

Open http://localhost:5173 — API calls proxy automatically to port 5000.

---

## 🚂 Deploy to Railway (Free)

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/relogix-app.git
git push -u origin main
```

### Step 2 — Create MongoDB Atlas (Free)
1. Go to https://www.mongodb.com/cloud/atlas/register
2. Create a free cluster (M0)
3. Click **Connect** → **Compass** → copy the connection string
4. Replace `<password>` with your password, add `/relogix` before `?`

### Step 3 — Deploy on Railway
1. Go to https://railway.app → **New Project** → **Deploy from GitHub repo**
2. Select your `relogix-app` repo
3. Railway auto-detects `railway.json` — no config needed
4. Click **Variables** → add these:

| Variable | Value |
|----------|-------|
| `MONGODB_URI` | Your Atlas connection string |
| `JWT_SECRET` | Any random 32+ char string |
| `NODE_ENV` | `production` |

5. Railway builds and deploys automatically (~2 min)
6. Click **Settings** → **Domains** → **Generate Domain** → your app is live! 🎉

---

## 📁 Project Structure

```
relogix-app/
├── src/              ← React frontend
├── server/           ← Express backend
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   └── index.js
├── railway.json      ← Railway deployment config
├── vite.config.js    ← Frontend build config
└── package.json      ← Root scripts
```

## 🔑 How it works in production

Railway runs ONE service:
1. Builds the React app → `dist/` folder
2. Starts Express server
3. Express serves `/api/*` routes AND the React `dist/` static files
4. React Router handles client-side navigation via catch-all `*` route

