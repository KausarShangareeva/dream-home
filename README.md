<div align="center">

<br />

# 🏡 Dream Home

### _A family dashboard for shared dreams and goals_

<br />

![React](https://img.shields.io/badge/React-18-8A5A44?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-8A5A44?style=flat-square&logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-3F4A3C?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-3F4A3C?style=flat-square&logo=mongodb&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-Frontend-8A5A44?style=flat-square&logo=netlify&logoColor=white)
![Render](https://img.shields.io/badge/Render-Backend-3F4A3C?style=flat-square&logo=render&logoColor=white)

<br />

> A dashboard where a family saves for a home together and follows
> personal goals: study, languages, books and travel. The interface is in Russian.

<br />

</div>

---

## ✨ Features

- **🏠 Shared goal** — see how close the family is to the dream home
- **✨ Other dreams** — add a dream and save for it separately
- **✈️ Travel** — plan trips and their budgets
- **💝 Sadaqa** — set aside money for good causes
- **🎯 Personal goals** — study, languages, books, career and Quran for each person
- **🎧 Listening log** — add a YouTube playlist and mark sessions
- **↕️ Drag and drop** — change the order of items

---

## 🧰 Tools & Tech Stack

| Layer        | Tools                                         |
| ------------ | --------------------------------------------- |
| **Frontend** | React 18, Vite 5                              |
| **Backend**  | Node.js, Express 4                            |
| **Database** | MongoDB with Mongoose                         |
| **Uploads**  | Multer                                        |
| **Hosting**  | Netlify for the client, Render for the server |

---

## 📁 Project Structure

```
Dream-home-platform/
├── client/src/
│   ├── components/          # One file for each tab
│   ├── data/                # Languages, countries and texts
│   ├── hooks/
│   └── api.js               # API client
├── server/
│   ├── index.js             # Express app
│   ├── models/              # MongoDB schemas
│   └── routes/              # API routes
├── legacy-single-file/      # The first version, one HTML file
└── docs/SETUP.md            # Hosting guide in Russian
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/Dream-home-platform.git
cd Dream-home-platform
```

**2. Install dependencies**

```bash
# Frontend
cd client && npm install

# Backend, in a second terminal
cd server && npm install
```

**3. Configure environment variables**

`server/.env`

```env
MONGODB_URI=your-mongodb-uri
CLIENT_ORIGIN=http://localhost:5173
PORT=4000

# Optional: fill in a YouTube playlist automatically
YOUTUBE_API_KEY=your-youtube-key
```

`client/.env`

```env
VITE_API_URL=http://localhost:4000/api
```

**4. Run both servers**

```bash
# Terminal 1: backend, http://localhost:4000
cd server && npm run dev

# Terminal 2: frontend, http://localhost:5173
cd client && npm run dev
```

Open **http://localhost:5173**

📖 MongoDB Atlas, Render and Netlify step by step: **[docs/SETUP.md](docs/SETUP.md)**

---

<div align="center">

<br />

Every home starts as a dream 🏡

</div>
