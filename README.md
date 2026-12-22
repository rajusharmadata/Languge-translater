# Language Translator

Full-stack language translator web application with a React frontend and an Express/MongoDB backend.

**Live:** https://languge-translater.vercel.app (frontend on Vercel, backend on Render)

## 🛠️ Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express, Mongoose (MongoDB)
- **Auth & Utilities:** JWT, bcrypt, Nodemailer, Razorpay, node-cron
- **Translation:** `translate` package

## 📁 Project Structure

```text
Frontend/   # React + Vite app
Backend/    # Express API
```

## 🚀 Getting Started

```bash
# Backend
cd Backend && npm install && npm start

# Frontend (new terminal)
cd Frontend && npm install && npm run dev
```

> Copy `Backend/.env.example` to `Backend/.env` and fill in your own values — never commit real secrets. Backend env names: `PORT`, `DB_URL`, `JWT_SECRET`, `FRONTEND_URL`, `EMAIL_USER`, `EMAIL_PASS`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, and optional `PING_URL`/`PING_TIMEZONE`. The frontend reads `VITE_API_URL` (see `Frontend/.env.example`) and defaults to the deployed Render backend.

## Deployment

- **Frontend (Vercel):** root directory `Frontend`, framework Vite, build `npm run build`, output `dist` (see `Frontend/vercel.json`). Optional env: `VITE_API_URL`.
- **Backend (Render):** root directory `Backend`, build `npm install`, start `npm start`, health check `GET /ping`. Set the backend env names above in the host dashboard.

## 👤 Author

**Raju Sharma** — B.Tech CSE '27, Delhi, India

- LinkedIn: [linkedin.com/in/rajukumarlinkd](https://www.linkedin.com/in/rajukumarlinkd)
- Portfolio: [devraju.netlify.app](https://devraju.netlify.app)
- GitHub: [@rajusharmadata](https://github.com/rajusharmadata)
