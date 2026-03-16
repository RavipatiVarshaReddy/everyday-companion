<<<<<<< HEAD
# 🌟 Everyday Companion
### A Full-Stack Web Application for Students & Elders

**Tech Stack:** React · Node.js · Express · MongoDB · JWT · Nodemailer · node-cron

---

## 📁 Project Structure

```
everyday-companion/
├── backend/
│   ├── config/
│   │   ├── db.js               # MongoDB connection
│   │   └── mailer.js           # Nodemailer config
│   ├── controllers/
│   │   ├── authController.js       # Register / Login / Me
│   │   ├── deadlineController.js   # Student: Deadlines CRUD
│   │   ├── studyPlanController.js  # Student: Study plans
│   │   ├── medicineController.js   # Elder: Medicine reminders
│   │   ├── foodController.js       # Elder: Food checklist
│   │   └── appointmentController.js # Elder: Appointments
│   ├── jobs/
│   │   └── reminderJobs.js     # Cron jobs (email reminders)
│   ├── middleware/
│   │   └── authMiddleware.js   # JWT protection
│   ├── models/
│   │   ├── User.js             # User (student/elder)
│   │   ├── Deadline.js         # Task deadlines
│   │   ├── StudyPlan.js        # Study timetables
│   │   ├── Medicine.js         # Medicine reminders
│   │   ├── FoodLog.js          # Daily food logs
│   │   └── Appointment.js      # Doctor appointments
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── deadlineRoutes.js
│   │   ├── studyPlanRoutes.js
│   │   ├── medicineRoutes.js
│   │   ├── foodRoutes.js
│   │   └── appointmentRoutes.js
│   ├── server.js               # Main entry point
│   ├── .env.example
│   └── package.json
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── api.js              # Axios instance
    │   ├── App.js              # Router & protected routes
    │   ├── index.js
    │   ├── context/
    │   │   └── AuthContext.js  # Global auth state
    │   ├── components/
    │   │   └── Navbar.js
    │   ├── pages/
    │   │   ├── Login.js
    │   │   ├── Register.js
    │   │   ├── StudentDashboard.js
    │   │   ├── ElderDashboard.js
    │   │   ├── DeadlineTracker.js
    │   │   ├── StudyPlanner.js
    │   │   ├── FocusTimer.js
    │   │   ├── MedicineReminder.js
    │   │   ├── FoodChecklist.js
    │   │   └── AppointmentTracker.js
    │   └── styles/
    │       └── global.css
    └── package.json
```

---

## ⚙️ Prerequisites

Make sure you have installed:
- **Node.js** v16+ → https://nodejs.org
- **MongoDB** (local) → https://www.mongodb.com/try/download/community  
  OR use **MongoDB Atlas** (free cloud) → https://www.mongodb.com/cloud/atlas
- **npm** (comes with Node.js)
- **VS Code** (recommended)

---

## 🚀 Step-by-Step Setup

### Step 1: Clone / Download the Project

```bash
cd Desktop
# If you have the zip, extract it here
```

### Step 2: Setup Backend

```bash
cd everyday-companion/backend

# Install dependencies
npm install

# Create your .env file
cp .env.example .env
```

Now open `.env` and fill in your values:

```env
MONGO_URI=mongodb://localhost:27017/everyday-companion
JWT_SECRET=my_super_secret_key_123456
PORT=5000
EMAIL_USER=youremail@gmail.com
EMAIL_PASS=your_gmail_app_password
CLIENT_URL=http://localhost:3000
```

> **Gmail App Password:** Go to Google Account → Security → 2-Step Verification → App Passwords → Generate one for "Mail"

### Step 3: Setup Frontend

```bash
cd ../frontend

# Install dependencies
npm install
```

### Step 4: Start MongoDB (if using local)

**Windows:**
```bash
# MongoDB is usually running as a service already. If not:
net start MongoDB
```

**Mac:**
```bash
brew services start mongodb-community
```

**Or just use MongoDB Atlas** (paste the connection string in .env MONGO_URI)

### Step 5: Run the Application

**Terminal 1 — Backend:**
```bash
cd everyday-companion/backend
npm start
# You should see: ✅ MongoDB Connected  🚀 Server running on port 5000
```

**Terminal 2 — Frontend:**
```bash
cd everyday-companion/frontend
npm start
# Browser opens at http://localhost:3000
```

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login |
| GET | /api/auth/me | Get current user (auth) |
| GET | /api/deadlines | Get all deadlines |
| POST | /api/deadlines | Create deadline |
| PUT | /api/deadlines/:id | Update deadline |
| DELETE | /api/deadlines/:id | Delete deadline |
| GET | /api/studyplans | Get all study plans |
| GET | /api/studyplans/:date | Get plan for date |
| POST | /api/studyplans | Create/update plan |
| PUT | /api/studyplans/:id/task/:taskId | Toggle task done |
| GET | /api/medicines | Get medicines |
| POST | /api/medicines | Add medicine |
| PUT | /api/medicines/:id | Update medicine |
| DELETE | /api/medicines/:id | Delete medicine |
| GET | /api/food/:date | Get food log |
| PUT | /api/food/:date | Update food log |
| GET | /api/food/history | Get last 7 days |
| GET | /api/appointments | Get appointments |
| POST | /api/appointments | Create appointment |
| PUT | /api/appointments/:id | Update appointment |
| DELETE | /api/appointments/:id | Delete appointment |

---

## ✉️ Email Reminder Schedule

| Reminder | When | Trigger |
|----------|------|---------|
| Deadline | 8:00 AM daily | Sends for deadlines due within 2 days |
| Medicine | Every minute | Sends when current time matches reminder time |
| Appointment | 7:00 AM daily | Sends for appointments within 24 hours |

---

## 🎓 Features Summary

### Student Features
- **Deadline Tracker** — Add tasks with due dates; auto-sorted, color-coded by urgency; email reminder 2 days before
- **Study Planner** — Build daily timetables with breaks; mark tasks complete; store per day in MongoDB
- **Focus Timer** — Visual circular countdown; Web Audio API alert; preset + custom duration; session counter

### Elder Features
- **Medicine Reminder** — Set medicine name, dosage, time; optional email alert; pause/activate
- **Food Checklist** — Track breakfast/lunch/dinner per day; water intake tracker; elder-friendly large UI
- **Appointment Tracker** — Add doctor visits; email reminder day before; mark complete

---

## 🔑 How to Explain in Viva

**Q: What is the tech stack?**  
A: React frontend with Context API for auth state, React Router for navigation. Node.js + Express backend with MVC structure. MongoDB with Mongoose for data storage. JWT for stateless authentication. Nodemailer for emails. node-cron for scheduled background jobs.

**Q: How does authentication work?**  
A: User registers with name, email, password, and role (student/elder). Password is hashed using bcryptjs. On login, server generates a JWT token containing user ID, email, and role. Token is stored in localStorage and attached to every API request via Axios interceptor. Server middleware verifies token on protected routes.

**Q: How do email reminders work?**  
A: On server startup, node-cron registers three background jobs. The deadline job runs daily at 8 AM, queries MongoDB for deadlines due within 2 days (where reminderSent=false), sends an HTML email via Nodemailer/Gmail SMTP, then marks the record as sent. The medicine job runs every minute, checks if any medicine's reminderTime matches the current HH:MM, and sends emails for those with sendEmail=true. The appointment job runs at 7 AM daily and sends reminders for appointments within 24 hours.

**Q: How is role-based access implemented?**  
A: The role is stored in MongoDB and embedded in the JWT payload. On the frontend, React Router's ProtectedRoute component checks both authentication and role. If a student tries to access /elder/*, they're redirected to their own dashboard.

---

## 🛠️ Troubleshooting

**MongoDB not connecting:**  
- Make sure MongoDB service is running locally, or use Atlas connection string

**Email not sending:**  
- Use a Gmail App Password (not your real password)
- Enable 2-Factor Authentication on your Google account first
- Check `EMAIL_USER` and `EMAIL_PASS` in .env

**Port conflict:**  
- Change `PORT=5001` in backend .env
- Change `"proxy": "http://localhost:5001"` in frontend package.json

**CORS error:**  
- Make sure `CLIENT_URL=http://localhost:3000` matches your frontend URL

---

Made with ❤️ as an academic full-stack project.
=======
# everyday-companion
A web platform connecting students and elders to share notes, support, and resources.
>>>>>>> e11338fe8e1a6bfd9f8253011e8fcca45b3ac530
