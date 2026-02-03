# 🚨 Intrusion Detection System (IDS) with Machine Learning

An end-to-end Intrusion Detection System that captures live network traffic, aggregates packets into flows, and uses trained ML models to classify potential attacks. The system combines a React/Vite dashboard, a Node.js API for authentication, and a Python/Flask-SocketIO service that performs flow feature extraction and inference.

---

## 📌 High-Level Architecture

```mermaid
graph TD
    A[Packet capture (Scapy)] --> B[Flow/feature extraction (Flow, PacketInfo, FlowFeature)]
    B --> C[ML models (RandomForest + Autoencoder)]
    C --> D[Flask-SocketIO service]
    D -->|WebSocket events| E[React dashboard]
    D -->|REST /api/flow-detail| E
    F[Express API (auth + MongoDB)] --> E
    F --> G[MongoDB users]
```

**Service topology:**
- **React dashboard** (Vite) renders charts, flow tables, and detail views.
- **Node.js/Express** handles authentication (`/api/au`) and connects to MongoDB.
- **Python ML service** runs on Flask-SocketIO, sniffs traffic, classifies flows, and streams results to the UI.

---

## 🧭 Project Structure

```
.
├── client/                 # React (Vite) frontend
│   ├── src/
│   │   ├── components/     # UI pages + charts + detail views
│   │   ├── context/        # AuthContext for client-side auth state
│   │   └── services/       # API calls to backend auth
├── server/
│   ├── logic/              # Python feature extraction + ML inference
│   ├── ML/                 # Trained model artifacts + preprocessors
│   ├── middlewares/        # JWT middleware + auth routes
│   ├── models/             # Mongoose User model
│   └── server.js           # Express entrypoint (spawns Python service)
└── README.md               # Project documentation
```

---

## 🔄 End-to-End Workflow (Live Traffic)

1. **Packet capture**: `scapy.sniff` captures packets.
2. **Flow aggregation**: packets are grouped into bidirectional flows, and flow stats are computed (IATs, packet lengths, flags, etc.).
3. **Feature vector assembly**: a 39-feature vector is built for classification, while metadata is appended for display.
4. **ML inference**:
   - RandomForest classifier predicts the class and probability.
   - Autoencoder computes reconstruction error for explanatory plots.
   - LIME explainer builds per-flow explanations.
5. **WebSocket broadcast**: Flask-SocketIO emits `newresult` events with classification and risk level.
6. **UI rendering**: React listens to socket events, updates charts, and renders a rolling table of the latest flows.

---

## 🧾 Detail View Workflow

- Clicking **Detail** in the live table routes to `/flow-detail/:flowId`.
- The page calls `/api/flow-detail?flow_id=...` to retrieve:
  - Full flow feature record.
  - LIME explanation probabilities.
  - Autoencoder reconstruction error ranking.
  - Risk score.
- The UI renders Plotly charts and a feature-value table.

---

## 🔐 Authentication Flow

- **Register**: client calls `POST /api/au/register`.
- **Login**: client calls `POST /api/au/login` and stores the JWT token.
- **Protected routes**: the React router checks `AuthContext` and redirects unauthenticated users to `/login`.
- **JWT verification**: server middleware validates `Authorization` header for protected user endpoints.

---

## 🤖 ML Artifacts and Feature Processing

- **RandomForest model**: the Python service loads a classifier from `./ML/model.pkl` (expected model artifact path used in code).
- **Autoencoder**: `server/ML/autoencoder_39ft.hdf5` with preprocessing pipeline.
- **LIME explainer**: `server/ML/explainer` for local explanations.
- **Feature engineering**: `Flow.py`, `FlowFeature.py`, and `PacketInfo.py` build time-based and packet-level statistics.

---

## 🧱 Local Development

### Prerequisites
- Node.js (for React + Express)
- Python (for Flask-SocketIO + ML dependencies)
- MongoDB (for auth persistence)

### Install
```bash
# frontend
cd client
npm install

# backend
cd ../server
npm install
```

### Environment Variables
Create `server/.env` with:
```
MONGO_URI=mongodb://localhost:27017/ids
PORT=5000
```
The Express server reads `MONGO_URI` and binds to `PORT`.

### Run (3 terminals)
```bash
# 1) Python ML service (SocketIO + sniffing)
cd server
python logic/main.py

# 2) Node API (spawns Python if using server.js)
cd server
npm run dev

# 3) React UI
cd client
npm run dev
```

> **Note:** `server/server.js` will spawn `logic/main.py` automatically. If you start Python manually, avoid double-starting.

---

## 🔌 Ports & Endpoints

| Service | Port | Purpose |
| --- | --- | --- |
| React dev server | `5173` (default) | Dashboard UI |
| Express API | `5000` | Auth endpoints (`/api/au`) |
| Flask-SocketIO | `3000` | Flow classification + WebSocket events |

**Key endpoints:**
- `POST /api/au/register` → create user.
- `POST /api/au/login` → login + JWT.
- `GET /api/flow-detail?flow_id=` → flow explainability data.

---

## 📊 UI Pages (React)

- **Home**: landing page with summary content.
- **Live Traffic**: real-time chart + table fed by WebSockets.
- **Detail View**: explainability and feature inspection for a flow.
- **Auth**: login and signup pages.

---

## ✅ Known Gaps / TODOs (from code)

- The **Model** page is a placeholder (`Coming Soon`).
- No automated tests are currently defined in the repo.

---

## 📚 Dataset

The project is designed around the CICIDS 2018 dataset; models are already trained and stored under `server/ML/`.

---

## 📝 License

Not specified in the repository.
