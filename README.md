<div align="center">

# 💬 Chat App

### **Instant messages. Zero delay.**

*A full-stack real-time chat application powered by Socket.IO, Express 5, and React 19.*

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Ant_Design-0170FE?style=for-the-badge&logo=antdesign&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

</div>

---

## ✨ Features

### Real-Time Messaging
- **Instant bidirectional chat** — live message delivery powered by **Socket.IO**
- **Room broadcasts** — Express 5 server coordinates connected clients in real time

### Frontend Experience
- **Responsive chat workspace** — clean pages, reusable components, and modal popups styled with **Ant Design** & **Tailwind CSS v4**
- **Reactive state** — lightweight **Zustand** store keeping messages and UI state in sync
- **Smooth transitions** — interface animations powered by **Motion**

### Developer Workflow
- **Split architecture** — dedicated `backend/` (Express 5 + Socket.IO) and `frontend/` (React 19 + Vite + TypeScript)
- **Single-command dev** — run both servers together via `npm run dev` (`concurrently`)
---

## 🗂️ Project Structure

```text
├── backend/
│   └── src/
│       └── socket/
│           └── server.js                 # Express & Socket.IO server entry

└── frontend/
    └── src/
        ├── App.tsx                       # Root app component & routing
        ├── index.css                     # Tailwind CSS theme tokens & global styles
        ├── main.tsx                      # React entry point
        ├── components/
        │   ├── Main.tsx                  # React entry point
        │   ├── chatOneOfOne/
        │   │   ├── Body.tsx              # Body component
        │   │   ├── Bottom.tsx            # Bottom component
        │   │   ├── ChatOneOfOne.tsx      # Chat One Of One component
        │   │   └── Header.tsx            # Header component
        │   ├── common/
        │   │   ├── Avatar.tsx            # Avatar component
        │   │   └── NameAndTitle.tsx      # Name And Title component
        │   └── userList/
        │       ├── UserList.tsx          # User List component
        │       ├── chatList/
        │       │   ├── ChatCard.tsx      # Chat Card component
        │       │   └── ChatList.tsx      # Chat List component
        │       └── message/
        │           ├── Message.tsx       # Message component
        │           └── SearchBar.tsx     # Search Bar component
        ├── pages/
        │   └── Home.tsx                  # Page view (Home)
        ├── popup/
        │   └── Popup.tsx                 # Modal / popup (Popup)
        ├── providers/
        │   └── AntdConfigProvider.tsx    # Provider / context (Antd Config Provider)
        ├── services/
        │   └── socket.ts                 # API / service module (socket)
        ├── store/
        │   └── chatStore.ts              # State store (chat Store)
        └── themeprovide/
            ├── theme-switcher.css        # Provider / context (theme switcher)
            ├── theme.ts                  # Provider / context (theme)
            └── ThemeSwitcher.tsx         # Provider / context (Theme Switcher)
```

---

## 🔧 Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/saumyamodi249/chat-app.git
cd chat-app
```

### 2️⃣ Backend

```bash
cd backend
npm install
npm run dev
```

### 3️⃣ Frontend

```bash
cd frontend
npm install
npm run dev
```

### Or Run Both Together (from root)

```bash
npm run install:all
npm run dev
```
---

## 🔄 How the App Flows (Startup, Auth & Sync)

```mermaid
flowchart TD
    A["Frontend Startup (main.tsx → providers → themeprovide)"] --> B["App Shell (App.tsx)"]
    B --> C["Zustand Store (store/)"]
    C --> D["Socket Service (services/ · socket.io-client)"]
    D <--> E["Backend Server (Express 5 · src/socket/server.js)"]
    E <--> F["Real-Time Room Broadcast (Socket.IO)"]
    F --> C
    C --> G["Live Chat UI (pages/ + components/ + popup/)"]
```

- **Startup:** Frontend initializes providers, theme, and Zustand store, then opens a persistent **Socket.IO** connection to the Express 5 server.
- **Real-Time Sync:** Outgoing messages emit via Socket.IO; the server broadcasts incoming events to connected clients so UI updates instantaneously.
- **Local Dev:** `npm run dev` launches both `backend/` and `frontend/` concurrently.


---

## License

Chat App is **licensed** under the [MIT License](LICENSE).
---

<div align="center">

Built by **Saumya Modi** · [@saumyamodi249](https://github.com/saumyamodi249)

</div>