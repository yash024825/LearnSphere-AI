# 🎓 LearnSphere AI

**A full-stack structured learning platform with sequential courses, gated exams, and verifiable certificates — live and deployed.**

[![Live Demo](frontend/src/assets/homepage.webp)](https://learn-sphere-ai-lilac.vercel.app/)
[![Backend](https://img.shields.io/badge/API-Render-46E3B7?logo=render)](https://learnsphere-ai-zt5x.onrender.com/)
[![License](https://img.shields.io/badge/License-Educational%20Use-blue.svg)](#-license)

🔗 **Live App:** [learn-sphere-ai-lilac.vercel.app](https://learn-sphere-ai-lilac.vercel.app/)
🔗 **Backend API:** [learnsphere-ai-zt5x.onrender.com](https://learnsphere-ai-zt5x.onrender.com/)

> ⚠️ **Note:** The backend is hosted on Render's free tier, so the first request after a period of inactivity may take 30–60 seconds while the server spins up.

---

## 📖 Overview

LearnSphere AI is a full-stack e-learning platform built around a **structured, sequential course model**: courses are broken into ordered modules, each with a lecture (video + notes) and a short mini-exam that gates progress to the next module. After completing every module, a learner unlocks a course-wide final exam, and passing it issues a **downloadable, verifiable PDF certificate** with a unique certificate code.

Completion order, mini-exam passing, final-exam access, and certificate issuance are all **enforced server-side**, not just hidden behind disabled buttons in the UI.

The seeded catalog contains **10 courses, 30 video modules, and 190 exam questions** (90 mini-exam + 100 final-exam).

---

## 📸 Screenshots

### Course Catalog & Dashboard
Browse all courses, track progress, and pick up where you left off.

![Dashboard & Catalog](frontend/src/assets/homepage.webp)

### Course Detail Page
Course overview with modules, learning outcomes, and enrollment.

![Course Detail](frontend/src/assets/coursepage.webp)

### Module Lesson View
Video lessons paired with lecture notes for each module.

![Module Lesson](frontend/src/assets/modulepage.webp)

### Mini-Exam
Quick module-level checks to unlock the next lesson.

![Mini Exam](frontend/src/assets/miniexampage.webp)

### Final Exam
Comprehensive assessment covering all course modules.

![Final Exam](frontend/src/assets/finalexampage.webp)

### Certificates
Verified, downloadable PDF certificates upon course completion.

![Certificates](frontend/src/assets/certificatepage.webp)

---

## ✨ Features

- 🔐 **Authentication** — email/password (bcrypt-hashed) and Google Sign-In, both issuing the same signed JWT session token
- 🛡️ **Role-based access control** — `admin` vs `user` roles enforced via JWT middleware; only admins can create, edit, and publish courses, modules, and exams
- 📚 **Structured course catalog** — courses with title, description, category, thumbnail, and a configurable passing score (default 60%), with search and category filters in the UI
- 🎬 **Sequential modules** — ordered lessons with video (admin upload via Multer with a 500MB cap, or an embedded video URL) and lecture notes, unlocked strictly in order
- 📝 **Mini-exams per module** — 3–4 question MCQ checks; a module can't be marked complete without a passing mini-exam attempt
- 🏁 **Course-wide final exam** — unlocked and submittable only once every module is completed; scored server-side against admin-authored answer keys
- 🎓 **PDF certificate generation** — a custom-designed certificate (PDFKit) streamed on download, with a unique verification code
- 🔎 **Public certificate verification** — a public endpoint looks up any certificate by code, independent of the PDF itself
- 📊 **Progress tracking** — enrollment records track completed modules per user per course, with progress bars in the catalog
- 🧾 **Full attempt history** — every exam and mini-exam attempt is logged (score, pass/fail, timestamp), separate from current progress
- 🚦 **Publish guard** — a course can't be published until it has at least one module and a final exam

---

## 🧠 Core Learning Flow

```
Enroll in course
   → Watch Module 1 (video/notes) → Pass Module 1 mini-exam (≥60%) → Module 1 marked complete
   → Watch Module 2 (video/notes) → Pass Module 2 mini-exam (≥60%) → Module 2 marked complete
   → ... (repeats for every module, strictly in order)
   → All modules complete → Final Exam unlocks
   → Pass Final Exam (≥60%) → Certificate issued automatically
   → Download certificate as PDF / verify it publicly by its unique code
```

A user cannot jump ahead to a later module before finishing and passing the mini-exam for every earlier one in that course.

---

## 🏗️ System Architecture

```
LearnSphere-AI/
├── frontend/                # React frontend (Vite)
│   └── src/
│       ├── pages/            # CourseCatalog, CourseDetail, ModulePlayer,
│       │                     # ModuleExam, Exam, Certificates, Login, Signup
│       ├── components/        # Navbar, ProgressRail, ProtectedRoute, StatusBadge
│       ├── api/               # Axios client (attaches the JWT to every request)
│       ├── context/           # AuthContext (JWT session state, Google Sign-In)
│       ├── hooks/              # useCourseProgress (locked / current / complete state)
│       └── firebase.js         # Firebase client init (Google Sign-In)
├── backend/                  # Node.js / Express backend
│   ├── models/                 # User, Course, Module, Exam, ModuleExam,
│   │                           # Enrollment, ExamAttempt, ModuleExamAttempt, Certificate
│   ├── routes/                  # authRoutes, courseRoutes, moduleRoutes,
│   │                            # examRoutes, moduleExamRoutes, enrollmentRoutes, certificateRoutes
│   ├── middleware/               # auth.js (JWT protect + adminOnly), upload.js (Multer)
│   ├── config/                    # firebaseAdmin.js, db.js
│   ├── utils/                      # certificateGenerator.js (PDFKit)
│   ├── seed.js, seedData.js         # Loads the 10-course catalog
│   └── server.js
├── screenshots/
└── README.md
```

---

## 🌐 Live Deployment

| Service | Platform | URL |
|---------|----------|-----|
| Frontend | Vercel | https://learn-sphere-ai-lilac.vercel.app/ |
| Backend / API | Render | https://learnsphere-ai-zt5x.onrender.com/ |

---

## 🎨 Frontend (React)

### 🔹 Tech Stack
- React 18, Vite
- React Router 6
- Tailwind CSS 3
- Axios (API communication)
- Firebase Authentication (Google Sign-In)
- Deployed on **Vercel**

### 🔹 Key Pages
- `Login` / `Signup` — email/password and Google Sign-In
- `CourseCatalog` — browse published courses with search, category filters, and progress bars
- `CourseDetail` — course overview, outcomes, modules list, enrollment
- `ModulePlayer` — video/notes viewer with a sidebar showing locked/complete/current step status across the whole course
- `ModuleExam` — mini-exam UI with per-question correct/incorrect review after submission, and retry
- `Exam` — final exam UI, same review pattern, triggers certificate issuance on a pass
- `Certificates` — lists earned certificates and downloads them as PDFs

---

## ⚙️ Backend (Node.js + Express)

### 🔹 Tech Stack
- Node.js, Express
- MongoDB + Mongoose
- JWT (`jsonwebtoken`) for session tokens, `bcryptjs` for password hashing
- Firebase Admin SDK — verifies Google Sign-In ID tokens server-side (Firebase is used only for verifying Google identity; the platform's own session token is a self-issued JWT for **all** auth methods)
- Multer — video upload handling
- PDFKit — certificate PDF generation
- dotenv for environment variables
- Deployed on **Render**

### 🔹 Authentication
Three ways to get a session, all resulting in the same JWT:
1. **Email/password** — `POST /api/auth/signup`, `POST /api/auth/login` (bcrypt-hashed passwords)
2. **Google Sign-In** — `POST /api/auth/google`, verifies the Firebase ID token server-side via Firebase Admin before issuing the platform's own JWT
3. Every protected route uses the `protect` middleware (verifies the JWT, attaches `req.user`) and the `adminOnly` middleware where relevant (checks `req.user.role === "admin"`)

### 🔹 API Overview

| Area | Route | Access |
|---|---|---|
| Health | `GET /api/health` | Public |
| Auth | `POST /api/auth/signup`, `/login`, `/google` | Public |
| Auth | `GET /api/auth/me` | Authenticated user |
| Courses | `GET /api/courses`, `GET /api/courses/:id` | Public |
| Courses | `POST /api/courses`, `PUT/DELETE /api/courses/:id`, `PATCH /api/courses/:id/publish` | Admin only |
| Modules | `POST /api/modules`, `PUT/DELETE /api/modules/:id`, `POST /api/modules/:id/video` | Admin only |
| Modules | `PATCH /api/modules/:id/complete` | Enrolled user (earlier modules done, mini-exam passed) |
| Mini-exams | `POST /api/module-exams` | Admin only |
| Mini-exams | `GET /api/module-exams/module/:moduleId`, `POST /api/module-exams/:id/submit` | Enrolled user |
| Final exam | `POST /api/exams` | Admin only |
| Final exam | `GET /api/exams/course/:courseId`, `POST /api/exams/:id/submit` | Enrolled user (all modules complete) |
| Enrollment | `POST /api/enrollments`, `GET /api/enrollments/me`, `GET /api/enrollments/:courseId` | Authenticated user |
| Certificates | `GET /api/certificates/me`, `GET /api/certificates/:id/download` | Certificate owner |
| Certificates | `GET /api/certificates/verify/:code` | Public |

### 🔹 Data Model
Nine Mongoose models: `User`, `Course`, `Module`, `ModuleExam`, `ModuleExamAttempt`, `Exam`, `ExamAttempt`, `Enrollment`, and `Certificate`. Unique compound indexes prevent duplicate enrollments, duplicate certificates (one per user per course), and duplicate module order within a course.

### 🔹 Certificate Generation
On a passing final-exam score, the backend generates a unique certificate code (`CERT-<timestamp>-<random>`), stores a `Certificate` document (one per user per course), and streams a custom-designed landscape PDF via PDFKit — no template image, every element (branding, seal, signature lines, recipient name, course title) is drawn programmatically. Certificates can be verified independently of the PDF via a public lookup on the certificate code.

---

## 🔐 Environment Variables

Secrets live in `.env` files that are gitignored and never committed.

**`backend/.env`**

| Variable | Description |
|---|---|
| `PORT` | API port (default `5000`) |
| `MONGO_URI` | MongoDB connection string (Atlas or local) |
| `JWT_SECRET` | Secret used to sign session tokens |
| `JWT_EXPIRES_IN` | Token lifetime (default `7d`) |
| `FIREBASE_PROJECT_ID` | From the Firebase service account JSON |
| `FIREBASE_CLIENT_EMAIL` | From the Firebase service account JSON |
| `FIREBASE_PRIVATE_KEY` | From the service account JSON; keep the literal `\n` sequences and the surrounding quotes |

**`frontend/.env`**

| Variable | Description |
|---|---|
| `VITE_API_URL` | Backend base URL **including `/api`** (e.g. `http://localhost:5000/api`) |
| `VITE_FIREBASE_API_KEY` | Firebase web app config value |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase web app config value |
| `VITE_FIREBASE_PROJECT_ID` | Firebase web app config value |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase web app config value |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase web app config value |
| `VITE_FIREBASE_APP_ID` | Firebase web app config value |

---

## 📦 Local Installation & Setup

### Prerequisites
- Node.js 18+
- A MongoDB database (local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)
- A [Firebase](https://console.firebase.google.com/) project with the **Google** sign-in provider enabled, plus a service account key for the backend

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yash024825/LearnSphere-AI.git
cd LearnSphere-AI
```

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create `backend/.env` with the variables listed above, then start the server:

```bash
npm start
```

The API runs at `http://localhost:5000`. Check `http://localhost:5000/api/health` — it should return `{"status":"ok"}`.

### 3️⃣ Frontend Setup

```bash
cd ../frontend
npm install
```

Create `frontend/.env` with the variables listed above, then:

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

### 4️⃣ Create an Admin and Seed the Catalog

The seed script needs an admin user, and new sign-ups are regular learners by default.

1. Sign up once through the app (or `POST /api/auth/signup`).
2. In MongoDB (Atlas UI or Compass), open the `users` collection and set that user's `role` to `"admin"`.
3. From `backend/`, run:

```bash
node seed.js
```

This loads the 10 courses, 30 modules, 30 mini-exams, and 10 final exams, and publishes the courses. **It wipes all existing course, exam, enrollment, attempt, and certificate data first**, so only run it on a fresh or disposable database.

---

## 🧪 API Testing

The API was tested manually with Postman, including the gating rules:

- Marking a module complete before passing its mini-exam is rejected (400)
- Completing a later module before earlier ones is rejected (400)
- Fetching or submitting the final exam before all modules are complete is rejected (403)
- Passing the final exam issues a certificate that can be downloaded and publicly verified by its code

The Postman collection is in [`postman/LearnSphere.postman_collection.json`](postman/LearnSphere.postman_collection.json).

---

## 🎯 Use Cases

- Structured e-learning platforms with sequential, gated content
- College & school LMS enhancements
- Corporate training platforms needing verifiable completion certificates
- Hackathons & academic projects

---

## 🌟 Future Enhancements

- Student analytics dashboard
- Teacher/admin content-management panel in the UI (currently API-only)
- Return lesson content (video URL and notes) only to enrolled users; `GET /api/courses/:id` is currently public
- Automated tests (unit and API integration)
- Multi-language support
- Optional AI-assisted quiz generation and free-text answer evaluation as an enhancement to the current static, admin-authored exam bank

---

## 🛡️ Security Practices

- Passwords hashed with bcrypt, never stored in plaintext
- Google Sign-In tokens verified server-side via Firebase Admin SDK — never trusted from the client
- All session auth uses signed JWTs; admin-only routes enforced via middleware, not client-side checks alone
- Exam answer keys (`correctAnswerIndex`) are stripped from every response before a learner submits — only revealed after a submission is scored and saved
- Module completion, final-exam access, and final-exam submission are all checked on the server against the learner's saved progress
- API keys and secrets stored in `.env`, gitignored, never committed

---

## 👨‍💻 Author

**Yashwanth Tatikonda**
B.Tech Student | Full Stack Developer
GitHub: [https://github.com/yash024825](https://github.com/yash024825)

---

## 📄 License

This project is for **educational and academic use**. You are free to modify and extend it for learning purposes.

---

## ⭐ Support

If you found this project helpful:

- ⭐ Star the repository
- 🍴 Fork it
- 🧠 Build something amazing!

**LearnSphere AI – Structured learning, verified progress, real certificates 🎓**