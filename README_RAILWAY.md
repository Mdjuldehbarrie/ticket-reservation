# 🚀 Deploy to Railway.app — Step-by-Step
**Author: AWA NADEGE KONE — Event Ticket Reservation System**

---

## 📁 Files You Upload to Railway

```
railway_deploy/
├── app.py            ← Your Flask API (all routes)
├── requirements.txt  ← Python packages Railway installs
├── Procfile          ← Tells Railway how to start your app
├── railway.toml      ← Railway config file
└── schema.sql        ← Run this ONCE in Railway's MySQL query tab
```

> ⚠️ Do NOT upload .env — Railway uses its own environment variables panel.
> ⚠️ Do NOT upload the Excel file — that is documentation only.

---

## 🪜 STEP-BY-STEP DEPLOYMENT

---

### STEP 1 — Create a Railway Account
1. Go to → **https://railway.app**
2. Click **"Start a New Project"**
3. Sign up with your **GitHub account** (free)

---

### STEP 2 — Create a New Project
1. Once logged in, click **"New Project"**
2. Select **"Deploy from GitHub repo"**
   - OR choose **"Empty project"** if you don't have GitHub

---

### STEP 3 — Upload Your Files to GitHub (if needed)
If you don't have GitHub yet:
1. Go to **https://github.com** → Sign up (free)
2. Click **"New repository"** → name it `ticket-reservation`
3. Upload these 4 files: `app.py`, `requirements.txt`, `Procfile`, `railway.toml`
4. Click **"Commit changes"**

---

### STEP 4 — Add MySQL Database to Railway
1. Inside your Railway project, click **"+ New"**
2. Select **"Database"** → **"Add MySQL"**
3. Railway automatically creates a MySQL database and fills in all the connection variables for you ✅

---

### STEP 5 — Run Your Schema (Create Tables)
1. Click on the **MySQL service** in Railway
2. Go to the **"Query"** tab (or "Data" tab)
3. Paste the **entire contents of schema.sql**
4. Click **Run** — this creates all 6 tables + sample data

---

### STEP 6 — Deploy Your Flask App
**Option A — From GitHub (recommended):**
1. Click **"+ New"** → **"GitHub Repo"**
2. Select your `ticket-reservation` repo
3. Railway auto-detects Python and deploys 🚀

**Option B — Without GitHub:**
1. Install Railway CLI: `npm install -g @railway/cli`
2. Open terminal in your `railway_deploy/` folder
3. Run: `railway login`
4. Run: `railway up`

---

### STEP 7 — Link Environment Variables
Railway auto-injects MySQL variables when both services are in the same project.
Check that these are set under your Flask service → **"Variables"** tab:

```
MYSQLHOST       → (auto-filled by Railway)
MYSQLUSER       → (auto-filled by Railway)
MYSQLPASSWORD   → (auto-filled by Railway)
MYSQLDATABASE   → (auto-filled by Railway)
MYSQLPORT       → (auto-filled by Railway)
```

If not auto-filled, click **"+ New Variable"** and copy from the MySQL service.

---

### STEP 8 — Get Your Live URL
1. Click your Flask service in Railway
2. Go to **"Settings"** → **"Networking"** → **"Generate Domain"**
3. You get a URL like: `https://ticket-reservation-production.up.railway.app`

---

### STEP 9 — Test Your Live API
Open your browser and visit:

```
https://your-url.up.railway.app/               ← Home + endpoint list
https://your-url.up.railway.app/events         ← List upcoming events
https://your-url.up.railway.app/customers      ← List customers
https://your-url.up.railway.app/stats          ← Dashboard stats
```

---

## 🧪 Test a Full Booking (with Postman or curl)

```bash
# 1. Create a booking
curl -X POST https://your-url.up.railway.app/bookings \
  -H "Content-Type: application/json" \
  -d '{"customer_id":1,"event_id":1,"seat_id":3,"payment_method":"card"}'

# 2. Confirm payment (use booking_id from step 1)
curl -X POST https://your-url.up.railway.app/bookings/1/confirm

# 3. Look up your booking
curl https://your-url.up.railway.app/bookings/BK-00001
```

---

## 🆓 Railway Free Plan Limits

| Resource     | Free Tier Limit          |
|--------------|--------------------------|
| CPU          | Shared, limited usage    |
| RAM          | 512 MB                   |
| Storage      | 1 GB                     |
| Bandwidth    | 100 GB/month             |
| Sleep        | Sleeps after inactivity  |
| Credit       | $5 free credit/month     |

> For a student/demo project this is more than enough!

---

## ❗ Troubleshooting

| Problem | Fix |
|---------|-----|
| Build fails | Check requirements.txt has correct package names |
| "Application failed to respond" | Check Procfile — must say `web: gunicorn app:app --bind 0.0.0.0:$PORT` |
| Can't connect to MySQL | Make sure MySQL plugin is in the SAME Railway project |
| Tables don't exist | You haven't run schema.sql yet — go to MySQL → Query tab |
| 500 errors | Check Railway logs under your service → "Logs" tab |

---

## 📌 Summary — What You Upload

| File | Upload to Railway? |
|------|-------------------|
| `app.py` | ✅ YES |
| `requirements.txt` | ✅ YES |
| `Procfile` | ✅ YES |
| `railway.toml` | ✅ YES |
| `schema.sql` | ✅ YES — but RUN it in MySQL tab, don't deploy it |
| `.env` | ❌ NO — use Railway's Variables panel instead |
| `Excel file (.xlsx)` | ❌ NO — documentation only |
| `Word report (.docx)` | ❌ NO — documentation only |

---

*Event Ticket Reservation System — AWA NADEGE KONE*
*Deployed on Railway.app*
