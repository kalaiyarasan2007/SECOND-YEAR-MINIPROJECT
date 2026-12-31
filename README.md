# 🎓 Smart Attendance System - Second Year Mini Project 🚀

A Full-Stack Student Attendance Management System built using facial recognition and geolocation verification to provide secure, accurate, and efficient classroom attendance tracking.

\<p align="center">   \<a href="[https://second-year-miniproject.onrender.com](https://second-year-miniproject.onrender.com)">     \<img src="[https://img.shields.io/badge/LIVE%20DEMO-Visit%20Project-success?style=for-the-badge](https://img.shields.io/badge/LIVE%20DEMO-Visit%20Project-success?style=for-the-badge)" alt="Live Demo">   \</a>   \<a href="[https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT](https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT)">     \<img src="[https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge\&logo=github)" alt="GitHub Repository">   \</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)" alt="React">   \<img src="[https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" alt="Node.js">   \<img src="[https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/Database-PostgreSQL-336791?style=for-the-badge\&logo=postgresql\&logoColor=white)" alt="PostgreSQL">   \<img src="[https://img.shields.io/badge/Deployment-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black](https://img.shields.io/badge/Deployment-Render-46E3B7?style=for-the-badge\&logo=render\&logoColor=black)" alt="Render"> \</p>

## 🌐 Live Demo

**Live Application:** [Smart Attendance System](https://second-year-miniproject.onrender.com)

**GitHub Repository:** [SECOND-YEAR-MINIPROJECT](https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT)

## 📖 Project Overview

The **Smart Attendance System** is a modernized approach to classroom attendance tracking. This project utilizes facial recognition technology and geolocation validation to securely and accurately record student attendance.

It aims to reduce proxy attendance and manual errors by verifying the student's identity and checking their physical location within the designated institution area.

This repository contains the source code for my **Second-Year Computer Science Engineering (CSE) Mini Project**. It is built with a modern full-stack architecture using React, Node.js, Express.js, and PostgreSQL.

## ✨ Features

- **🧑‍💻 Facial Recognition Verification:** Uses real-time face detection and matching with `face-api.js` during attendance verification.
- **📍 Geofencing & Location Validation:** Validates student location against the configured institution location and allowed radius.
- **👥 Role-Based Access Control:** Separate dashboards and functionalities for administrators and students.
- **📅 Attendance Period Management:** Supports configurable attendance periods with defined start and end times.
- **✅ Attendance Status Tracking:** Supports Pending, Approved, and Rejected attendance statuses.
- **🔔 Email Notifications:** Uses Nodemailer for attendance-related email notifications.
- **⚡ Real-Time Updates:** WebSocket integration for real-time application updates.
- **📱 Responsive UI:** Built with React, Radix UI, Framer Motion, and Tailwind CSS for a responsive user experience.

## 🛠️ Technology Stack

| Category                    | Technologies                                          |
| :-------------------------- | :---------------------------------------------------- |
| **Frontend**                | React 18, Vite, Tailwind CSS, Radix UI, Framer Motion |
| **Backend**                 | Node.js, Express.js                                   |
| **Database**                | PostgreSQL                                            |
| **ORM**                     | Drizzle ORM                                           |
| **Languages**               | TypeScript, JavaScript, HTML, CSS                     |
| **Facial Recognition**      | face-api.js                                           |
| **Validation**              | Zod                                                   |
| **Authentication**          | JWT-based Authentication                              |
| **Notifications**           | Nodemailer                                            |
| **Real-Time Communication** | WebSocket                                             |
| **Deployment**              | Render                                                |
| **Version Control**         | Git, GitHub                                           |

## 🏗️ System Architecture

1. **User Authentication:** Students and administrators log in using their registered credentials.
2. **Geolocation Verification:** The system validates student GPS coordinates against the predefined geofenced area.
3. **Facial Verification:** The webcam captures the student's face and compares it with the stored facial encoding.
4. **Attendance Recording:** After successful verification, attendance information is recorded in the PostgreSQL database for the respective attendance period.
5. **Admin Dashboard:** Administrators can manage student information and monitor attendance records.
6. **Attendance Approval:** Administrators can review attendance requests and approve or reject them.
7. **Real-Time Updates:** Attendance status changes are communicated through the application's real-time update mechanism.

## 📂 Project Structure

```text
SECOND-YEAR-MINIPROJECT/
│
├── client/                  # React frontend application
│   └── src/
│       ├── components/
│       ├── hooks/
│       └── pages/
│
├── server/                  # Express backend and API routes
│
├── shared/                  # Shared types and schemas
│
├── migrations/              # Database migration files
│
├── .gitignore               # Git ignored files
├── package.json             # Project dependencies and scripts
├── drizzle.config.ts        # Drizzle ORM configuration
└── vite.config.ts           # Vite configuration
```

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/kalaiyarasan2007/SECOND-YEAR-MINIPROJECT.git

cd SECOND-YEAR-MINIPROJECT
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and configure the required environment variables.

```env
DATABASE_URL=your_postgresql_database_url
SESSION_SECRET=your_secure_session_secret
```

Configure any additional environment variables required by the application, such as email service credentials.

**Note:** Never upload your `.env` file or actual credentials to GitHub.

### 4. Set Up the Database

Configure your PostgreSQL database and initialize the database schema.

```bash
npm run db:push
```

**Important:** Run this command only against a development database or after reviewing the schema changes and taking an appropriate backup. Do not run it against the production database without verification.

### 5. Run the Application

```bash
npm run dev
```

The development server URL will be displayed in your terminal.

## 💡 Usage

### 👨‍💼 For Administrators

- Log in using administrator credentials.
- Manage student information.
- Configure attendance periods and location settings.
- Monitor student attendance records.
- Approve or reject attendance requests.

### 🎓 For Students

- Log in using registered student credentials.
- Access the attendance section during an active attendance period.
- Allow camera and location permissions.
- Complete facial and location verification.
- View attendance status and records.

## 🔮 Future Enhancements

- Develop a dedicated mobile application using React Native.
- Integrate campus Wi-Fi verification for additional location validation.
- Add advanced attendance analytics and reporting.
- Support downloadable PDF and Excel attendance reports.
- Improve facial recognition performance under different lighting conditions.

## 👨‍💻 Developer

**Kalaiyarasan K**

Computer Science and Engineering Student

- **GitHub:** [@kalaiyarasan2007](https://github.com/kalaiyarasan2007)

---

\<p align="center">
&#x20; \<b>Built with passion for smarter and more secure attendance management.\</b>
\</p>
