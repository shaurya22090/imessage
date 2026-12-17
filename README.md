# iMessage

A full-stack, real-time messaging web application inspired by Apple's iMessage. Built with React, Express, MongoDB, Socket.IO, Clerk, and ImageKit, featuring live online presence, media sharing, customizable accent themes, macOS-style wallpapers, and optional keystroke sound effects.

![iMessage Screenshot](./frontend/public/screenshot-for-readme.png)

## Features

- **Real-Time Messaging & Presence:** Instant 1-on-1 messaging and live online/offline status indicators powered by Socket.IO.
- **Authentication & User Sync:** Secure sign-in and session management with Clerk, paired with a Clerk Webhook handler to automatically sync `user.created`, `user.updated`, and `user.deleted` events to MongoDB.
- **Image & Video Sharing:** Upload images and videos (up to 25 MB) via Multer and ImageKit, with on-the-fly image optimization (`f-auto`, `q-auto`) and auto-generated video poster thumbnails.
- **Customizable Appearance:**
  - Light & Dark mode toggle.
  - **11 Accent Theme Presets:** Default, Sky, Lavender, Mint, Netflix, Uber, Spotify, Coinbase, Airbnb, Discord, and Rabbit.
  - **13 Chat Wallpapers:** Curated Desktop and Abstract backdrops persisted in `localStorage`.
- **Sound Effects:** Optional mechanical keystroke sounds while typing and sending messages.
- **Responsive Design:** Split-pane layout on desktop and seamless conversation switching on mobile, with search filtering across both **Chats** and **Users** tabs.
- **Production-Ready Docker Setup:** Multi-stage `Dockerfile` that builds the Vite SPA and serves it directly from the Express backend.

## Tech Stack

**Frontend**
- React 19 & Vite 8 (with React Compiler)
- Tailwind CSS v4 & HeroUI v3
- Zustand (state management & persistence)
- React Router v8
- Socket.IO Client & Axios
- Clerk (`@clerk/react`)
- Lucide React & React Hot Toast

**Backend**
- Node.js (ESM) & Express 5
- MongoDB & Mongoose 9
- Socket.IO 4
- Clerk (`@clerk/express` & `@clerk/backend/webhooks`)
- ImageKit (`@imagekit/nodejs`) & Multer
- Cron (production keep-alive ping)

## Project Structure

```text
imessage/
├── backend/
│   ├── src/
│   │   ├── controllers/      # Auth and message request handlers
│   │   ├── lib/              # MongoDB, Socket.IO, ImageKit, and Cron setup
│   │   ├── middleware/       # Clerk auth protection & Multer media upload
│   │   ├── models/           # Mongoose User and Message schemas
│   │   ├── routes/           # /api/auth and /api/messages routes
│   │   ├── seed/             # Sample user seeding script
│   │   ├── webhooks/         # Clerk user-sync webhook
│   │   └── server.js         # Express entry point
│   └── package.json
├── frontend/
│   ├── public/               # Sounds, wallpapers, logos, and README screenshot
│   ├── src/
│   │   ├── components/       # Auth, Chat, Theme, and Wallpaper UI components
│   │   ├── context/          # Theme and Wallpaper context providers
│   │   ├── data/             # Theme presets and wallpaper definitions
│   │   ├── hooks/            # Sound, media query, scroll, and conversation hooks
│   │   ├── lib/              # Axios instance, ImageKit helpers, utilities
│   │   ├── pages/            # AuthPage and ChatPage
│   │   ├── store/            # Zustand stores (useAuthStore, useChatStore)
│   │   └── styles/           # HeroUI theme preset CSS variables
│   └── package.json
└── Dockerfile                # Multi-stage production build
```

## Prerequisites

- **Node.js** v20+ (v22 recommended)
- **MongoDB** database URI (local or MongoDB Atlas)
- **Clerk** account (Publishable Key, Secret Key, and Webhook Signing Secret)
- **ImageKit** account (Private Key for media uploads)

## Environment Variables

Create a `.env` file in `backend/` and another in `frontend/`.

### Backend (`backend/.env`)

```env
PORT=3000
NODE_ENV=development
DB_URI=your_mongodb_connection_string
Frontend_URL=http://localhost:5173

# Clerk
CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SIGNING_SECRET=whsec_...

# ImageKit (required for image/video uploads)
IMAGEKIT_PRIVATE_KEY=private_...
```

> **Note:** `Frontend_URL` is case-sensitive and is used for CORS, Socket.IO, and the production cron health ping.

### Frontend (`frontend/.env`)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
```

## Getting Started (Local Development)

1. **Clone the repository**
   ```bash
   git clone https://github.com/shaurya22090/imessage.git
   cd imessage
   ```

2. **Install dependencies**
   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   ```

3. **(Optional) Seed sample users**
   Populate MongoDB with 20 sample users to test conversations:
   ```bash
   cd backend
   npm run db:seed
   ```

4. **Run the development servers**
   - **Backend** (runs on `http://localhost:3000`):
     ```bash
     cd backend
     npm run dev
     ```
   - **Frontend** (runs on `http://localhost:5173`):
     ```bash
     cd frontend
     npm run dev
     ```

5. **Configure Clerk Webhooks**
   Point your Clerk webhook endpoint to `<your-backend-url>/api/webhooks/clerk` (use a tunnel like ngrok for local testing) and subscribe to `user.created`, `user.updated`, and `user.deleted`.

## Docker Deployment

The included multi-stage `Dockerfile` builds the frontend SPA and bundles it with the Express backend on port `3001`:

```bash
docker build \
  --build-arg VITE_CLERK_PUBLISHABLE_KEY=pk_live_... \
  -t imessage .

docker run -p 3001:3001 --env-file backend/.env imessage
```

## API Overview

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/Health` | No | Server health check |
| `POST` | `/api/webhooks/clerk` | Webhook | Syncs Clerk user events to MongoDB |
| `GET` | `/api/auth/check` | Yes | Returns the authenticated user's profile |
| `GET` | `/api/messages/users` | Yes | Lists all users except the logged-in user |
| `GET` | `/api/messages/conversations` | Yes | Lists chat partners sorted by latest message |
| `GET` | `/api/messages/:id` | Yes | Fetches message history with a specific user |
| `POST` | `/api/messages/send/:id` | Yes | Sends a text and/or media message (`media` form field) |

## License

ISC