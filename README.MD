Project Kaushal

A Skill-Swapping Platform with Smart Matching & Real-Time Collaboration

Project Kaushal is a full-stack skill-swapping application that connects users based on the skills they want to learn and the skills they can teach.
It includes real-time video calling, interactive whiteboard, chat, and a custom skill-based matching algorithm.

The project follows a monorepo structure with both frontend and backend in a single repository.

Tech Stack
Frontend (React + Firebase Client SDK)

React (Vite)

Firebase Authentication

Firestore client SDK

ZegoCloud for:

Video calling

Real-time chat

Whiteboard collaboration

TailwindCSS (if used)

Axios for API communication

Backend (Express + Firebase Admin SDK)

Node.js + Express

Firebase Admin SDK for:

Secure server-side operations

Firestore access

Authentication validation

Custom skill-matching algorithm (hosted on backend)

Firestore as database

Firebase service account (secure, ignored using .gitignore)

Folder Structure
Project_Kaushal/
│
├── kaushal-frontend/                 # React + Firebase client
│   ├── src/
│   ├── public/
│   ├── .env.example
│   └── package.json
│
├── kaushal-backend/
│   └── express-backend/              # Express + Firebase Admin
│       ├── src/
│       ├── .env.example
│       ├── package.json
│       └── serviceAccountKey.json (ignored)
│
└── README.md

✅ Features
🔹 1. Skill-Swapping System

Users can:

Add skills they can teach

Add skills they want to learn

Get matched with users based on a custom scoring algorithm

View recommended matches sorted by compatibility

🔹 2. Smart Matching Algorithm

Backend calculates compatibility using:

Skill overlap

Skill priority

User availability

Location (optional)

Weight-based scoring

🔹 3. Real-Time Video Calling

Powered by ZegoCloud:

High-quality video call

Multi-user sessions

Real-time signaling

Low latency

🔹 4. Real-Time Chat

In-call chat using Zego SDK for:

Text messages

Emojis (if enabled)

Typing indicators

🔹 5. Interactive Whiteboard

Real-time whiteboard for collaboration using Zego UIKit:

Draw

Erase

Highlight

Share ideas visually

🔹 6. Authentication & Profiles

Firebase Auth (Frontend)

Secure token verification using Firebase Admin (Backend)

User profiles stored in Firestore

Running the Project Locally
1. Clone the Repository
git clone https://github.com/gayatrimishraa/Project_Kaushal
cd Project_Kaushal

Frontend Setup
cd kaushal-frontend
npm install


Create your .env file based on .env.example:

VITE_FIREBASE_API_KEY=your_key
VITE_FIREBASE_AUTH_DOMAIN=your_value
VITE_FIREBASE_PROJECT_ID=your_value
VITE_ZEGO_APP_ID=your_value
VITE_ZEGO_SERVER_SECRET=your_value
VITE_BACKEND_URL=http://localhost:3000


Run the development server:

npm run dev


Default address:

http://localhost:5173

Backend Setup
cd kaushal-backend/express-backend
npm install


Create .env using .env.example:

PORT=5000
FIREBASE_PROJECT_ID=your_value
FIREBASE_CLIENT_EMAIL=your_value
FIREBASE_PRIVATE_KEY=your_value


Add your Firebase service account file:
serviceAccountKey.json   


Start backend:
node server.js


Backend runs at:
http://localhost:3000

Running Frontend & Backend Together

Open 2 terminals:

Terminal 1 (Backend)
cd kaushal-backend/express-backend
node server.js

Terminal 2 (Frontend)
cd kaushal-frontend
npm run dev

Security Notes

.env files are ignored in frontend & backend

serviceAccountKey.json is ignored

Firebase private keys must never be uploaded

Use .env.example files to share required config
