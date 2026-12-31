# 🎓 Smart Attendance System - Second Year Mini Project 🚀

A Full-Stack Student Attendance Management System built using facial recognition and geolocation verification.

## 🔗 Project Links

- 🌐 **Live Demo:** https://second-year-miniproject.onrender.com
- 💻 **GitHub Repository:** https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT

## 📖 Project Overview

The Smart Attendance System is designed to simplify classroom attendance tracking using facial recognition and geolocation validation. It helps reduce proxy attendance and manual errors by verifying student identity and location.

This project was developed as a Second-Year Computer Science Engineering Mini Project using a modern full-stack architecture.

## ✨ Features

- 🧑‍💻 Facial Recognition Verification using face-api.js.
- 📍 Geofencing and Location Validation.
- 👥 Separate Admin and Student Dashboards.
- 📅 Attendance Period Management.
- ✅ Attendance Approval Workflow.
- 🔔 Email Notifications using Nodemailer.
- ⚡ Real-Time Updates using WebSocket.
- 📱 Responsive User Interface.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| ORM | Drizzle ORM |
| Languages | TypeScript, JavaScript, HTML, CSS |
| Facial Recognition | face-api.js |
| Validation | Zod |
| Authentication | JWT |
| Notifications | Nodemailer |
| Real-Time | WebSocket |
| Deployment | Render |
| Version Control | Git, GitHub |

## 🏗️ System Workflow

1. Students and administrators log in using their registered credentials.
2. The system validates the student's geographical location.
3. The webcam captures the student's face for facial verification.
4. After successful verification, attendance is recorded in PostgreSQL.
5. Administrators monitor attendance and manage student information.
6. Administrators can approve or reject attendance requests.
7. Attendance status updates are communicated in real time.

## 📂 Project Structure

```text
SECOND-YEAR-MINIPROJECT/
│
├── client/                  # React frontend
├── server/                  # Express backend
├── shared/                  # Shared types and schemas
├── migrations/              # Database migrations
├── .gitignore
├── package.json
├── drizzle.config.ts
└── vite.config.ts
```

## 🚀 Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT.git
cd SECOND-YEAR-MINIPROJECT
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory.

```env
DATABASE_URL=your_postgresql_database_url
SESSION_SECRET=your_secure_session_secret
```

Configure any additional environment variables required by the application.

**Note:** Never upload actual credentials or `.env` files to GitHub.

### 4. Database Setup

```bash
npm run db:push
```

Run this command against a development database. Do not run it against production without reviewing schema changes and taking a backup.

### 5. Start Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 💡 Usage

### Admin

- Log in using administrator credentials.
- Manage student information.
- Configure attendance periods and location settings.
- Monitor attendance records.
- Approve or reject attendance requests.

### Student

- Log in using registered credentials.
- Access attendance during an active period.
- Allow camera and location permissions.
- Complete facial and location verification.
- View attendance records and status.

## 🔮 Future Enhancements

- Dedicated mobile application using React Native.
- Campus Wi-Fi verification.
- Advanced attendance analytics.
- PDF and Excel report downloads.
- Improved facial recognition under different lighting conditions.

## 👨‍💻 Developer

**Kalaiyarasan K**

Computer Science and Engineering Student

- GitHub: https://github.com/kalaiyarasan2007

---

<p align="center">
  <b>Built with passion for smarter and more secure attendance management.</b>
</p>
