# Moji — Realtime Chat App

Ứng dụng chat realtime hỗ trợ tin nhắn 1-1, nhóm, kết bạn và trạng thái online. Repo gồm **frontend** (React + Vite) và **backend** (Express + Socket.IO + MongoDB).

**Repo:** [github.com/chickenitcode/Moji](https://github.com/chickenitcode/Moji)

---

## Tính năng

- Đăng ký / đăng nhập / đăng xuất (JWT + refresh token qua cookie)
- Chat trực tiếp (direct) và chat nhóm (group)
- Gửi tin nhắn realtime qua Socket.IO
- Kết bạn: gửi, chấp nhận, từ chối lời mời
- Trạng thái online / offline
- Đánh dấu đã xem, đếm tin chưa đọc
- Upload avatar (Cloudinary)
- Gửi ảnh trong tin nhắn
- Emoji picker
- Dark / light theme
- Infinite scroll lịch sử tin nhắn
- Swagger API docs tại `/api-docs`

---

## Tech stack

| Layer | Công nghệ |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Zustand, React Router, Axios, Socket.IO Client, Zod, React Hook Form, shadcn/ui (Radix) |
| Backend | Node.js, Express 5, Socket.IO, Mongoose, JWT, bcrypt, Multer, Cloudinary, Swagger UI |
| Database | MongoDB |

---

## Cấu trúc thư mục

```
Moji_RealtimeChatApp/
├── backend/
│   ├── src/
│   │   ├── controllers/   # Auth, user, friend, message, conversation
│   │   ├── models/        # User, Session, Friend, FriendRequest, Conversation, Message
│   │   ├── routes/
│   │   ├── middlewares/
│   │   ├── socket/        # Socket.IO server + online users
│   │   ├── libs/          # Kết nối MongoDB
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

## Yêu cầu

- Node.js 18+ (khuyến nghị LTS)
- Tài khoản MongoDB (local hoặc Atlas)
- Tài khoản [Cloudinary](https://cloudinary.com/) (upload ảnh / avatar)

---

## Cài đặt & chạy local

### 1. Clone repo

```bash
git clone https://github.com/chickenitcode/Moji.git
cd Moji
```

### 2. Backend

```bash
cd backend
cp .env.example .env
# Chỉnh các biến trong .env (xem bảng bên dưới)
npm install
npm run dev
```

Server mặc định chạy tại `http://localhost:5001`  
Swagger: `http://localhost:5001/api-docs`

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

App mặc định chạy tại `http://localhost:5173`

> Frontend đã có `.env.development` trỏ tới `http://localhost:5001`. Khi chạy production build, Vite dùng `.env.production`.

---

## Biến môi trường

### Backend (`backend/.env`)

| Biến | Mô tả |
| --- | --- |
| `PORT` | Cổng server (mặc định `5001`) |
| `MONGODB_CONNECTIONSTRING` | Chuỗi kết nối MongoDB |
| `CLIENT_URL` | Origin frontend (CORS), ví dụ `http://localhost:5173` |
| `ACCESS_TOKEN_SECRET` | Secret ký JWT |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

Ví dụ (placeholder — **không** commit secret thật):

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

**Production** (`.env.production`): cập nhật URL backend đã deploy.

---

## Scripts

### Backend

| Lệnh | Mô tả |
| --- | --- |
| `npm run dev` | Chạy với Nodemon |
| `npm start` | Chạy production (`node src/server.js`) |

### Frontend

| Lệnh | Mô tả |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Build TypeScript + Vite |
| `npm run preview` | Preview bản build |
| `npm run lint` | ESLint |

---

## API tổng quan

| Prefix | Mô tả | Auth |
| --- | --- | --- |
| `/api/auth` | signup, signin, signout, refresh | Public |
| `/api/users` | profile (`/me`), search, upload avatar | Protected |
| `/api/friends` | danh sách bạn, lời mời (gửi / nhận / accept / decline) | Protected |
| `/api/conversations` | tạo / lấy conversation, messages, mark seen | Protected |
| `/api/messages` | gửi tin direct / group | Protected |

Chi tiết request/response xem Swagger tại `/api-docs`.

### Socket.IO

- Kết nối có xác thực JWT
- Sự kiện chính: `online-users`, `join-conversation`
- Client tự join các room conversation khi kết nối

---

## Luồng chính

1. Đăng ký / đăng nhập → nhận `accessToken` (+ refresh token cookie)
2. Frontend lưu token, kết nối Socket.IO
3. Tìm user → gửi lời mời kết bạn → accept
4. Tạo conversation direct / group → gửi tin nhắn
5. Tin mới đẩy realtime tới participants; unread / seen cập nhật theo conversation

---

## Ghi chú

- File `.env` nằm trong `.gitignore` — chỉ commit `.env.example` với giá trị mẫu.
- `CLIENT_URL` trên backend phải khớp origin frontend để CORS và cookie hoạt động đúng.
- Production frontend hiện trỏ backend trên Render (`moji-realtimechatapp-backend.onrender.com`).
