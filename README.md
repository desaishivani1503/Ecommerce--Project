# SHOPEZ Stock Trading 📈

A full-stack **stock market and trading platform** built with **React, Node.js, Express, and MongoDB**. SHOPEZ Stock Trading provides users with a simulated Indian equity-market experience where they can browse stocks, view market information, manage portfolios, execute trades, and review transaction history.
The application follows a modern client-server architecture with a React/Vite frontend and a RESTful Express backend. It includes authentication, role-based access control, stock-price polling, portfolio management, transaction processing, administrative features, API security, rate limiting, and automated testing.


# 🚀 Overview

**SHOPEZ Stock Trading** is a full-stack web application designed to simulate an online stock-market trading environment.

The system allows users to:

* Create an account
* Log in securely
* Browse available stocks
* View stock details and price information
* Monitor market data
* Buy and sell stocks
* Maintain an investment portfolio
* View transaction history
* Access portfolio-related information
* Use an administrator dashboard for management operations

The backend exposes REST APIs under `/api`, while the React frontend communicates with these APIs using Axios.

The backend also contains a price-polling service that can retrieve external stock information through a configured provider such as Finnhub, while supporting mock/fallback data when an external provider is not configured.

---

# ✨ Key Features

## 👤 User Features

* User registration
* User login
* JWT-based authentication
* Protected user pages
* Portfolio management
* Stock browsing
* Stock details
* Buy/sell trading operations
* Transaction history
* Market overview
* Responsive user interface

## 📊 Stock Market Features

* Stock listing
* Stock details
* Stock price information
* Market overview
* Price history/chart visualization
* Periodic price polling
* External stock data provider integration
* Mock/fallback stock data support

## 💼 Portfolio Features

* View owned stocks
* Track holdings
* Monitor portfolio information
* Track transactions
* Manage investment positions

## 🔄 Trading Features

* Buy stocks
* Sell stocks
* Record transactions
* Update portfolio holdings
* Trading availability control

## 🛠️ Admin Features

* Dedicated administrator dashboard
* Admin-only protected route
* Administrative stock/trading management capabilities
* Role-based authorization

## 🔐 Security Features

The backend includes several security mechanisms:

* JWT authentication
* Password hashing using `bcryptjs`
* Helmet security headers
* CORS configuration
* API rate limiting
* Authentication-specific rate limiting
* Request validation
* Centralized error handling
* Environment-variable based configuration

---

# 🧰 Technology Stack

## Frontend

| Technology       | Purpose                       |
| ---------------- | ----------------------------- |
| React 18         | UI development                |
| Vite             | Frontend build tool           |
| React Router DOM | Client-side routing           |
| Axios            | API communication             |
| Bootstrap        | UI styling                    |
| Bootstrap Icons  | Icons                         |
| Lucide React     | UI icons                      |
| Recharts         | Charts and data visualization |
| JavaScript / JSX | Application development       |

The frontend dependencies and Vite configuration are defined inside the `client` directory. ([GitHub][2])

## Backend

| Technology         | Purpose                   |
| ------------------ | ------------------------- |
| Node.js            | Server runtime            |
| Express.js         | REST API framework        |
| MongoDB            | Database                  |
| Mongoose           | MongoDB ODM               |
| JWT                | Authentication            |
| bcryptjs           | Password hashing          |
| Helmet             | HTTP security             |
| CORS               | Cross-origin requests     |
| Morgan             | HTTP logging              |
| Express Rate Limit | API protection            |
| Express Validator  | Input validation          |
| dotenv             | Environment configuration |
| node-fetch         | External API requests     |

The backend package configuration identifies the project as a **Stock trading platform REST API** and includes these dependencies. ([GitHub][3])

## Testing

* Jest
* Supertest

---

# 🏗️ System Architecture

```text
                         ┌──────────────────────┐
                         │       User           │
                         │   Web Browser        │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   React Frontend     │
                         │      + Vite          │
                         └──────────┬───────────┘
                                    │
                              Axios / REST
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Express Backend    │
                         │      REST API        │
                         └──────────┬───────────┘
                                    │
               ┌────────────────────┼────────────────────┐
               │                    │                    │
               ▼                    ▼                    ▼
        ┌─────────────┐      ┌─────────────┐     ┌──────────────┐
        │    Auth     │      │   Trading   │     │    Admin     │
        │   Routes    │      │   Routes    │     │    Routes    │
        └─────────────┘      └─────────────┘     └──────────────┘
               │                    │                    │
               └────────────────────┼────────────────────┘
                                    ▼
                         ┌──────────────────────┐
                         │      Mongoose        │
                         │       Models         │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │       MongoDB        │
                         └──────────────────────┘

                                    ▲
                                    │
                         ┌──────────────────────┐
                         │   Price Poller       │
                         │ External Stock API   │
                         └──────────────────────┘
```

---

# 📁 Project Structure

```text
Ecommerce--Project/
│
├── client/
│   ├── public/
│   │
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── Loading.jsx
│   │   │   ├── MarketTable.jsx
│   │   │   ├── PriceChart.jsx
│   │   │   ├── ProtectedLink.jsx
│   │   │   ├── StatCard.jsx
│   │   │   └── TradePanel.jsx
│   │   │
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   └── ToastContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Admin.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Markets.jsx
│   │   │   ├── NotFound.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── StockDetails.jsx
│   │   │   └── Transactions.jsx
│   │   │
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   │   ├── adminController.js
│   │   ├── authController.js
│   │   ├── stockController.js
│   │   └── tradeController.js
│   │
│   ├── middleware/
│   ├── models/
│   │   ├── Portfolio.js
│   │   ├── Stock.js
│   │   ├── Transaction.js
│   │   └── User.js
│   │
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── authRoutes.js
│   │   ├── stockRoutes.js
│   │   └── tradeRoutes.js
│   │
│   ├── services/
│   │   └── pricePoller.js
│   │
│   ├── tests/
│   ├── utils/
│   ├── .env.example
│   ├── app.js
│   ├── jest.config.js
│   ├── package.json
│   ├── seed.js
│   └── server.js
│
├── docker-compose.yml
├── package.json
├── package-lock.json
└── .gitignore
```

The repository is organized into separate `client` and `server` applications, with the backend following a controller/model/route/service structure. ([GitHub][4])

---


# ▶️ Running the Project

## Start Both Frontend and Backend

From the root directory:

```bash
npm run dev
```

This starts:

```text
Backend → server
Frontend → client
```

The root development script uses `concurrently` to run both applications. ([GitHub][11])

---

## Start Backend Separately

```bash
cd server
npm run dev
```

The backend uses:

```text
http://localhost:5000
```

by default.

---

## Start Frontend Separately

```bash
cd client
npm run dev
```

Vite will provide the frontend development URL.

---

# 🌱 Database Setup

Make sure MongoDB is running.

Default development configuration:

```text
mongodb://127.0.0.1:27017/stocktrade
```

The repository also includes a seed script.

Run:

```bash
npm run seed
```

or:

```bash
cd server
npm run seed
```

The root project forwards the seed command to the backend. ([GitHub][11])

---
# 🧪 Testing

The backend uses **Jest** and **Supertest**.

Run tests from the root:

```bash
npm test
```

or:

```bash
cd server
npm test
```

The backend package defines:

```bash
jest --runInBand
```

for the test command. ([GitHub][3])

---

# 🖥️ Frontend Routes

The React application currently defines the following routes:

| Route             | Access    | Description             |
| ----------------- | --------- | ----------------------- |
| `/`               | Public    | Home page               |
| `/markets`        | Public    | Market overview         |
| `/stocks/:symbol` | Public    | Stock details           |
| `/login`          | Public    | User login              |
| `/register`       | Public    | User registration       |
| `/portfolio`      | Protected | User portfolio          |
| `/transactions`   | Protected | Transaction history     |
| `/admin`          | Admin     | Administrator dashboard |
| `*`               | Public    | 404 page                |

The routes are configured in `App.jsx`, with lazy loading and protected-route logic. ([GitHub][1])

---



