# AutoOps AI – Frontend

An AI-powered application monitoring, intelligent debugging, incident management, and automation platform.

This repository contains the frontend application of **AutoOps AI**, built to help development and DevOps teams monitor applications, investigate errors, analyze logs, and manage incidents through an intelligent interface.

## 🚀 Project Overview

AutoOps AI provides a centralized dashboard for application observability and AI-assisted debugging.

The frontend communicates with the AutoOps AI backend through REST APIs and provides an interface for:

- Application and service monitoring
- Log management and exploration
- AI-powered log analysis
- Intelligent debugging reports
- Incident management
- Runbook management
- Recovery approval and execution tracking
- Reports and analytics
- Organization and team management

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | UI development |
| TypeScript | Type safety |
| Vite | Development server and build tool |
| Tailwind CSS | UI styling |
| TanStack React Query | Server state management |
| React Router | Application routing |
| Axios | HTTP API communication |

## 📁 Project Structure

```text
autoops-ai-frontend/
│
├── public/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── layouts/
│   ├── pages/
│   ├── routes/
│   ├── services/
│   ├── types/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## ⚙️ Prerequisites

Make sure the following tools are installed:

- Node.js (LTS)
- npm
- Git
- Visual Studio Code (recommended)

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone <YOUR_FRONTEND_REPOSITORY_URL>
```

### 2. Navigate to the project directory

```bash
cd autoops-ai-frontend
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

The backend URL can be changed according to the development or deployment environment.

Never store secret API keys, database credentials, or private backend tokens in frontend environment variables. Vite exposes `VITE_` variables to browser code.

### 5. Start the development server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build production application |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint checks |

## 🔐 Environment Configuration

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Backend API base URL |

Create `.env.example` with placeholder configuration and keep actual `.env` files out of Git.

## 🔗 Backend Integration

The frontend communicates with the separately maintained AutoOps AI backend.

**Backend:** Python + FastAPI

**API Base URL (development):**

```text
http://localhost:8000/api/v1
```

All API communication should be handled through a centralized service layer.

## 🧪 Testing

Frontend tests will be implemented using:

- Vitest
- React Testing Library

Run the test suite when configured:

```bash
npm run test
```

## 🚀 Production Build

Generate an optimized production build:

```bash
npm run build
```

The generated production files will be available inside:

```text
dist/
```

## 🔒 Security Guidelines

- Never commit `.env` files.
- Never expose private API keys or backend secrets.
- Validate user inputs.
- Handle authentication securely.
- Use HTTPS in production.
- Enforce authorization through the backend.
- Do not rely on frontend permissions as the only security control.

## 🗺️ Development Roadmap

- [x] React + TypeScript project initialization
- [ ] Application layout and navigation
- [ ] Authentication pages
- [ ] Dashboard
- [ ] Organization management
- [ ] Service monitoring UI
- [ ] Log upload and exploration
- [ ] AI debugging interface
- [ ] Incident management
- [ ] Runbook and recovery interface
- [ ] Reports and analytics
- [ ] Frontend testing
- [ ] Production deployment

## 📌 Project Status

**Current Stage:** Initial frontend setup

**Project:** AutoOps AI

**Repository:** Frontend

---

Built as part of the AutoOps AI platform.