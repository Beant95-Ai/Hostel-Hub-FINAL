# Hostel-Hub-FINAL 

A full-stack hostel management web app for university hostels. Students, wardens and admins log in with their own roles and manage rooms, complaints, visitor passes, notices, laundry and the canteen, with live updates.

**Frontend:** React 18 + Vite · **Backend:** Node.js, Express · **Database:** MongoDB (Mongoose)

---

## Features

| Role | What they can do |
|---|---|
| **Student** | Raise and track complaints, request visitor passes, order canteen food (UPI / card / cash demo), book laundry slots, view notices, upload ID card |
| **Warden** | Approve or reject visitor passes, update complaint status, allot rooms, publish notices with attachments, view students |
| **Admin** | Everything a warden can do, plus manage staff users |

- Cookie-based JWT authentication (httpOnly cookie), bcrypt password hashing, role-based access
- File uploads with Multer (ID cards, notice attachments, food photos)
- Real-time updates with Socket.IO

---

## React concepts used in this project

The React side (`client/`) uses these concepts inside real pages, not in a separate demo.

| Concept | Where it is used |
|---|---|
| **Components** | One component per page (`src/pages/*`), plus small reusable ones: `StatCard`, `Modal`, `PageHead`, `Badge` (`src/components/ui.jsx`); `Sidebar`, `SidebarFooter`, `UserBadge` (`src/components/Layout.jsx`) |
| **Props** | `StatCard({ label, value })` is reused for every dashboard card in `Home.jsx`; `<Sidebar open={open} />` in `Layout.jsx` |
| **Virtual DOM** | Handled by React. Lists use unique `key` props so React can diff items correctly (for example complaints and stat cards) |
| **`useState`** | Form values and status filter in `Complaints.jsx`, form in `Visitors.jsx`, mobile menu in `Layout.jsx`, cart in `Mess.jsx` |
| **`useEffect`** | `Layout.jsx` with `[pathname]` updates the browser tab title on every route change; `Home.jsx` with `[]` fetches the daily quote once; `ThemeContext.jsx` with `[color]` applies the theme; `Modal` in `ui.jsx` adds an Esc-key listener with a **cleanup** function |
| **`useContext` / Context API** | `AuthContext` (`useAuth()`: logged-in user, logout), `ToastContext` (`useToast()`: popup messages), `ThemeContext` (`useTheme()`: app accent colour, changed from the Profile page). Providers are set up in `src/main.jsx` |
| **Prop drilling and its fix** | In `Layout.jsx` the `user` object used to be passed `Layout → Sidebar → SidebarFooter → UserBadge` although only `UserBadge` needed it. It is now solved with Context: each component reads what it needs with `useAuth()`, so no props are passed through the middle components |
| **Forms and input events** | `Complaints.jsx` and `Visitors.jsx` use **controlled inputs** (`value` + `onChange`), a single `handleChange` for many fields using `e.target.name`, `e.preventDefault()` on submit, a live character counter and live phone validation |
| **Synthetic events** | Every `onClick`, `onChange` and `onSubmit` receives React's `SyntheticBaseEvent`. In `Complaints.jsx` the `handleChange` handler logs `e.constructor.name`, `e.type`, `e.target.name` and `e.nativeEvent` to the browser console so it can be inspected |

---

## Project structure

```
hostel-hub/
├── client/                     # React frontend (Vite)
│   └── src/
│       ├── main.jsx            # App entry, wraps Context providers
│       ├── App.jsx             # Routes
│       ├── AuthContext.jsx     # Auth Context (useAuth)
│       ├── ThemeContext.jsx    # Theme Context (useTheme)
│       ├── live.js             # Data fetching + Socket.IO live updates
│       ├── components/         # Layout, Toast, reusable UI (ui.jsx)
│       └── pages/              # Home, Complaints, Visitors, Rooms, Mess, ...
└── server/                     # Express API
    ├── routes/                 # auth, complaints, rooms, canteen, ...
    ├── models/                 # Mongoose models
    ├── middleware/             # JWT auth, Multer upload
    └── server.js
```

---

## Getting started

### Prerequisites
- [Node.js 20 LTS](https://nodejs.org)
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) running locally (or a MongoDB Atlas connection string)

### 1. Clone and install

```bash
git clone <your-repo-url>
cd hostel-hub
```

### 2. Start the backend

```bash
cd server
npm install
npm run dev
```

You should see `MongoDB connected` and `API running on port 5000`.
On first start the server creates the default warden and admin, rooms, mess menu and canteen items automatically.

Environment variables are in `server/.env`:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/hostel_hub
JWT_SECRET=change_this_to_a_long_random_string
CLIENT_URL=http://localhost:5173
```

### 3. Start the frontend (new terminal)

```bash
cd client
npm install
npm run dev
```

Open **http://localhost:5173**

### Demo logins

| Role | ID | Password |
|---|---|---|
| Warden | `WARDEN01` | `warden123` |
| Admin | `ADMIN01` | `admin123` |
| Student | Use **Sign up** and choose Student | your choice |

> Change these passwords and `JWT_SECRET` before deploying anywhere public.

### Common problems

| Problem | Fix |
|---|---|
| `ECONNREFUSED 127.0.0.1:27017` | MongoDB is not running. Start the MongoDB service |
| `EADDRINUSE :::5000` | Port 5000 is already in use. Stop the old server, or change `PORT` in `server/.env` and `API` in `client/vite.config.js` |
| `npm install` peer dependency error | Run `npm install --legacy-peer-deps` |

---

## How to see the React concepts working

1. **`useState`**: open **Complaints** and click the status filter buttons (all / pending / in-progress / resolved).
2. **`useEffect`**: click through **Rooms**, **Complaints**, **Notices** and watch the browser tab title change.
3. **Synthetic event**: open DevTools (F12) → Console, type in the Complaint title, and see the `SyntheticBaseEvent` log.
4. **Controlled form**: type in the Complaint description and watch the live `x / 300 characters` counter; in **Visitors**, the phone field accepts only digits and the button stays disabled until 10 digits are entered.
5. **Context API / `useContext`**: open **Profile** → **App colour** and switch colours; the whole app updates.
6. **Prop drilling fix**: read the BEFORE/AFTER comment in `client/src/components/Layout.jsx`.

---

## Tech stack

- **Frontend:** React 18, React Router, Vite, Axios, Socket.IO client, lucide-react
- **Backend:** Express, Mongoose, JSON Web Tokens, bcrypt, Multer, Socket.IO
- **Database:** MongoDB

## License

For educational use.
