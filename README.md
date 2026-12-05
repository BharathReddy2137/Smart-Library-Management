# 📚 Smart Library Management System

## 1. Project Title

**Smart Library Management System**

A web-based library management application designed to simplify library operations through digital book management, student management, and book issue and return tracking.

## 2. Project Description

The Smart Library Management System is a full-stack web application developed to digitize and manage library activities efficiently.

The application provides separate interfaces for administrators and students. Administrators can manage books, monitor student accounts, issue and return books, and track borrowing records. Students can access the library system through their accounts and explore available books.

The application uses React for the frontend, Node.js and Express.js for the backend, and Supabase for authentication and PostgreSQL database management.

## 3. Problem Statement

Traditional library management processes often involve manual record maintenance, paper-based book tracking, and time-consuming administrative activities.

These methods can lead to:
- Difficulty maintaining book records.
- Errors in issue and return tracking.
- Time-consuming student record management.
- Difficulty identifying available and borrowed books.
- Limited access to organized borrowing history.

The proposed system provides a centralized digital platform to make library operations more organized, accessible, and efficient.

## 4. Objectives

- Develop a digital library management platform.
- Provide secure administrator and student authentication.
- Maintain book and student records.
- Simplify book issuing and returning.
- Track borrowing history.
- Display library information through an organized dashboard.
- Integrate a cloud-based database.
- Deploy the application for online access.

## 5. Project Features

### Admin Features
- Secure admin login.
- Admin dashboard.
- Add, edit, delete, and manage books.
- View and manage student records.
- Issue books to students.
- Record book returns.
- Monitor issued and returned books.
- View borrowing history.
- Search and filter library records.

### Student Features
- Student registration and login.
- Student dashboard.
- Browse available books.
- Search for books.
- View book availability.
- Access personal borrowing information.

### General Features
- Responsive user interface.
- Role-based access control.
- Supabase authentication.
- Cloud database integration.
- Organized book management.
- Real-time data retrieval through Supabase.

## 6. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Programming Language | JavaScript |
| Styling | CSS |
| Icons | Lucide React |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Database Client | Supabase JavaScript Client |
| API Communication | REST API |
| Frontend Hosting | Netlify |
| Backend Hosting | Render |
| Version Control | Git |
| Repository Hosting | GitHub |

## 7. Frontend Architecture and Technologies

The frontend is developed using React.js and Vite.

React components are used to create reusable interface elements and manage application state.

**Frontend responsibilities:**
- Display the user interface.
- Handle login and registration forms.
- Display admin and student dashboards.
- Manage book-related operations.
- Display student and borrowing records.
- Communicate with backend APIs.
- Connect to Supabase authentication.

**Main frontend technologies:**
- React.js
- JavaScript
- HTML
- CSS
- Vite
- Lucide React

## 8. Backend Architecture and Technologies

The backend is developed using Node.js and Express.js.

It provides REST API endpoints to handle application requests and communicate with Supabase.

**Backend responsibilities:**
- Handle API requests.
- Validate incoming data.
- Manage authentication-related requests.
- Process book management operations.
- Handle issue and return operations.
- Communicate securely with Supabase.
- Return responses to the frontend.

The backend uses environment variables to protect sensitive configuration values.

## 9. Supabase Database Integration

Supabase is used as the cloud database and authentication platform.

The application integrates Supabase for:
- PostgreSQL database management.
- User authentication.
- Student account management.
- Book record storage.
- Borrowing and return records.
- Secure database operations.

The backend uses the Supabase service-role credential for privileged server-side database operations. This credential must never be exposed in frontend code or committed to GitHub.

## 10. Database Schema / Tables

The database is organized using PostgreSQL tables.

| Table | Purpose |
|---|---|
| `profiles` | Stores user profile information and account roles |
| `books` | Stores library book information |
| `borrow_records` / borrowing table | Stores book issue and return information |

**Note:** Update the borrowing table name above to match the exact name used in your Supabase SQL schema.

### Profiles
Stores:
- User ID
- Full name
- Email
- Role (admin/student)
- Account information

### Books
Stores:
- Book ID
- Title
- Author
- Category
- ISBN
- Availability information

### Borrowing Records
Stores:
- Borrow record ID
- Student ID
- Book ID
- Issue date
- Due date
- Return date
- Borrowing status

## 11. Authentication and Authorization

The application uses Supabase Authentication to manage user accounts.

Two user roles are supported:

**Administrator**
- Has access to administrative features.
- Can manage books and student records.
- Can manage book issuing and returns.

**Student**
- Can register and log in.
- Can browse available books.
- Can view personal borrowing information.

New student registrations should automatically receive the `student` role.

The administrator role is assigned securely and must not be selectable during student registration.

Backend authorization checks and appropriate database security policies help prevent unauthorized access.

## 12. API Endpoints and Documentation

The Express backend provides REST API endpoints for frontend communication.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check backend and Supabase connectivity |
| GET | `/api/me` | Retrieve current user information |

Additional endpoints handle book management, student management, and borrowing operations.

**Important:** Add the exact paths and HTTP methods from your backend implementation before submitting the final README. Do not document endpoints that are not implemented.

### Health Check Example

`GET /api/health`

Example response:

```json
{
  "status": "ok",
  "message": "Library API and Supabase are connected"
}
```

## 13. AI Integration Details

**Not applicable.**

This project is a library management web application and does not currently use AI or machine learning integrations.

## 14. Project Folder Structure

```text
Library-Management-Project/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── lib/
│   │   │   └── supabase.js
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   ├── .env
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── server.js
│   ├── .env
│   ├── package.json
│   └── package-lock.json
│
├── supabase/
│   └── schema.sql
│
├── .gitignore
└── README.md
```

## 15. Installation and Setup Instructions

### Prerequisites

Install the following:
- Node.js and npm
- Git
- Visual Studio Code
- A Supabase account

### Step 1: Clone the Repository

```bash
git clone https://github.com/BharathReddy2137/Smart-Library-Management.git
```

```bash
cd Smart-Library-Management
```

### Step 2: Configure the Supabase Database

1. Create a Supabase project.
2. Open the SQL Editor.
3. Execute the SQL commands from `supabase/schema.sql`.
4. Verify that the required tables are created.
5. Configure authentication and database security policies.

### Step 3: Configure the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder.

Configure:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
FRONTEND_ORIGIN=http://localhost:5173
```

Use your actual Supabase project credentials. Never upload this file to GitHub.

Start the backend:

```bash
node server.js
```

### Step 4: Configure the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder.

Configure the variable names expected by your frontend source code. For example:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key
VITE_API_URL=http://localhost:5000
```

Use the publishable/anon key, never the service-role key, in frontend configuration.

Start the frontend:

```bash
npm run dev
```

### Step 5: Open the Application

Visit:

`http://localhost:5173`

The frontend communicates with the Express backend, which connects to Supabase.

## 16. Environment Variables Configuration

### Backend Environment Variables

| Variable | Description |
|---|---|
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Private backend database credential |
| `FRONTEND_ORIGIN` | Allowed frontend origin for CORS |

### Frontend Environment Variables

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Public Supabase client key |
| `VITE_API_URL` | Backend API URL |

The exact frontend variable names must match the names used in the source code.

Environment files must be excluded from Git using `.gitignore`.

## 17. Application Screenshots

Add screenshots of the actual running application in this section.

Suggested screenshots:

1. Login Page
2. Student Registration Page
3. Admin Dashboard
4. Student Dashboard
5. Book Management Page
6. Student Management Page
7. Issue and Return Book Interface
8. Borrowing History Page

Suggested folder structure:

```text
screenshots/
├── login.png
├── admin-dashboard.png
├── student-dashboard.png
├── books-management.png
├── student-management.png
└── borrowing-history.png
```

Replace these placeholders with actual screenshots before submission.

## 18. Deployment Details

The application is deployed using separate hosting platforms.

### Frontend Deployment

**Platform:** Netlify

**Live URL:** https://smartlibrary-management.netlify.app

**Repository:** GitHub

### Backend Deployment

**Platform:** Render

**Live URL:** https://smart-library-management-sg5v.onrender.com

**Health Check:**

https://smart-library-management-sg5v.onrender.com/api/health

### Database Hosting

**Platform:** Supabase

Supabase provides cloud PostgreSQL database services and authentication.

### Deployment Architecture

```text
          USER
           |
           v
    NETLIFY FRONTEND
       (React + Vite)
           |
           v
     RENDER BACKEND
     (Node + Express)
           |
           v
     SUPABASE PLATFORM
       /           \
      v             v
  PostgreSQL    Authentication
```

## 19. Future Enhancements

- Book reservation functionality.
- Email notifications for due dates.
- Fine calculation for overdue books.
- Book recommendation system.
- Barcode or QR code integration.
- Advanced analytics and reports.
- Export borrowing history to PDF or Excel.
- Improved mobile application support.

## 20. References and Documentation

- React: https://react.dev/
- Vite: https://vite.dev/
- Node.js: https://nodejs.org/
- Express.js: https://expressjs.com/
- Supabase: https://supabase.com/docs
- PostgreSQL: https://www.postgresql.org/docs/
- Netlify: https://docs.netlify.com/
- Render: https://render.com/docs
- Git: https://git-scm.com/doc
- GitHub: https://docs.github.com/

---

**Project:** Smart Library Management System

**Project Type:** Full-Stack Web Application

**Frontend:** React.js

**Backend:** Node.js and Express.js

**Database:** Supabase PostgreSQL

**Deployment:** Netlify, Render and Supabase
