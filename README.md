# ⚔️ Kahoot Battle – Live Quiz Arena

**Kahoot Battle** is a real-time multiplayer quiz platform where users can create, host, and participate in interactive quiz competitions. Players join games using a unique 6-digit PIN or QR code, compete against others, answer timed questions, and earn points based on their accuracy and response speed.

The platform provides an engaging quiz experience with live leaderboards, instant score updates, podium celebrations, and performance reports.

---

## 🚀 Key Features

### 👤 User Roles
- **Host:** Create quizzes, manage questions, launch games, and monitor participants.
- **Player:** Join live games, answer questions, and compete with other players.
- **Admin:** Manage users, quizzes, and platform activities.

### 🎮 Live Multiplayer Quiz
- Join games using a unique 6-digit PIN.
- QR code-based game joining.
- Real-time player lobby.
- Timed questions with countdown timers.
- Instant answer submission and result updates.
- Automatic game progression.

### 🏆 Scoring & Competition
- Speed-based scoring system.
- Accuracy-based points calculation.
- Live leaderboard updates.
- Winner podium and final rankings.
- Individual player performance tracking.

### 📝 Quiz Management
- Create and manage custom quizzes.
- Add multiple-choice questions.
- Configure question timers and difficulty.
- Organize quizzes for multiplayer sessions.

### 📊 Reports & Analytics
- View game performance reports.
- Track player scores and accuracy.
- Analyze quiz results.
- Visualize performance using charts.

### 🤖 AI-Powered Features
- AI-assisted quiz generation.
- Generate questions from provided content.
- Support for document-based question generation.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| Tailwind CSS | UI styling |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| Socket.IO | Real-time multiplayer communication |
| JWT | Authentication |
| bcrypt | Password hashing |
| Zod | Input validation |
| Recharts | Data visualization |
| Gemini / OpenAI / Groq | AI integration |
| pdf-parse | PDF text extraction |

---

## 📁 Project Structure

```text
Kahoot-Battle/
│
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       │   ├── auth/
│       │   ├── host/
│       │   ├── player/
│       │   └── admin/
│       ├── context/
│       ├── hooks/
│       ├── services/
│       ├── App.jsx
│       └── main.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── validators/
│   ├── realtime/
│   ├── services/
│   ├── utils/
│   └── server.js
│
├── loadtest/
│   └── join-and-answer.js
│
├── .gitignore
├── README.md
├── PROMPTS.md
└── SPEC.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Kahoot-Battle.git

cd Kahoot-Battle
```

### 2. Backend Setup

```bash
cd server

npm install
```

Create a `.env` file inside the server directory:

```env
PORT=5000

MONGO_URI=mongodb://127.0.0.1:27017/kahoot_battle

JWT_SECRET=your_secret_key

CLIENT_URL=http://localhost:5173

AI_API_KEY=your_ai_api_key
```

Start the backend:

```bash
npm run dev
```

Backend runs at:

`http://localhost:5000`

### 3. Frontend Setup

Open another terminal:

```bash
cd client

npm install
```

Create a `.env` file inside the client directory:

```env
VITE_SERVER_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Frontend runs at:

`http://localhost:5173`

### 4. Database Setup

Make sure MongoDB is installed and running locally, or configure your MongoDB Atlas connection string in the backend `.env` file.

---

## 🔄 How the Application Works

1. **Authentication:** Users register or log in to access the platform.
2. **Quiz Creation:** The host creates a quiz and adds questions.
3. **Game Creation:** The host launches a multiplayer session.
4. **Joining:** Players enter the 6-digit PIN or scan the QR code.
5. **Live Lobby:** Players wait until the host starts the game.
6. **Gameplay:** Questions appear with a countdown timer.
7. **Answer Submission:** Players submit answers before time expires.
8. **Scoring:** The system calculates points based on correctness and response speed.
9. **Leaderboard:** Scores are updated and displayed in real time.
10. **Results:** The game concludes with a winner podium and performance report.

---

## ⚡ Real-Time Communication

Kahoot Battle uses **Socket.IO** to enable real-time communication between the server and connected clients.

It supports:
- Player joining and leaving.
- Live lobby updates.
- Question broadcasting.
- Answer submission.
- Timer synchronization.
- Real-time leaderboard updates.
- Game completion events.

This ensures that all participants experience synchronized gameplay.

---

## 🔐 Security & Validation

- JWT-based authentication.
- Password hashing using bcrypt.
- Request validation using Zod.
- Protected API routes.
- Server-side answer verification.
- Controlled game state transitions.
- Database-backed game and player records.

---

## 🎯 Project Objectives

- Build an interactive multiplayer learning platform.
- Implement real-time communication using WebSockets.
- Understand client-server architecture.
- Handle concurrent players and game sessions.
- Develop scalable REST APIs.
- Integrate AI into quiz generation.
- Provide meaningful performance analytics.

---

## 👥 Team Members

Developed as a collaborative academic project for **PS04 – Full Stack Development**.

| S. No. | Team Member | Contribution |
|---|---|---|
| 1 | Member 1 | Frontend Development |
| 2 | Member 2 | Backend Development |
| 3 | Member 3 | Real-Time Game Logic |
| 4 | Member 4 | Database & Integration |

---

## 🔮 Future Enhancements

- Global tournaments and competitions.
- Custom avatars and player profiles.
- Advanced AI-generated quizzes.
- Multiple quiz categories and difficulty levels.
- Anti-cheating mechanisms.
- Advanced game analytics.
- Public quiz sharing and community challenges.

---

## 📌 Conclusion

Kahoot Battle combines full-stack web development, real-time communication, database management, and AI integration to create an interactive multiplayer quiz experience.

It transforms traditional quizzes into competitive, engaging, and collaborative learning sessions.

**Learn. Compete. Conquer. 🏆**

