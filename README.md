# Campus Placement Management System

A full-stack web application for managing campus placements with student and admin roles.

![Campus Placement Portal](https://via.placeholder.com/800x400/1e1b4b/6366f1?text=Campus+Placement+Portal)

## 🚀 Features

### Student Module
- ✅ Student registration and authentication
- ✅ Browse job postings with search & filter
- ✅ Apply to jobs (with eligibility validation)
- ✅ View internship opportunities
- ✅ Attend webinars and events
- ✅ Track application status
- ✅ Update profile (CGPA, skills, resume link)

### Admin Module
- ✅ Admin authentication
- ✅ Dashboard with statistics
- ✅ Create/Edit/Delete job postings
- ✅ Set eligibility criteria (CGPA, backlogs, department, year)
- ✅ Manage internships
- ✅ Schedule webinars
- ✅ View applicants per job
- ✅ Approve/Reject applications

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18 + Vite |
| Styling | TailwindCSS |
| Backend | Node.js + Express |
| Database | MongoDB + Mongoose |
| Auth | JWT (Access + Refresh tokens) |

## 📁 Project Structure

```
campus placement/
├── backend/
│   ├── config/           # Database configuration
│   ├── controllers/      # Route handlers
│   ├── middleware/       # Auth & role middleware
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API routes
│   ├── seed/             # Sample data script
│   ├── server.js         # Entry point
│   └── .env              # Environment variables
│
├── frontend/
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── context/      # React context (Auth)
│   │   ├── pages/        # Page components
│   │   ├── services/     # API service
│   │   └── App.jsx       # Main app
│   └── index.html
│
└── README.md
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- npm or yarn

### 1. Clone the repository
```bash
cd "campus placement"
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create `.env` file (or use the existing one):
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/campus_placement
JWT_SECRET=your_jwt_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_EXPIRE=1h
JWT_REFRESH_EXPIRE=7d
```

### 3. Frontend Setup
```bash
cd frontend
npm install
```

### 4. Seed Sample Data
```bash
cd backend
npm run seed
```

This creates:
- 1 Admin account
- 5 Student accounts
- 5 Job postings
- 3 Internships
- 3 Webinars

### 5. Run the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
Backend runs at: `http://localhost:5000`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```
Frontend runs at: `http://localhost:5173`

## 🔐 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@campus.edu | admin123 |
| Student | rahul@student.edu | student123 |
| Student | priya@student.edu | student123 |

## 📡 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/student/register` | Register student |
| POST | `/auth/student/login` | Student login |
| POST | `/auth/admin/login` | Admin login |
| POST | `/auth/refresh` | Refresh token |

### Student APIs (Protected)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/student/profile` | Get profile |
| PUT | `/student/profile` | Update profile |
| GET | `/student/dashboard` | Dashboard data |
| GET | `/student/jobs` | List all jobs |
| GET | `/student/job/:id` | Job details |
| POST | `/student/apply/:jobId` | Apply to job |
| GET | `/student/applications` | My applications |
| GET | `/student/internships` | List internships |
| GET | `/student/webinars` | List webinars |

### Admin APIs (Protected)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/dashboard` | Dashboard stats |
| POST | `/admin/job` | Create job |
| PUT | `/admin/job/:id` | Update job |
| DELETE | `/admin/job/:id` | Delete job |
| GET | `/admin/jobs` | List all jobs |
| GET | `/admin/job/applicants/:jobId` | Get applicants |
| POST | `/admin/application/:id/approve` | Approve |
| POST | `/admin/application/:id/reject` | Reject |
| POST | `/admin/internship` | Create internship |
| PUT | `/admin/internship/:id` | Update internship |
| DELETE | `/admin/internship/:id` | Delete internship |
| POST | `/admin/webinar` | Create webinar |
| PUT | `/admin/webinar/:id` | Update webinar |
| DELETE | `/admin/webinar/:id` | Delete webinar |

## ✅ Validation Rules

1. **Job Application Validation:**
   - CGPA check: Student's CGPA must meet minimum requirement
   - Backlog check: If job doesn't allow backlogs, student must have 0
   - Department check: Student's department must be in eligible list
   - Year check: Student's passout year must be eligible
   - Duplicate prevention: Cannot apply twice to same job

2. **Role-based Access:**
   - Student routes protected for students only
   - Admin routes protected for admins only
   - JWT tokens with automatic refresh

## 🎨 UI Features

- **Glassmorphism Design** with blur effects
- **Dark Theme** with indigo/purple accents
- **Responsive** layout for all devices
- **Smooth Animations** on page transitions
- **Toast Notifications** for user feedback
- **Loading States** with spinners

## 📝 Database Schema

### Student
```javascript
{
  name, email, password, phone,
  dept, year, cgpa, backlogs,
  resumeLink, skills[], refreshToken
}
```

### JobPosting
```javascript
{
  title, company, description, package,
  applicationLink, location, jobType,
  criteria: { minCGPA, allowBacklogs, departmentList[], yearList[] },
  isActive, deadline, postedAt
}
```

### Application
```javascript
{
  studentId, jobId, status, remarks, appliedAt
}
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

---

**Built with ❤️ for Campus Placements**
