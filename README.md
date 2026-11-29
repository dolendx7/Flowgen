# FlowGen

FlowGen is a multi-tenant workforce platform with separate portals for organization administrators, HR managers, employees, and interns. It combines project and task management, attendance, meetings, messaging, notifications, and an AI assistant in a React frontend with Node.js and Django services.

## Overview

Organizations use FlowGen to manage members and teams, track projects and tasks, schedule meetings, record attendance, exchange messages, and provide role-based access to operational features.

The repository contains three applications:

- A React and Vite frontend
- A Node.js and Express REST API with Socket.io
- A Python and Django AI service

## Key Features

- Role-specific organization administrator, HR, employee, and intern portals
- Organization and member management
- Project, team, sprint, task, and milestone tracking
- Real-time notifications and Socket.io communication
- Attendance check-in and check-out
- Meeting scheduling and organization alerts
- Direct messaging and team chat
- JWT access and refresh-token authentication
- FlowBot chat backed by the Django service
- MongoDB-backed multi-organization data isolation

## Technologies Used

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, Zustand, TanStack Query, Socket.io Client, Recharts |
| Backend | Node.js, Express, Mongoose, Socket.io, JWT, Zod, Nodemailer |
| AI service | Python, Django, Django REST Framework, Gunicorn |
| Database | MongoDB Atlas, SQLite for Django chat data |
| Deployment | Vercel for the frontend and Render for backend services |

## Architecture

```mermaid
flowchart LR
    Client[React Frontend] --> API[Node.js / Express API]
    Client <-->|WebSocket| API
    API --> MongoDB[(MongoDB Atlas)]
    API <-->|REST| AI[Django AI Service]
    AI --> SQLite[(SQLite)]
    API --> Mail[Nodemailer SMTP]
```

The React application sends REST requests to the Express API and maintains real-time connections through Socket.io. The API applies organization context and role authorization to its Mongoose models and routes. The Django service exposes chat and analytics endpoints and can call the Node.js API for workspace data.

## Repository Structure

```text
Flowgen/
├── client/          React and Vite frontend
├── server/          Node.js and Express API
├── ai-service/      Django AI and chat service
├── render.yaml      Render service blueprint
├── start-dev.bat    Windows development launcher
└── .gitignore
```

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB 6 or MongoDB Atlas
- Python 3.10 or later
- Git

## Installation

Clone the repository and install dependencies for each application:

```bash
git clone https://github.com/dolendx7/Flowgen.git
cd Flowgen

cd server
npm install
cp .env.example .env

cd ../client
npm install
cp .env.example .env

cd ../ai-service
python -m venv venv
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
```

On Windows, activate the virtual environment with:

```bat
venv\Scripts\activate
```

On macOS or Linux, activate it with:

```bash
source venv/bin/activate
```

## Environment Configuration

### Frontend

Create `client/.env` from `client/.env.example`:

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
VITE_SOCKET_URL=http://localhost:5000
```

### Backend

Create `server/.env` from `server/.env.example` and configure at least:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/flowgen
JWT_ACCESS_SECRET=replace-with-a-random-secret
JWT_REFRESH_SECRET=replace-with-a-random-secret
CLIENT_URL=http://localhost:5173
AI_SERVICE_URL=http://localhost:8000
NODE_BACKEND_API_KEY=replace-with-a-shared-secret
```

SMTP settings are required for email-dependent features. Razorpay and billing settings are optional when simulated billing is enabled.

### AI Service

Create `ai-service/.env` from `ai-service/.env.example` and configure:

```env
SECRET_KEY=replace-with-a-django-secret
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
NODE_BACKEND_URL=http://localhost:5000/api/v1
NODE_BACKEND_API_KEY=the-same-secret-used-by-the-backend
CORS_ALLOWED_ORIGINS=http://localhost:5173
GEMINI_API_KEY=optional-google-ai-api-key
```

Never commit real secrets or `.env` files.

## Running Locally

### Windows

From the repository root:

```bat
start-dev.bat
```

The script starts the Django AI service, Express API, and Vite frontend in separate terminal windows.

### Manual startup

Start each service in a separate terminal:

```bash
cd server
npm run dev
```

```bash
cd client
npm run dev
```

```bash
cd ai-service
python manage.py runserver 8000
```

Local addresses:

| Service | URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |
| API health check | http://localhost:5000/health |
| AI service | http://localhost:8000 |

## Optional Seed Data

The server seed script is available for local demonstration data:

```bash
cd server
npm run seed
```

Seed data may replace existing local database contents. Review `server/seed/seed.js` before running it.

## Screenshots

The repository includes role-specific image assets in `client/public/images/`; dedicated screenshots of the running application are not included yet.

## Deployment

The repository includes:

- `client/vercel.json` for frontend routing
- `render.yaml` for the Node.js and Django services
- `ai-service/Procfile` for Gunicorn startup

Configure the environment variables documented in the `.env.example` files in the Vercel and Render dashboards. Set the frontend API and Socket.io URLs to the deployed backend URL.

## Future Improvements

- Expand automated test coverage across frontend, API, and AI services
- Add CI workflows for linting and builds
- Add documented database migration and backup procedures
- Add authenticated API integration tests
- Replace demo-only billing behavior with a full payment integration
- Add application screenshots and a small architecture guide
- Document production security and secret-management procedures

## Author

**Dolen Doshi**  
GitHub: [dolendx7](https://github.com/dolendx7)
