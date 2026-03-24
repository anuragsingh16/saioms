# SAIOMS — Smart Animal Identification and Ownership Management System

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/frontend-React%2018-61DAFB.svg)
![Node.js](https://img.shields.io/badge/backend-Node.js-339933.svg)
![Python](https://img.shields.io/badge/ml-FastAPI%20%7C%20PyTorch-3776AB.svg)
![MongoDB](https://img.shields.io/badge/database-MongoDB-47A248.svg)

## 📖 Abstract & Introduction

The **Smart Animal Identification and Ownership Management System (SAIOMS)** is a modern, microservice-based web application tailored to revolutionize livestock management. It bridges the technological gap in rural and semi-urban areas by digitizing the entire lifecycle of animal ownership.

SAIOMS provides a secure, reliable, and accessible platform for tracking animal ownership, maintaining health records, and streamlining ownership transfers. It empowers farmers, veterinarians, and animal owners with critical tools optimized for both desktop and mobile devices.

## ✨ Key Features

- **Animal Registration & Profiles:** Register animals with detailed metadata (age, breed, weight, vaccination history).
- **Secure QR Code Generation & Scanning:** AES-256 encrypted QR codes for physical tagging and instant profile retrieval via an optimized camera scanner.
- **AI-Powered Breed Identification:** PyTorch-powered Convolutional Neural Network (CNN) ensemble classifying 25 distinct breeds.
- **Secure Ownership Transfer:** Cryptographically secure workflow for transferring ownership between registered accounts.
- **Health & Vaccination Alerts:** Detailed health records with seasonal/species-specific vaccination alerts.
- **Localization (Hindi & English):** Seamlessly toggle the entire UI between English and Hindi, designed explicitly for the Indian demographic.
- **Dark/Light Mode:** Fully responsive UI/UX with seamless theme toggles.
- **Geographic Tagging:** Map-based location pinning for farms and animals.
- **"Nearby Help" (Gemini AI):** Smart contextual search for nearby veterinarians, feed suppliers, and farming services.
- **Real-time User Chat:** Built-in chat service allowing text and image sharing between users.

---

## 🏗️ Technical Architecture

The application operates on a **Microservices Architecture** using Docker for seamless orchestration.

```mermaid
graph TD
    User([User / Browser])
    
    subgraph Frontend [Frontend Microservice]
        React[React + Vite UI port: 5173]
    end
    
    subgraph Backend [Backend Microservice]
        Node[Node.js + Express API port: 5000]
    end
    
    subgraph ML_Service [Machine Learning Microservice]
        FastAPI[Python FastAPI port: 8001]
        PyTorch[(PyTorch CNN Ensemble)]
        AES[AES-256 Crypto Module]
    end
    
    subgraph Database [Data Storage]
        Mongo[(MongoDB port: 27017)]
    end
    
    User <-->|HTTP/REST| React
    React <-->|API Calls| Node
    Node <-->|Proxy ML tasks| FastAPI
    FastAPI <-->|Load weights| PyTorch
    FastAPI <-->|QR Payload| AES
    Node <-->|CRUD + Auth| Mongo
```

---

## ⚙️ Core Workflows

### 1. Animal Registration & QR Generation Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (React)
    participant B as Backend (Node.js)
    participant M as ML Service (FastAPI)
    participant DB as MongoDB

    U->>F: Submit Animal Details
    F->>B: POST /api/animals/register
    B->>DB: Save Animal record
    DB-->>B: Return new Animal ID
    B->>M: POST /api/qr/generate (Animal ID)
    M-->>B: Return AES-256 Encrypted QR Image
    B-->>F: Registration Success + QR PNG
    F-->>U: Display Animal Profile & QR Code
```

### 2. AI-Powered Breed Identification Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (React)
    participant B as Backend (Node.js)
    participant M as ML Service (PyTorch)

    U->>F: Upload Animal Image
    F->>B: POST /api/breed/detect (FormData)
    B->>M: Proxy Image to ML Service
    M->>M: Preprocess Image (Resize, Normalize)
    M->>M: Run CNN Ensemble Inference
    M-->>B: Top-3 Breed Predictions + Confidences
    B-->>F: JSON Results
    F-->>U: Display Identified Breeds
```

### 3. Secure Ownership Transfer Flow

```mermaid
sequenceDiagram
    participant Seller
    participant B as Backend API
    participant DB as MongoDB
    participant Buyer

    Seller->>B: Request Transfer (Animal ID, Buyer Email)
    B->>DB: Verify Ownership & Buyer Info
    DB-->>B: Validation Success
    B->>DB: Update Animal Owner ID
    B->>DB: Append to Transfer History Log
    B-->>Seller: Transfer Success Notification
    B-->>Buyer: New Animal in Dashboard
```

---

## 💻 Technologies Used

| Layer | Stack | Description |
|---|---|---|
| **Frontend** | React 18, Vite, React Router v6, Tailwind CSS / Custom CSS | The UI/UX, fast camera scanning (jsQR), and responsive design. |
| **Backend Core** | Node.js, Express.js, JWT, BcryptJS, Multer | API Gateway, Authentication workflows, CRUD operations, File storage. |
| **Database** | MongoDB & Mongoose ORM | NoSQL persistence for Users, Animals, Health Logs, Chat Messages. |
| **ML Microservice**| Python 3.10+, FastAPI, PyTorch, Scikit-learn, Cryptography | High-performance inference server, CNN ensembles, AES-256 for secure data. |
| **Other Integrations** | Google Gemini API | Powers the intelligent "Nearby Help" features. |
| **DevOps** | Docker, Docker Compose, Nginx | Containerization and networking environments for easy deployment. |

---

## 📁 Project Structure

```text
capstone/
├── docker-compose.yml          # Global Docker services orchestrator
├── backend/                    # Core API Gateway
│   ├── src/models/             # Mongoose DB Schemas
│   ├── src/routes/             # Express API Endpoints
│   └── Dockerfile              # Backend container build script
├── frontend/                   # Client-side SPA
│   ├── src/components/         # Reusable UI widgets
│   ├── src/pages/              # Main App Views (Dashboard, Chat, etc.)
│   └── Dockerfile              # Frontend container build script
└── ml-service/                 # High-performance ML API
    ├── models/                 # PyTorch model weights & schemas
    ├── routers/                # FastAPI Endpoints (breed, qr)
    ├── services/               # Cryptography and PyTorch loading logic
    └── Dockerfile              # ML container build script
```

---

## 🚀 Setup & Execution 

### Option A: Docker Deployment (Recommended)

To deploy the entire multi-container architecture seamlessly:

1. Ensure **Docker Desktop** or Docker Engine is running on your machine.
2. Clone the repository to your local system.
3. Configure the environment variables by copying `.env.example` to `.env` in all three directories (`frontend/`, `backend/`, and `ml-service/`).
4. Execute Docker Compose from the root directory:

```bash
# Build and spin up the complete infrastructure
docker-compose up --build
```

**Access Points:**
- **Frontend App:** `http://localhost:80` (or `http://localhost`)
- **Backend API:** `http://localhost:5000`
- **ML Service Docs:** `http://localhost:8001/docs` (Swagger UI)

### Option B: Local Bare-Metal Setup (Development)

**1. MongoDB Server**
Ensure MongoDB is running locally on port 27017:
```bash
mongod --dbpath /data/db
```

**2. Start ML Microservice**
```bash
cd ml-service
python -m venv .venv
# Activate environment:
# Windows: .venv\Scripts\activate
# Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8001
```

**3. Start Backend Node.js API**
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

**4. Start Frontend React App**
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

---

## 🔌 API Reference Highlights

### Backend (`localhost:5000`)
- `POST /api/animals/register` - Create new animal
- `GET /api/animals/:id` - Fetch single animal profile
- `POST /api/animals/transfer` - Request ownership transfer
- `POST /api/breed/detect` - Proxy image to ML for inference

### ML Service (`localhost:8001`)
- `POST /api/breed/detect` - Upload image stream for inference
- `POST /api/qr/generate` - Generate AES-encrypted Fernet QR payload
- `POST /api/qr/decode` - Validate & decode proprietary QR payloads

---
*Developed as a comprehensive solution for intelligent livestock tracking and modern agrarian empowerment.*
