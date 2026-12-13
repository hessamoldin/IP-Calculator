
# 🌐 IP Calculator (MVP)

A local web-based IP calculator built with **FastAPI**, **Next.js**, and **SQLite**.

## 📸 Screenshot

<p align="center">
  <img src="IP-Calc.png" alt="IP Calculator Screenshot" width="900">
</p>

## 🛠️ Tech Stack

- **Backend:** FastAPI (Python `ipaddress`)
- **Frontend:** Next.js (App Router, TypeScript)
- **Database:** SQLite (calculation history)
- **Deployment:** Docker Compose

## 🚀 Quick Start

### 1. Clone the Repository (Recommended)

```bash
git clone https://github.com/hessamoldin/IP-Calculator.git
cd IP-Calculator
```

### Or Download the ZIP Archive

```bash
wget https://github.com/hessamoldin/IP-Calculator/archive/refs/heads/main.zip
unzip main.zip
cd IP-Calculator-main
```

### 2. Run with Docker Compose

**Requirements:** Docker Engine and Docker Compose.

```bash
docker compose up -d --build
```

### 3. Access the Application

- **App:** http://localhost:3000
- **API Documentation (Swagger):** http://localhost:8000/docs

For remote servers, replace `localhost` with your server's IP address.

### 4. Stop the Application

```bash
docker compose down
```

## 🧪 Run Tests

```bash
docker compose run --rm backend pytest -q
```

## 💻 Development without Docker

### Backend

```bash
cd backend

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

Backend runs at: `http://localhost:8000`

### Frontend

Open a separate terminal:

```bash
cd frontend

npm install
npm run dev
```

Frontend runs at: `http://localhost:3000`

The frontend proxies `/api` requests to the backend at port `8000`.

## 📥 Supported Input Formats

- IPv4 CIDR: `172.16.2.12/24`
- IPv4 address and subnet mask: `172.16.0.0 255.128.0.0`
- IPv6 CIDR: `2001:db8::1/64`
