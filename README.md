# 📚 Acadence – Coaching Institute Management Platform (MERN Stack)

Acadence is a cloud-based coaching institute management system designed to digitize and simplify daily operations of coaching classes and educational institutes. It replaces traditional paper-based and Excel-based record keeping with a centralized, secure, and scalable web platform.

---

## 🚀 Project Overview

Many coaching institutes in India still manage students, batches, attendance, fees, and communication manually. This leads to inefficiency, data inconsistency, and poor coordination between teachers, students, and parents.

**Acadence** solves this problem by providing a single platform where institute owners can manage their entire institute digitally, assign roles, track attendance, manage fees, and communicate effectively.

---

## 🎯 Key Features

### 👑 Admin (Platform Owner)

- Manage registered institutes
- Create and manage subscription plans
- Monitor platform usage and analytics
- Activate or suspend institutes
- Handle platform-level settings

### 🏫 Institute Owner

- Register and manage institute profile
- Create and manage institute admins, teachers, and parents
- Create batches, schedules, and fee structures
- Monitor attendance, fees, and academic performance
- Send announcements and notifications

### 👨‍🏫 Teacher

- View assigned batches and schedules
- Mark attendance (manual / QR-based)
- Upload study materials and assignments
- Create tests and enter marks
- Communicate with parents and students

### 👨‍👩‍👧 Parent

- View child’s attendance and performance
- Track homework, exams, and announcements
- View and pay fees online
- Receive notifications and alerts

---

## 🛠 Tech Stack (MERN)

**Frontend**

- React.js
- React Router
- Axios
- Tailwind CSS / Material UI

**Backend**

- Node.js
- Express.js
- JWT Authentication

**Database**

- MongoDB
- Mongoose ODM

**Other Tools**

- Razorpay (Payments)
- Cloudinary (File Uploads)

---

## 🧩 System Architecture

- **Client (React.js)** communicates with backend via REST APIs
- **Server (Node.js + Express.js)** handles business logic and authentication
- **MongoDB** stores all institute, user, and academic data
- **JWT** ensures secure role-based access

---

## 🔐 Authentication & Security

- JWT-based authentication
- Role-based access control (Admin, Owner, Teacher, Parent)
- Encrypted passwords using bcrypt
- Secure API endpoints
- Input validation and error handling

---

## 📊 Modules

- User & Role Management
- Institute & Batch Management
- Attendance Management
- Fee & Payment Management
- Academic Performance Tracking
- Notification & Communication System
- Dashboard & Analytics

---

## 📈 Benefits

- Saves time and reduces manual work
- Improves data accuracy and transparency
- Enhances communication between institute and parents
- Scalable for institutes of any size
- Real-world SaaS-based solution

---

## 🏗 Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/acadence.git
cd acadence
```
