# Student Budget & Money Tracking System

Production-ready full-stack app to help students manage monthly money from parents (example: Rs. 15,000/month).

## Tech Stack
- Frontend: React + Vite + Tailwind CSS
- Backend: Node.js + Express
- Database: MongoDB
- Auth: JWT
- Charts: Recharts
- Export: PDFKit

## Folder Structure

```text
student-budget-tracker/
  client/
    src/
      api/
      components/
      context/
      pages/
      utils/
  server/
    src/
      config/
      controllers/
      middleware/
      models/
      routes/
      services/
      utils/
      validations/
      seed/
  docs/
```

## Features Implemented
1. Dynamic daily limit recalculation
2. AI-based expense prediction (trend based)
3. Spending heatmap visualization
4. Category-wise analytics
5. Goal-based saving tracker
6. Emergency saving mode toggle
7. Auto alerts when nearing budget end
8. Monthly performance score
9. Smart behavioral tips
10. Export report in PDF

## Setup Instructions

### 1) Install dependencies

From root folder:

```bash
npm install
npm install --prefix server
npm install --prefix client
```

### 2) Environment setup

Create files:
- `server/.env` from `server/.env.example`
- `client/.env` from `client/.env.example`

Example `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/student_budget_tracker
JWT_SECRET=replace_with_a_strong_secret
NODE_ENV=development
```

### 3) Run MongoDB

Make sure local MongoDB service is running, or use MongoDB Atlas connection URI.

### 4) Seed sample data

```bash
npm run seed
```

Seed login:
- Email: demo@student.com
- Password: password123

### 5) Run app (frontend + backend)

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## API Documentation

Detailed API docs are available in [docs/API.md](docs/API.md).

## Notes for Placement Showcase
- Clean and modular architecture
- Real-world validation + error handling
- Dashboard analytics + prediction + export
- Beginner-friendly and readable code
