The platform allows job seekers to apply for jobs, companies to post jobs, and provides a scalable backend architecture with authentication, file uploads, and email notifications.

🚀 Tech Stack
🖥 Frontend

Next.js 14 (App Router)

React 18

Redux Toolkit

Radix UI

Tailwind CSS

Axios

Lucide React Icons

Next Themes

🛠 Backend

Next.js API Routes

MongoDB + Mongoose

JWT Authentication

Bcrypt (Password Hashing)

Nodemailer (Email Service)

Cloudinary (File Uploads)

Cookies (Auth Session Handling)

📂 Project Structure
HireHeaven/
│
├── middlewares/
│   ├── isAuth.js
│   ├── sendMail.js
│   ├── upload.js
│
├── models/
│   ├── Application.js
│   ├── Company.js
│   ├── Job.js
│   ├── User.js
│
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── about/
│   │   ├── account/
│   │   ├── api/
│   │   ├── company/
│   │   ├── jobs/
│   │   ├── layout.js
│   │   ├── page.js
│   │   ├── provider.js
│   │
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Hero.jsx
│   │   │   ├── JobCard.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── theme-provider.jsx
│   │
│   ├── hooks/
│   │   ├── use-toast.js
│   │
│   ├── redux/
│   │   ├── action/
│   │   ├── reducer/
│   │   ├── store.js
│   │
│   ├── lib/
│   │   ├── utils.js
│
├── connectDb.js
├── .env.local

✨ Features
👤 Job Seeker Features

User Registration & Login (JWT based)

Browse All Jobs

Apply to Jobs

Upload Resume (Cloudinary)

Track Applications

Dark / Light Mode

Toast Notifications

🏢 Company Features

Company Registration

Post New Job

Manage Job Listings

View Applications

Contact Applicants

🔐 Authentication & Security

JWT Token-based Authentication

Password Hashing with Bcrypt

Protected Routes using Middleware

Secure Cookie Storage

🧠 Architecture Overview

App Router (Next.js 14) for scalable routing.

MongoDB with Mongoose Models for structured schema management.

Redux Toolkit for centralized state management.

Middleware Layer for authentication and email handling.

Modular Folder Structure for maintainability.

⚙️ Installation & Setup
1️⃣ Clone Repository
git clone <your-repo-url>
cd HireHeaven

2️⃣ Install Dependencies
npm install

3️⃣ Setup Environment Variables

Create .env.local file:

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
EMAIL_USER=your_email
EMAIL_PASS=your_email_password

4️⃣ Run Development Server
npm run dev


App runs on:

http://localhost:3000

📦 Scripts
"dev": "next dev",
"build": "next build",
"start": "next start",
"lint": "next lint"

📊 Database Models
👤 User Model

Name

Email

Password (Hashed)

Role (User / Company)

🏢 Company Model

Company Name

Description

Jobs Posted

💼 Job Model

Title

Description

Location

Salary

Company Reference

📄 Application Model

User Reference

Job Reference

Resume URL

Status

🔄 Application Flow

User registers/logs in

JWT token generated & stored in cookie

User browses jobs

Applies with resume upload

Resume stored on Cloudinary

Application stored in MongoDB

Email notification sent

🎨 UI Features

Fully Responsive Layout

Accessible Components (Radix UI)

Clean Modern Design

Theme Toggle (Dark / Light Mode)

📈 Future Improvements

Real-time Notifications

Role-based Dashboard

Search & Filter Jobs

Pagination

Admin Panel

Job Bookmarking

Resume Parsing

🧪 Testing Ideas

Auth Middleware Testing

API Route Testing

Redux State Testing

Integration Testing

📌 Deployment

Recommended Platforms:

Vercel (Frontend + API)

MongoDB Atlas

Cloudinary for File Storage
