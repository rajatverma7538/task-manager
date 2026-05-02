# Team Task Manager

A full-stack web application for team project and task management with role-based access control.

## Tech Stack

- **Frontend:** React 18 + Vite
- **Backend:** Node.js + Express
- **Database:** MongoDB + Mongoose
- **Auth:** JWT (JSON Web Tokens)

## Features

- User Authentication (Signup/Login with JWT)
- Role-based access (Admin, Member)
- Project Management (Admin creates projects, adds/removes members)
- Task Management (Create, assign, update status, due dates, priorities)
- Dashboard with statistics (Total, Completed, Pending, Overdue tasks)

## API Endpoints

### Auth
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/signup | No | Register user |
| POST | /api/auth/login | No | Login user |
| GET | /api/auth/me | Yes | Get profile |
| GET | /api/auth/users | Yes | List all users |

### Projects
| Method | Endpoint | Auth | Role | Description |
|--------|----------|------|------|-------------|
| POST | /api/projects | Yes | Admin | Create project |
| GET | /api/projects | Yes | Any | List projects |
| GET | /api/projects/:id | Yes | Any | Project detail |
| POST | /api/projects/:id/members | Yes | Admin | Add member |
| DELETE | /api/projects/:id/members/:userId | Yes | Admin | Remove member |

### Tasks
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/tasks | Yes | Create task |
| GET | /api/tasks | Yes | List tasks |
| GET | /api/tasks/:id | Yes | Task detail |
| PUT | /api/tasks/:id | Yes | Update task |
| DELETE | /api/tasks/:id | Yes | Delete task |

### Dashboard
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/dashboard/stats | Yes | Get statistics |

## Setup Instructions

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)

### 1. Clone & Setup Backend
```bash
cd server
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm install
npm run dev
```

### 2. Setup Frontend
```bash
cd client
npm install
npm run dev
```

### 3. Open Browser
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api

## Deployment (Railway)

1. Create a Railway project
2. Add MongoDB plugin or use Atlas URI
3. Deploy server: set root to `/server`, add env vars (MONGO_URI, JWT_SECRET, PORT)
4. Deploy client: set root to `/client`, build command `npm run build`, start `npx serve dist`
5. Set `VITE_API_URL` to your backend Railway URL
