# Agri-Buddy-A-Direct-to-Buyer-Agricultural-Marketplace-with-Government-Mandi-Price-Integration
# Agri Buddy — Full-Stack Agricultural Marketplace

Agri Buddy is a free agricultural marketplace connecting farmers directly with buyers, built with **React + TypeScript + Tailwind CSS** on the frontend and **Node.js + Express.js + MongoDB + Mongoose** on the backend, integrated with India's official **AGMARKNET / data.gov.in** mandi price API.

---

## Project Structure

```text
agri-buddy-fullstack/
├── README.md
├── API_DOCS.md
├── postman_collection.json
├── backend/
│   ├── config/db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/seedSampleData.js
│   ├── services/
│   │   ├── mandiPriceService.js   # Official AGMARKNET / data.gov.in provider + TTL cache
│   │   └── storageService.js      # Local dev image storage (cloud-ready interface)
│   ├── tests/
│   │   ├── api.test.js            # End-to-end HTTP workflow tests
│   │   └── offlineUnitCheck.js    # Offline validator & mandi service unit tests
│   ├── uploads/
│   ├── utils/
│   ├── app.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── public/assets/
    ├── src/
    │   ├── components/
    │   │   ├── FarmerDashboard.tsx
    │   │   └── MarketplaceView.tsx
    │   ├── context/AuthContext.tsx
    │   ├── services/api.ts
    │   ├── types/agriBuddy.ts
    │   ├── agri_buddy.tsx
    │   └── main.tsx
    ├── .env.example
    └── package.json
```

---

## Prerequisites

- **Node.js** v18+ and **npm** v9+
- **MongoDB** (Local Community Server or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)
- **Government of India data.gov.in API Key** (free registration at [https://data.gov.in/](https://data.gov.in/)) for official AGMARKNET mandi prices

---

## 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env` and configure:

- `MONGODB_URI`: Your local MongoDB URI (`mongodb://127.0.0.1:27017/agri_buddy`) or MongoDB Atlas connection string.
- `JWT_SECRET`: A strong random secret string (32+ characters).
- `CLIENT_URL`: Frontend dev URL (`http://localhost:5173`).
- `DATA_GOV_API_KEY`: Your API key from [https://data.gov.in/](https://data.gov.in/) for the official AGMARKNET dataset *"Current Daily Price of Various Commodities from Various Markets (Mandi)"* (resource ID `9ef84268-d588-465a-a308-a864a43d0070`).

### Run Backend

```bash
# Development mode (with nodemon)
npm run dev

# Production mode
npm start
```

The API starts on `http://localhost:5000` (health check: `GET http://localhost:5000/api/health`).

### Optional: Seed Sample Development Data

If you want clearly labelled sample farmers, listings, and an inquiry in your local MongoDB database:

```bash
cd backend
npm run seed
```

Sample accounts created (development only):
- `harish@sample.agribuddy.local` / `SamplePassword123!`
- `savitri@sample.agribuddy.local` / `SamplePassword123!`

---

## 2. Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## 3. Running Automated Tests

```bash
# 1. Offline unit checks (no DB or internet required)
cd backend
npm run verify:offline

# 2. Full end-to-end API workflow tests (requires backend server + MongoDB running)
npm run test:api
```

You can also import `postman_collection.json` into Postman to test every endpoint interactively.

---

## 4. Official AGMARKNET / data.gov.in Configuration

- **Dataset**: *Current Daily Price of Various Commodities from Various Markets (Mandi)* (Ministry of Agriculture & Farmers Welfare / AGMARKNET)
- **Resource ID**: `9ef84268-d588-465a-a308-a864a43d0070`
- **Endpoint**: `https://api.data.gov.in/resource/9ef84268-d588-465a-a308-a864a43d0070`
- **Security**: `DATA_GOV_API_KEY` is stored exclusively in `backend/.env` and never exposed to the React frontend.
- **Caching**: Responses are cached in memory for `MANDI_CACHE_TTL_MINUTES` (default 30 minutes) to reduce upstream calls and respect rate limits.
- **Honest Fallback**: If `DATA_GOV_API_KEY` is omitted or the government API is unreachable, `/api/mandi-prices` returns an explicit HTTP `503`/`502` error and the UI displays an honest unavailable notice rather than fake prices.
