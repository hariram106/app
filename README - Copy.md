# HealthScore Dietician — Full-Stack Web Application

A production-ready health & wellness platform built with React, Node.js/Express, and MongoDB.

---

## 🚀 Quick Start

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier works)
- npm or yarn

---

## 📁 Project Structure

```
healthscore/
├── backend/                  # Node.js + Express API
│   ├── controllers/          # Business logic
│   ├── middleware/           # JWT auth middleware
│   ├── models/               # Mongoose schemas
│   ├── routes/               # API routes
│   ├── server.js             # Entry point
│   ├── .env.example          # Environment template
│   └── package.json
│
└── frontend/                 # React + Vite SPA
    ├── src/
    │   ├── components/       # Layout, shared components
    │   ├── context/          # AuthContext (global state)
    │   ├── pages/            # All application pages
    │   ├── utils/            # API client, meal plan generator
    │   ├── App.jsx           # Routing
    │   └── main.jsx          # Entry point
    ├── index.html
    └── package.json
```

---

## ⚙️ Backend Setup

```bash
cd backend
npm install

# Create .env from template
cp .env.example .env
```

Edit `.env`:
```
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/healthscore
JWT_SECRET=your_very_long_random_secret_key_here
CLIENT_URL=http://localhost:5173
```

```bash
npm run dev   # development (nodemon)
npm start     # production
```

Backend runs on: `http://localhost:5000`

---

## 🎨 Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

> The Vite proxy automatically forwards `/api` requests to the backend.

---

## 🗄️ MongoDB Atlas Setup

1. Go to [mongodb.com/atlas](https://www.mongodb.com/atlas) and create a free account
2. Create a new **Free Cluster** (M0)
3. Create a database user with read/write permissions
4. Whitelist your IP (or `0.0.0.0/0` for development)
5. Click **Connect → Connect your application** and copy the connection string
6. Paste it into your `.env` as `MONGO_URI`

Collections are created automatically on first use:
- `users`
- `assessments`
- `weightlogs`
- `analytics`

---

## 🌐 API Reference

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user (protected) |

### Assessment
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/assessment/save` | Save assessment + calculate metrics |
| GET | `/api/assessment/history` | Get user's assessment history |

### Weight Tracking
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/weight/save` | Save/update weight entry |
| GET | `/api/weight/history` | Get last 90 days |
| DELETE | `/api/weight/:id` | Delete entry |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/analytics/save` | Save/update weekly data |
| GET | `/api/analytics/:weekKey` | Get specific week |
| GET | `/api/analytics` | Get all weeks |

---

## 🏥 Health Calculation Engine

### BMI
```
BMI = weight(kg) / height(m)²
```

### BMR (Mifflin-St Jeor)
```
Male:   BMR = 10×weight + 6.25×height - 5×age + 5
Female: BMR = 10×weight + 6.25×height - 5×age - 161
```

### Daily Calories
```
Calories = BMR × Activity Multiplier ± Goal Adjustment
```
Activity multipliers: Sedentary 1.2 → Very Active 1.9
Goal adjustments: Lose weight -500 kcal, Gain muscle +300 kcal

### Health Score (0–100)
Factors: BMI category, sleep hours, water intake, activity level, age

---

## 🚢 Deployment

### Frontend → Vercel
```bash
cd frontend
npm run build
# Deploy dist/ folder to Vercel
```

Set environment variable in Vercel:
```
VITE_API_URL=https://your-backend.onrender.com
```

### Backend → Render
1. Connect your GitHub repo to Render
2. Set root directory to `backend`
3. Build command: `npm install`
4. Start command: `node server.js`
5. Add environment variables from `.env`

### Database → MongoDB Atlas
Already set up — just ensure your Render server's IP is whitelisted (or use `0.0.0.0/0`).

---

## 🔐 Security Features

- Passwords hashed with **bcrypt** (12 rounds)
- **JWT** authentication with 30-day expiry
- Protected API routes via middleware
- Input validation on all endpoints
- CORS configured for allowed origin only
- Environment variables for all secrets

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, React Router v6 |
| Styling | Custom CSS with design tokens |
| Charts | Recharts |
| HTTP | Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Auth | JWT + bcryptjs |
| Deploy | Vercel (frontend) + Render (backend) + Atlas (DB) |

---

## 📱 Application Pages

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/` | Health overview, score, quick links |
| Assessment | `/assessment` | Health form + calculated results |
| Meal Plan | `/meal-plan` | 7-day personalised meal plan |
| Weight Tracker | `/weight` | Log & chart weight over time |
| Analytics | `/analytics` | Weekly habit tracking + charts |
| Smart Diet | `/smart-diet` | Goal-based diet recommendations |
| History | `/history` | Past assessments + score trend |

---

Built for HealthScore startup · Clean & Professional theme
