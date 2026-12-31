# 🎓 Smart Attendance System

A Full-Stack Student Attendance Management System built using facial recognition and geolocation verification to provide secure, accurate, and efficient classroom attendance tracking.

\<p align="center">   \<a href="[https://second-year-miniproject.onrender.com](https://second-year-miniproject.onrender.com)">     \<img src="[https://img.shields.io/badge/Live%20Demo-Visit%20Project-success?style=for-the-badge](https://img.shields.io/badge/Live%20Demo-Visit%20Project-success?style=for-the-badge)" alt="Live Demo">   \</a>   \<img src="[https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" alt="React">   \<img src="[https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" alt="Node.js">   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge\&logo=postgresql\&logoColor=white)" alt="PostgreSQL"> \</p>

## 🌐 Live Demo

**Live Project:** [Student Attendance Management System](https://second-year-miniproject.onrender.com)

**GitHub Repository:** [SECOND-YEAR-MINIPROJECT](https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT)

## 📖 Project Overview

The **Smart Attendance System** is a modernized approach to classroom attendance management. It uses facial recognition technology and geolocation validation to verify student identity and location while marking attendance.

The system helps reduce proxy attendance and manual errors by combining face verification with location-based validation.

This project was developed as a Second-Year Computer Science Engineering Mini Project, featuring a full-stack architecture with a React frontend, Node.js backend, and PostgreSQL database.

## ✨ Key Features

- **🧑‍💻 Facial Recognition Verification:** Uses face-api.js for facial detection and matching during attendance verification.
- **📍 Geolocation Validation:** Checks the student's geographical location against the configured institution location and allowed radius.
- **👥 Role-Based Access:** Separate dashboards and functionalities for administrators and students.
- **📅 Attendance Period Management:** Configurable attendance periods with defined start and end times.
- **✅ Attendance Approval Workflow:** Supports Pending, Approved, and Rejected attendance statuses.
- **🔔 Email Notifications:** Uses Nodemailer for attendance-related email notifications.
- **⚡ Real-Time Updates:** WebSocket integration for real-time application updates.
- **📱 Responsive Interface:** Responsive UI built with React, Tailwind CSS, Radix UI, and Framer Motion.

## 🛠️ Technology Stack

| Category                | Technologies                                          |
| ----------------------- | ----------------------------------------------------- |
| Frontend                | React 18, Vite, Tailwind CSS, Radix UI, Framer Motion |
| Backend                 | Node.js, Express.js                                   |
| Database                | PostgreSQL                                            |
| ORM                     | Drizzle ORM                                           |
| Languages               | TypeScript, JavaScript, HTML, CSS                     |
| Facial Recognition      | face-api.js                                           |
| Validation              | Zod                                                   |
| Authentication          | JWT-based authentication                              |
| Notifications           | Nodemailer                                            |
| Real-Time Communication | WebSocket                                             |
| Deployment              | Render                                                |
| Version Control         | Git, GitHub                                           |

## 🏗️ System Workflow

1. **User Authentication:** Admins and students log in using their registered credentials.
2. **Location Verification:** The system checks the student's geographical coordinates against the configured geofence.
3. **Facial Verification:** The webcam captures the student's face and verifies it against the stored facial encoding.
4. **Attendance Recording:** After successful verification, attendance information is stored in PostgreSQL for the respective period.
5. **Admin Management:** Administrators can manage student information, monitor attendance, and approve or reject attendance requests.
6. **Status Updates:** Attendance status changes are communicated through the application's real-time update mechanism.

## 📂 Project Structure

```text
SECOND-YEAR-MINIPROJECT/
│
├── client/              # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── pages/
│
├── server/              # Express backend and API routes
│
├── shared/              # Shared schemas and types
│
├── migrations/          # Database migration files
│
├── .gitignore           # Git ignored files
├── package.json         # Dependencies and scripts
├── drizzle.config.ts    # Drizzle ORM configuration
└── vite.config.ts       # Vite configuration
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT.git

cd SECOND-YEAR-MINIPROJECT
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and configure the required environment variables.

```env
DATABASE_URL=your_postgresql_database_url
SESSION_SECRET=your_secure_session_secret
```

Configure any additional environment variables required by the application, such as email service credentials.

**Important:** Never upload `.env` or actual credentials to GitHub.

### 4. Database setup

Configure a PostgreSQL database and ensure the schema is initialized before running the application.

```bash
npm run db:push
```

Only run this against a database intended for development or after reviewing the schema changes. Do not run it against the production database without a backup and verification.

### 5. Start the development server

```bash
npm run dev
```

Open the local development URL displayed in your terminal.

## 💡 Usage

### Admin

- Log in using administrator credentials.
- Manage student information.
- Configure attendance periods and location settings.
- Monitor student attendance records.
- Approve or reject attendance requests.

### Student

- Log in using registered student credentials.
- Access the attendance section during an active attendance period.
- Allow camera and location permissions.
- Complete facial and location verification.
- View attendance status and records.

## 🔮 Future Enhancements

- Develop a dedicated mobile application.
- Integrate campus Wi-Fi verification.
- Add advanced attendance analytics and reporting.
- Support downloadable PDF and Excel attendance reports.
- Improve facial recognition performance in different lighting conditions.

## 👨‍💻 Developer

**Kalaiyarasan K**
Computer Science and Engineering Student

- **GitHub:** [@kalaiyarasan2007](https://github.com/kalaiyarasan2007)
- **Live Project:** [Smart Attendance System](https://second-year-miniproject.onrender.com)

---

\<p align="center">
&#x20; \<b>Built with passion for smarter and more secure attendance management.\</b>
\</p>
