# CoRide (RideTogether) — Smart Ride Sharing, Women Safety & Car Rental Platform

A full-stack **Node.js + Express.js + React.js + SQL** web application tailored for **Mumbai** (featuring **Borivali & Kandivali** corridors, wider Western/Central/South Mumbai hubs, **Smart Route Matching**, **Distance-Proportional Fair Splitting**, **Women Safety & SOS**, and **Car Rentals**).

---

## Project Folder Structure

```text
CoRide/
├── .env.example                 # Environment variables template
├── package.json                 # Scripts & dependencies
├── vite.config.js               # Vite React bundler & API proxy
├── index.html                   # HTML5 entry
├── README.md                    # Setup, testing & deployment guide
├── backend/
│   ├── server.js                # Express REST API, RBAC, rate limiter & transactions
│   ├── db.js                    # SQLite (node:sqlite) connection, migrations & crypto auth
│   ├── schema.sql               # SQLite relational schema (20 tables + indexes)
│   ├── schema.mysql.sql         # Normalized MySQL 8.0+ compatible DDL schema
│   ├── data/
│   │   ├── seed.js              # Mumbai, Borivali & Kandivali realistic dataset
│   │   └── coride.db            # Auto-generated SQLite database file
│   └── engines/
│       ├── matchingEngine.js    # Haversine + bearing vector + overlap + detour engine
│       └── fareEngine.js        # Traffic multiplier, proportional split, CO2 & rental quotes
├── src/
│   ├── main.jsx                 # React mount
│   ├── App.jsx                  # Top navigation, role switcher, modals & state
│   ├── api.js                   # Frontend API client with auth & role headers
│   ├── index.css                # Coastal theme & Times New Roman design system
│   └── components/
│       ├── MumbaiMap.jsx        # Leaflet interactive Mumbai/Borivali/Kandivali map
│       ├── PassengerPortal.jsx  # Book Ride, Rent a Car, Women Safety, Wallet & Trips
│       ├── DriverPortal.jsx     # Driver status, pools, vehicle health, earnings graph
│       ├── AdminPortal.jsx      # KPIs, demand curve, donut chart, KYC & SOS monitor
│       ├── VisualWidgets.jsx    # Car vector graphics, Safety shield & SVG charts
│       ├── LocationPermissionModal.jsx
│       ├── AuthModal.jsx
│       └── PaymentGatewayModal.jsx
├── tests/
│   └── matching.test.js         # Automated Smart Matching, Transaction & RBAC test suite
└── docs/
    ├── MCA_PROJECT_REPORT.md    # ER, DFD Level 0/1, Activity, Sequence & Use Case diagrams
    └── API_DOCS.md              # Full REST API & demo credentials guide
```

---

## Quick Start (Zero Extra Database Software Needed)

Node.js v22+ includes built-in SQLite (`node:sqlite`), so the app runs out of the box:

```bash
npm install
npm run build
npm start
```

Open **`http://localhost:4000`** in your browser.

---

## Run Automated Tests

```bash
npm test
```

Tests all mandatory Smart Ride Matching cases (same route, overlapping route, incompatible opposite route rejection, full pool rejection, private fallback suggestion, duplicate booking prevention, concurrent last-seat race condition), cancellation + refund, auth, password reset, RBAC `403` enforcement, and SOS dispatch.

---

## Optional: MySQL Setup (Using `backend/schema.mysql.sql`)

If migrating from the built-in SQLite database to an external MySQL 8+ server:
```bash
mysql -u root -p < backend/schema.mysql.sql
```
And configure `.env` from `.env.example`.

---

## Demo Accounts (Password: `coride123`)
- **Passenger (Female):** `riya.sharma@coride.in`
- **Passenger (Male):** `aarav.patel@coride.in`
- **Driver Partner:** `sunita.driver@coride.in`
- **Admin:** `admin@coride.in`
