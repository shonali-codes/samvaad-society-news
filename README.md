# 🏘️ Samvaad - Society News Platform

A resilient, offline-first hyperlocal news platform designed for Indian housing societies. Built with the **Panchvyuh (पंचव्यूह)** 5-layer defense framework for maximum resilience during emergencies.

## 🌟 Key Features

### Core Functionality
- **Multi-tenant SaaS** - One platform, many societies
- **Role-based Access** - Editor → Backup Editor → Reporter → Resident
- **Approval Workflow** - Submit → Review → Publish
- **2-Month Archive** - Auto-cleanup with configurable retention
- **Verification Badges** - 🟢 Official | 🔵 Verified | ⚪ Unverified

### Panchvyuh Defense Layers

| Layer | Feature | Implementation |
|-------|---------|----------------|
| 1️⃣ **Communication** | Dual-mode operation | Cloud + Local server sync |
| 2️⃣ **Power** | Low-power mode | Raspberry Pi compatible, PWA caching |
| 3️⃣ **Data** | Resilient storage | IndexedDB offline, SQLite local |
| 4️⃣ **Authority** | Editor failover | Auto-activate backup editors after 24h inactivity |
| 5️⃣ **Trust** | Verification system | Official/Verified/Unverified badges |

### Emergency Preparedness
- Pre-built emergency templates (Shelter, All Clear, Water Distribution, etc.)
- One-click quick alerts
- Critical notification priority
- Works without internet

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLOUD SERVER                              │
│  (Normal operations - multi-tenant SaaS)                     │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Node.js + Express + SQLite                             │ │
│  │  - Multi-society management                             │ │
│  │  - User authentication                                  │ │
│  │  - News CRUD + approval workflow                        │ │
│  │  - Sync endpoint                                        │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              ↕ Sync
┌─────────────────────────────────────────────────────────────┐
│              LOCAL SERVER (Raspberry Pi)                     │
│  (Emergency mode - single society)                           │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Same codebase, IS_LOCAL_SERVER=true                    │ │
│  │  - Accessible via society WiFi                          │ │
│  │  - Full functionality offline                           │ │
│  │  - Syncs with cloud when online                         │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              ↕ Cache
┌─────────────────────────────────────────────────────────────┐
│              PWA CLIENT (Mobile/Web)                         │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  React + Vite + IndexedDB (Dexie)                       │ │
│  │  - Offline-first with service worker                    │ │
│  │  - Auto-switches between cloud/local                    │ │
│  │  - Caches news for offline reading                      │ │
│  └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn

### Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Edit .env with your settings
# Important: Change JWT_SECRET in production!

# Initialize database
npm run init-db

# Start server
npm run dev
```

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

### Access the App
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001

## 📱 User Roles

| Role | Can Do | Cannot Do |
|------|--------|-----------|
| **Editor** | Everything - publish, approve, manage users, settings | - |
| **Backup Editor** | Approve/reject news, manage reporters, emergency alerts | Change settings, delete society |
| **Reporter** | Write and submit news | Publish directly, approve others' news |
| **Resident** | Read news, view alerts | Write or manage anything |

## 🔄 Workflow

```
Reporter writes article
        ↓
    [PENDING]
        ↓
Editor/Backup Editor reviews
        ↓
   ┌────┴────┐
   ↓         ↓
[APPROVED] [REJECTED]
   ↓         ↓
[PUBLISHED] Reporter notified
```

## 🍓 Raspberry Pi Setup

For local server resilience:

1. Install Node.js on Raspberry Pi
2. Clone this repository
3. Set environment variables:
   ```
   IS_LOCAL_SERVER=true
   CLOUD_SYNC_URL=https://your-cloud-server.com
   ```
4. Run the server
5. Connect society WiFi to Pi
6. Access via `http://192.168.1.x:3001` or configure mDNS

## 🔐 Security

- JWT-based authentication
- Password hashing with bcrypt (12 rounds)
- Role-based access control
- Society isolation (users can only access their society)
- Rate limiting ready

## 📁 Project Structure

```
society-news-platform/
├── backend/
│   ├── server.js           # Main server entry
│   ├── routes/
│   │   ├── auth.js         # Authentication
│   │   ├── news.js         # News CRUD
│   │   ├── users.js        # User management
│   │   ├── society.js      # Society settings
│   │   ├── emergency.js    # Emergency alerts
│   │   └── sync.js         # Offline sync
│   ├── middleware/
│   │   └── auth.js         # JWT verification
│   └── utils/
│       ├── database.js     # SQLite setup
│       ├── archival.js     # 2-month cleanup
│       └── failover.js     # Editor failover
│
├── frontend/
│   ├── src/
│   │   ├── pages/          # All page components
│   │   ├── components/     # Reusable components
│   │   ├── context/        # React contexts
│   │   └── utils/          # API, offline DB
│   ├── vite.config.js      # Vite + PWA config
│   └── tailwind.config.js  # Styling
│
└── docs/                   # Additional documentation
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register-society` - Register new society + editor
- `POST /api/auth/join-society` - Join existing society
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### News
- `GET /api/news/published/:societyId` - Get published news
- `GET /api/news/today/:societyId` - Today's news + alerts
- `POST /api/news` - Create news (multipart for images)
- `POST /api/news/:id/approve` - Approve news
- `POST /api/news/:id/reject` - Reject news

### Emergency
- `GET /api/emergency/alerts/:societyId` - Active alerts
- `POST /api/emergency/alerts/activate` - Send alert
- `POST /api/emergency/quick-alert` - Quick alert (shelter, all-clear)

### Sync
- `GET /api/sync/full/:societyId` - Full data export
- `GET /api/sync/updates/:societyId` - Incremental updates
- `POST /api/sync/receive` - Receive offline changes

## 🎨 Tech Stack

**Backend:**
- Node.js + Express
- better-sqlite3 (fast, portable)
- JWT + bcrypt
- multer (file uploads)

**Frontend:**
- React 18 + Vite
- React Router v6
- Tailwind CSS
- Dexie (IndexedDB)
- Lucide React (icons)
- date-fns

**PWA:**
- vite-plugin-pwa
- Service Worker caching
- Offline-first architecture

## 🇮🇳 Made for India

- Designed for housing society management
- Hindi/regional language ready (Noto Sans Devanagari)
- Works on low-end devices
- Low bandwidth optimized
- Emergency preparedness focused

## 📄 License

MIT License - Free to use and modify

---

Built with ❤️ for community resilience
