# How DRISHTI Command Center Is Made

> **Tip for asking Gemini:** You can upload or paste this file into Gemini and ask questions like:
> - *"Using this file, explain how DRISHTI Command Center works step by step."*
> - *"How does the app work without a backend server?"*
> - *"How are role-based privileges and the profile menu implemented?"*
> - *"Walk me through the React context and WebSocket data flow."*

---

## 1. Project Overview

**DRISHTI Command Center** is a frontend real-time surveillance monitoring and operational dashboard built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS v4**.

- **App Root Directory:** `frontend_member_1/command-center`
- **Dev Server URL:** `http://127.0.0.1:5173`
- **Core Purpose:** Monitor live camera feeds, track cameras and incidents on a tactical map, triage active incidents, calculate DEFCON threat posture in real time, and enforce role-based operator privileges.

---

## 2. Tech Stack & Packages (`package.json`)

| Category | Package / Tool | Version | Role in Project |
|---|---|---|---|
| **UI Framework** | `react`, `react-dom` | `^19.2.8` | Component rendering & hooks |
| **Language** | `typescript` | `~6.0.2` | Static typing across components, services, and state |
| **Build Tool** | `vite`, `@vitejs/plugin-react` | `^8.3.0` / `^6.1.1` | Fast dev server (HMR) & production bundling |
| **Styling** | `tailwindcss`, `@tailwindcss/vite` | `^4.3.3` | Utility-first CSS (Tailwind v4 CSS-first setup) |
| **Typography** | `@fontsource/inter` | `^5.3.0` | Self-hosted Inter font (weights `300`–`900`) |
| **Icons** | `lucide-react` | `^1.52.0` | UI icons (custom SVG also used for `ProfileAvatarIcon` and tactical map) |
| **Utilities** | `clsx`, `tailwind-merge` | `^2.1.1` / `^3.7.0` | Class name utilities |
| **Linter** | `oxlint` | `^1.81.0` | Fast linting |

---

## 3. Folder & File Structure

```text
frontend_member_1/command-center/
├── index.html                        # HTML shell (title + Google Fonts Inter fallback)
├── package.json                      # Dependencies & scripts (dev, build, lint, preview)
├── vite.config.ts                    # Vite config with React & Tailwind CSS v4 plugins
└── src/
    ├── main.tsx                      # Entry point: imports Inter weights, index.css, mounts <App />
    ├── App.tsx                       # Root provider tree: AuthProvider -> CommandCenterProvider -> AppShell
    ├── index.css                     # Tailwind v4 @import, @theme Inter config, radar-ping keyframes
    ├── types/
    │   ├── auth.ts                   # UserRole, UserSession, and getRolePrivileges() RBAC rules
    │   ├── camera.ts                 # CameraCardData & StreamStatus types
    │   ├── incident.ts               # IncidentCardData, ThreatSummaryData, severity & status types
    │   └── websocket.ts              # WebSocketMessage, WSConnectionState, SystemHealthData
    ├── fixtures/
    │   ├── mockCameras.json          # Fallback camera feeds (CAM-01..04 + extra cameras)
    │   ├── mockIncidents.json        # Fallback incidents (e.g., EVT-1042, EVT-1041, EVT-1040)
    │   └── mockEvents.json           # Initial timeline event history
    ├── services/
    │   ├── api.ts                    # REST client with automatic mock fixture fallback
    │   └── websocket.ts              # WebSocket client with automatic MOCK_STREAM simulator
    ├── context/
    │   ├── AuthContext.tsx           # Operator login, logout, role switching, localStorage persistence
    │   └── CommandCenterContext.tsx  # Central live state: cameras, incidents, toasts (max 3), DEFCON score
    └── components/
        ├── AppShell.tsx              # Main layout: collapsible sidebar, header, view router, footer, modals
        ├── CameraGrid.tsx            # 2x2 dashboard monitor grid & full camera management matrix
        ├── CameraCard.tsx            # Individual floating camera card
        ├── MapPanel.tsx              # Compact SVG street map & full tactical GIS radar view
        ├── IncidentTable.tsx         # "Active Incidents (Live)" floating table on main dashboard
        ├── IncidentPanel.tsx         # Full incident queue view
        ├── IncidentCard.tsx          # Detailed incident card with RBAC-gated Acknowledge action
        ├── ThreatSummary.tsx         # 5 floating KPI cards (DEFCON posture, avg score bar, alerts, tracks)
        ├── AlertToast.tsx            # Bottom-right floating alert notifications (capped at 3)
        ├── UserMenu.tsx              # Circular profile icon + popover with designation & privileges
        ├── LoginModal.tsx            # Operator login & RBAC role selection modal
        ├── CurrentTime.tsx           # Live 1-second local + UTC clock
        ├── EventTimeline.tsx         # Chronological system event log
        ├── EvidenceModal.tsx         # Modal preview for incident evidence
        └── SystemHealth.tsx          # System telemetry & diagnostics modal
```

---

## 4. How the Application Boots & Connects Everything

### Step 1: Entry & Styling (`index.html`, `src/main.tsx`, `src/index.css`)
1. `index.html` defines the `<div id="root"></div>` mount point and `<title>DRISHTI Command Center</title>`.
2. `src/main.tsx` imports `@fontsource/inter` weights `300` through `900`, loads `src/index.css`, and mounts `<App />`.
3. `src/index.css` loads Tailwind CSS v4 (`@import "tailwindcss";`), sets `--font-sans` and `--default-font-family` to `'Inter'` inside `@theme`, applies a light white/grey background (`#f8fafc`) and dark slate text (`#0f172a`), and defines `.radar-ping` CSS animations.

### Step 2: Global State Providers (`src/App.tsx`)
`<App />` nests two React Context providers around `<AppShell />`:
1. **`AuthProvider` (`src/context/AuthContext.tsx`):**
   - Stores the current `UserSession` (`user_id`, `username`, `display_name`, `role`, `token`, `session_expires_at`).
   - Persists sessions in `localStorage` under `drishti_user_session` and `drishti_jwt_token`.
   - Defaults to a mock operator session (`operator.sharma` / `Rajesh Sharma`, role `OPERATOR`) when no saved session exists.
   - Exposes `login(role, username)`, `logout()`, and `switchRole(role)`.
2. **`CommandCenterProvider` (`src/context/CommandCenterContext.tsx`):**
   - Fetches initial cameras and incidents from `apiService`.
   - Subscribes to `wsService` for live `camera.status`, `event.created`, and `incident.created` messages.
   - Enforces a **maximum of 3 alert toasts** at once (`[newAlert, ...prev].slice(0, 3)`), dropping the oldest alert automatically.
   - Dynamically computes `threatSummary` with `useMemo`:
     - `average_threat_score` across all incidents
     - `critical_alerts_count` and `high_alerts_count`
     - `active_tracks` summed across cameras
     - `threat_level` (`DEFCON-1 (Critical Breach)` down to `DEFCON-4 (Normal)`).

---

## 5. How Backend Connectivity & Offline Simulation Work

The app is built to work **both** with a live backend and completely standalone for demos/development:

1. **REST API Fallback (`src/services/api.ts`):**
   - Targets `VITE_API_BASE_URL` (defaults to `http://localhost:8000`) and attaches `Authorization: Bearer <token>` from `localStorage`.
   - Endpoints: `/api/v1/cameras`, `/api/v1/incidents`, `/api/v1/events/{eventId}/acknowledge`, `/api/v1/incidents/{incidentId}/status`, `/api/v1/health`.
   - If the backend is unreachable or returns an error, `catch` blocks seamlessly return validated JSON fixtures (`mockCameras.json`, `mockIncidents.json`) or mock health telemetry.

2. **WebSocket Live Stream + Mock Simulator (`src/services/websocket.ts`):**
   - `CommandCenterWebSocket` connects to `VITE_WS_BASE_URL` (defaults to `ws://localhost:8000/ws/events`).
   - If the WebSocket server is unavailable, it automatically transitions to `MOCK_STREAM` mode:
     - Every **4.5 seconds** (`4500ms`), it emits simulated `camera.status` (updating FPS and `active_track_count`) or `event.created` (e.g., `loitering` events with threat scores `50–94`, triggering `AlertToast` notifications for high/critical severity).
     - Every **10 seconds** (`10000ms`), it attempts to reconnect to the real WebSocket server unless manual mock mode is enabled.

---

## 6. UI Layout & Key Design Features

### White & Grey Floating Card Design
- Overall surface uses a light grey canvas (`bg-slate-100`), light slate left sidebar (`bg-slate-200/90`), and crisp white header/footer (`bg-white/95`).
- All dashboard modules (`CameraGrid` cards, `MapPanel`, `IncidentTable`, `ThreatSummary` cards, `CameraCard`, `IncidentCard`) use elevated shadows (`shadow-[0_10px_30px_-5px_rgba(0,0,0,0.06)...]`), rounded corners (`rounded-xl` / `rounded-2xl`), and hover lift transitions (`hover:-translate-y-0.5` / `hover:-translate-y-1`).

### Collapsible Navigation Sidebar (`src/components/AppShell.tsx`)
- Left sidebar lists 8 views: **Live Cameras**, **Map View**, **Active Incidents**, **Threat Overview**, **System Status**, **Camera Management**, **Reports**, and **Settings**.
- Clicking the **DRISHTI** logo/icon collapses the sidebar (`isSidebarOpen` state) with a smooth `duration-300` transition so the camera grid and map expand across the full screen.
- When collapsed, a **DRISHTI** restore button appears in the top-left of the header bar.

### Main Dashboard View (`activeView === 'cameras'`)
- **Top Left (7 columns):** 2×2 `CameraGrid` (`is2x2Mode={true}`) showing `CAM-01`–`CAM-04` with live pulse overlays and `onError` image fallback.
- **Top Right (5 columns):** Compact `MapPanel` (`isCompactMap={true}`) rendering a custom SVG architectural street map with camera pins.
- **Bottom:** `IncidentTable` displaying **Active Incidents (Live)** (`ID`, `Type`, `Camera`, `Time`, `Threat Score`, `Status`).
- **Right Side Bar:** `Threat Telemetry` panel rendering `ThreatSummary` (5 vertical floating KPI cards: *System Posture*, *Avg Threat Score* with progress bar, *Critical Alerts*, *High Alerts*, and *Active Tracks*).
- **Bottom Footer:** Full-width tactical status bar showing `DEFENSE GRID: OPERATIONAL`, `SECURITY: RESTRICTED // LEVEL-4`, latency (`24ms`), global FPS (`29.4`), uptime (`99.98%`), and version (`v1.0.4`).

---

## 7. Role-Based Access Control (RBAC) & Profile Popover

Defined in `src/types/auth.ts` (`getRolePrivileges`) and rendered in `src/components/UserMenu.tsx`:

- **Profile Icon:** Top-right header displays a clean circular silhouette SVG (`ProfileAvatarIcon`) without inline username or exit clutter.
- **On Click:** Opens a popover displaying:
  - Operator display name & `@username`
  - **Designation** & **Clearance Level**
  - **Access Privileges** list showing granted (`GRANT`) vs locked capabilities
  - Quick role switcher (for testing different designations) and **Sign Out Operator** button.

| Role | Designation | Clearance Level | Key Privileges |
|---|---|---|---|
| `ADMIN` | Command Center Administrator | `LEVEL-4 TOP SECRET (ROOT)` | All 6 privileges (PTZ control, incident dispatch, DEFCON override, system config, forensic export, RBAC mgmt) |
| `OPERATOR` | Tactical Surveillance Operator | `LEVEL-3 RESTRICTED (TACTICAL)` | 4/6 (PTZ control, incident dispatch, forensic export, high-FPS RTSP; no DEFCON override or system config) |
| `ANALYST` | Senior Threat Intelligence Analyst | `LEVEL-2 CONFIDENTIAL (ANALYTICS)` | 3/6 (forensic export, AI anomaly telemetry, high-FPS RTSP; read-only, no PTZ or dispatch) |
| `VIEWER` | Surveillance Observer / Field Agent | `LEVEL-1 PUBLIC SAFETY (READ-ONLY)` | 2/6 (watermarked public CCTV overview & public incident advisory read only) |

Additionally, `IncidentCard.tsx` checks `user?.role === 'ADMIN' || user?.role === 'OPERATOR'` before allowing an operator to acknowledge an incident.

---

## 8. How to Run & Build Locally

From `frontend_member_1/command-center`:

```bash
# Install dependencies
npm install

# Start development server
npm run dev -- --host 127.0.0.1 --port 5173

# Type-check and build for production
npm run build

# Run linter
npm run lint
```
