# Moji — Realtime Chat App

A realtime chat application supporting 1-1 messages, group chats, friends, and online status. The repo contains **frontend** (React + Vite) and **backend** (Express + Socket.IO + MongoDB).

**Repo:** [github.com/chickenitcode/Moji](https://github.com/chickenitcode/Moji)

---

## Features

- Sign up / sign in / sign out (JWT + refresh token via cookie)
- Direct chat and group chat
- Realtime messaging via Socket.IO
- Friends: send, accept, decline requests
- Online / offline status
- Read receipts, unread message count
- Avatar upload (Cloudinary)
- Send images in messages
- Emoji picker
- Dark / light theme
- Infinite scroll message history
- Swagger API docs at `/api-docs`

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Zustand, React Router, Axios, Socket.IO Client, Zod, React Hook Form, shadcn/ui (Radix) |
| Backend | Node.js, Express 5, Socket.IO, Mongoose, JWT, bcrypt, Multer, Cloudinary, Swagger UI |
| Database | MongoDB |

---

## Folder structure

```
Moji_RealtimeChatApp/
├── backend/
│   ├── src/
│   │   ├── controllers/   # Auth, user, friend, message, conversation
│   │   ├── models/        # User, Session, Friend, FriendRequest, Conversation, Message
│   │   ├── routes/
│   │   ├── middlewares/
│   │   ├── socket/        # Socket.IO server + online users
│   │   ├── libs/          # MongoDB connection
│   │   ├── utils/
│   │   ├── swagger.json
│   │   └── server.js
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/    # Chat, auth, profile, friend request, sidebar, UI
    │   ├── pages/         # SignIn, SignUp, ChatApp
    │   ├── stores/        # Zustand: auth, chat, friend, socket, theme, user
    │   ├── services/
    │   ├── hooks/
    │   └── types/
    ├── .env.development
    ├── .env.production
    └── package.json
```

---

## Requirements

- Node.js 18+ (LTS recommended)
- MongoDB account (local or Atlas)
- [Cloudinary](https://cloudinary.com/) account (image / avatar upload)

---

## Setup & run locally

### 1. Clone the repo

```bash
git clone https://github.com/chickenitcode/Moji.git
cd Moji
```

### 2. Backend

```bash
cd backend
cp .env.example .env
# Fill in the variables in .env (see table below)
npm install
npm run dev
```

Server runs by default at `http://localhost:5001`
Swagger: `http://localhost:5001/api-docs`

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

App runs by default at `http://localhost:5173`

> Frontend's `.env.development` already points to `http://localhost:5001`. When building for production, Vite uses `.env.production`.

---

## Environment variables

### Backend (`backend/.env`)

| Variable | Description |
| --- | --- |
| `PORT` | Server port (default `5001`) |
| `MONGODB_CONNECTIONSTRING` | MongoDB connection string |
| `CLIENT_URL` | Frontend origin (CORS), e.g. `http://localhost:5173` |
| `ACCESS_TOKEN_SECRET` | JWT signing secret |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

Example (placeholder — **do not** commit real secrets):

```env
PORT=5001
MONGODB_CONNECTIONSTRING=mongodb+srv://<user>:<password>@<cluster>/<db>
CLIENT_URL=http://localhost:5173
ACCESS_TOKEN_SECRET=<your-secret>
CLOUDINARY_CLOUD_NAME=<cloud-name>
CLOUDINARY_API_KEY=<api-key>
CLOUDINARY_API_SECRET=<api-secret>
```

### Frontend

**Development** (`.env.development`):

```env
VITE_API_URL=http://localhost:5001/api
VITE_SOCKET_URL=http://localhost:5001/
```

**Production** (`.env.production`): update the deployed backend URL.

---

## Scripts

### Backend

| Command | Description |
| --- | --- |
| `npm run dev` | Run with Nodemon |
| `npm start` | Run production (`node src/server.js`) |

### Frontend

| Command | Description |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Build TypeScript + Vite |
| `npm run preview` | Preview build |
| `npm run lint` | ESLint |

---

## API overview

| Prefix | Description | Auth |
| --- | --- | --- |
| `/api/auth` | signup, signin, signout, refresh | Public |
| `/api/users` | profile (`/me`), search, upload avatar | Protected |
| `/api/friends` | friend list, requests (send / receive / accept / decline) | Protected |
| `/api/conversations` | create / get conversation, messages, mark seen | Protected |
| `/api/messages` | send direct / group messages | Protected |

See Swagger at `/api-docs` for request/response details.

### Socket.IO

- Connection is authenticated via JWT
- Main events: `online-users`, `join-conversation`
- Client auto-joins conversation rooms on connect

---

## Main flow

1. Sign up / sign in → receive `accessToken` (+ refresh token cookie)
2. Frontend stores the token, connects Socket.IO
3. Search for a user → send friend request → accept
4. Create direct / group conversation → send messages
5. New messages are pushed in realtime to participants; unread / seen status updates per conversation

---

## Notes

- The `.env` file is in `.gitignore` — only `.env.example` with sample values is committed.
- Backend's `CLIENT_URL` must match the frontend origin for CORS and cookies to work correctly.
- The production frontend currently points to the backend on Render (`moji-realtimechatapp-backend.onrender.com`).
