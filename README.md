<div align="center">

# 🚀 FlowForge
### Real-Time Collaborative Kanban Workspace

<p align="center">

<img src="./frontend/public/favicon.svg" width="120"/>

</p>

Plan work on a shared board, assign tasks, and see updates as teammates move cards between columns.

[Open FlowForge](https://flow-forge-chi.vercel.app/)

---

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite)
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js)
![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socketdotio)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma)
![Neon](https://img.shields.io/badge/NeonDB-00E599?style=for-the-badge)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary)
![Playwright](https://img.shields.io/badge/Playwright-45BA63?style=for-the-badge&logo=playwright)
![Vitest](https://img.shields.io/badge/Vitest-729B1B?style=for-the-badge&logo=vitest)

---

### ⭐ Production Ready
### ⚡ Real-Time Sync
### 📁 Cloud Attachments
### 🔐 Secure Authentication
### 📊 Analytics Dashboard

</div>

---

# 🌍 Overview

Each task keeps its assignee, status, and attachments together. Drag a card to another column as work progresses. Teammates viewing the board see the change in real time.

Use the analytics dashboard to review progress across the board.

---

# ✨ Features


## 📌 Kanban Workspace

- Drag & Drop Tasks
- Multiple Workflow Columns
- Live Status Updates
- Smooth Animations
- Responsive Design


---

## ⚡ Real-Time Collaboration

Powered by Socket.io


Features include:


✅ Instant task creation

✅ Live task movement

✅ Simultaneous updates

✅ Multi-user synchronization

✅ Online connection indicator


---

## 🔐 Authentication System


Secure user authentication with:


- JWT Tokens
- Password Hashing
- Protected APIs
- Session Validation
- User Isolation


---

## ☁️ Media Upload System


Integrated with Cloudinary.


Capabilities:


- Upload Images
- Upload Documents
- Cloud Storage
- Optimized Delivery
- Secure URLs
- Preview Attachments


Supported:


```text
PNG
JPG
JPEG
PDF
```


---

## 🗄 Database Infrastructure


Powered by Neon PostgreSQL.


Features:


- Serverless PostgreSQL
- Automatic Scaling
- Production Grade Reliability
- Prisma ORM Integration
- Type Safe Queries
- Fast Read Operations


---

## 📈 Analytics Dashboard


Interactive visualization built using Recharts.


Metrics include:


- Task Distribution
- Progress Tracking
- Priority Insights
- Completion Rate
- Productivity Overview


---

## 🎨 Modern UI Experience


Features:

Framer Motion Animations

Responsive Layout

Accessibility Friendly

Micro Interactions


---

# 🏗 Architecture



```


                ┌──────────────────┐
                │      Client      │
                │     React 19     │
                └────────┬─────────┘
                         │
                         │
                Socket.io │ HTTP
                         │
         ┌───────────────▼──────────────┐
         │         Express API          │
         │                              │
         │      Authentication          │
         │      Task Services           │
         │      Upload Services         │
         └───────────────┬──────────────┘
                         │
          ┌──────────────┴──────────────┐
          │                             │
          ▼                             ▼

    Neon PostgreSQL              Cloudinary

    Prisma ORM                   File Storage


```

---

# 🛠 Tech Stack


| Layer | Technologies |
|-------|--------------|
| Frontend | React 19 |
| Bundler | Vite |
| Routing | React Router |
| State | Hooks |
| Drag Drop | Hello Pangea DnD |
| Realtime | Socket.io |
| Backend | Node.js |
| Framework | Express.js |
| ORM | Prisma |
| Database | Neon PostgreSQL |
| Media | Cloudinary |
| Authentication | JWT |
| Encryption | Bcrypt |
| Charts | Recharts |
| Animation | Framer Motion |
| Unit Testing | Vitest |
| E2E Testing | Playwright |


---

# 📂 Project Structure



```bash

FlowForge
│
├── frontend
│   │
│   ├── src
│   │   ├── components
│   │   ├── hooks
│   │   ├── services
│   │   ├── utils
│   │   └── tests
│
├── backend
│   │
│   ├── prisma
│   ├── routes
│   ├── socket
│   ├── utils
│   └── server.js
│
└── README.md


```



---

# 🚀 Installation


## Clone Repository


```bash
git clone https://github.com/dhairyadesai26/FlowForge.git

cd FlowForge
```



---

## Backend Setup


```bash

cd backend


npm install


```



Create:


```env
.env
```



```env

DATABASE_URL=

JWT_SECRET=

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_UPLOAD_PRESET_NAME=


```



Generate Prisma


```bash

npx prisma generate


npx prisma db push


```



Run backend


```bash


npm run dev


```


---

## Frontend Setup

Leave the backend running. Open a second terminal in the FlowForge repository root and install the frontend dependencies.

```bash
cd frontend
npm install
```

Create `frontend/.env` and set `VITE_API_URL` and `VITE_SOCKET_URL` for your backend. The local backend listens on port `5000` by default.

Start the frontend from the same terminal and open the local URL that Vite prints.

```bash
npm run dev
```

---

# 🧪 Testing

Run these commands from the `frontend` directory.

| Command | What it runs |
| --- | --- |
| `npm run test` | Unit tests with Vitest |
| `npm run test:e2e` | End-to-end tests with Playwright |
| `npm run lint` | Code checks with ESLint |

---

# 🔥 Performance Goals


| Metric | Target |
|--------|--------|
| First Load | <2s |
| Socket Latency | <100ms |
| API Response | <300ms |
| Upload Speed | Optimized |
| Lighthouse Score | 95+ |


---

# 🔮 Future Roadmap


### AI Features


Task Suggestions


AI Prioritization


Sprint Planning


Smart Labels


AI Assistant



---

### Enterprise


RBAC


Audit Logs


Notifications


Teams


Comments


Activity Timeline


Calendar


Integrations



---

# 🤝 Contributing


Fork repository


Create branch


```bash
git checkout -b feature/amazing-feature
```


Commit


```bash
git commit -m "Added amazing feature"
```



Push


```bash
git push origin feature/amazing-feature
```



Open Pull Request



---

# 📜 License


MIT License


---

<div align="center">


# ⭐ FlowForge

### Turning Ideas Into Organized Execution


*"Build Faster. Collaborate Better. Deliver Smarter."*


Made with ❤️ using React, Socket.io, Prisma, Neon & Cloudinary


</div>
