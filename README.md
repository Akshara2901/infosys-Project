# CampusTrack – Lost & Found Portal

A full-stack web app that helps students report lost and found items on campus, get **AI-powered match suggestions**, and contact each other through built-in chat. Includes an admin dashboard for analytics and moderation.

## Features

- **Authentication** – register and log in with JWT-based sessions; passwords hashed with bcrypt
- **Campus-only sign-up** – student accounts must use a `@university.edu` email
- **Report lost items** – title, description, category, location, date and photo
- **Report found items** – same details, so owners can find them
- **AI matching** – Google Gemini compares lost and found items and suggests likely matches
- **In-app chat** – message the other person about a match, with read status
- **Safety tools** – block users and report abusive messages
- **Mark as resolved** – close a listing once the item is returned
- **Admin dashboard** – analytics overview, protected by an admin role

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Auth | JSON Web Tokens, bcryptjs |
| AI | Google Gemini (`@google/genai`) |

## Project Structure

```
Campustrack/
├── backend/
│   ├── config/         # MongoDB connection
│   ├── controllers/    # auth, items, messages, admin logic
│   ├── middlewares/    # JWT auth + admin guard
│   ├── models/         # User, LostItem, FoundItem, Message, Block, UserReport
│   ├── routes/         # API route definitions
│   └── server.js       # Express entry point
└── frontend/
    ├── components/     # Navbar, ChatWindow
    ├── pages/          # Landing, Login, Register, Dashboard, Report, Messages, Admin
    ├── services/       # Gemini service
    ├── store/          # AppContext (global state + API calls)
    └── App.tsx
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- A MongoDB database ([MongoDB Atlas](https://www.mongodb.com/atlas) free tier works well)
- A [Gemini API key](https://aistudio.google.com/app/apikey)

### 1. Clone the repository

```bash
git clone https://github.com/Akshara2901/campustrack-Project.git
cd campustrack-Project
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a file named `backend/.env`:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
API_KEY=your_gemini_api_key
GOOGLE_API_KEY=your_gemini_api_key
```

Start the server:

```bash
npm run dev
```

Check that it works by opening `http://localhost:5000/api/health`. You should see `"database": "connected"`.

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a file named `frontend/.env.local`:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Start the app:

```bash
npm run dev
```

Open **http://localhost:3000** in your browser.


## How the Matching Works

1. A user reports a lost or found item.
2. When viewing the dashboard, the backend sends the item and candidate items of the opposite type to Gemini.
3. Gemini compares descriptions, categories, locations and dates, and returns likely matches.
4. The owner and finder can then open a chat to arrange the return.



## License

This project is for educational purposes.
