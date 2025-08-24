## 📁 Project Structure

```
Exchange-Final-project/
├── api/              # Backend API service
├── db/               # Database configurations and migrations
├── docker/           # Docker setup and configurations
├── engine/           # Trading engine and order matching
├── frontend/         # React frontend application
├── mm/               # Market maker bot
├── ws/               # WebSocket server
└── README.md         # Project documentation
```

## 🏗️ Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Frontend  │    │     API     │    │   Engine    │
│   (React)   │◄──►│ (Node.js)   │◄──►│ (Matching)  │
└─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │
       │                   │                   │
       ▼                   ▼                   ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  WebSocket  │    │    Redis    │    │ Market Maker│
│   Server    │    │   Database  │    │  (MM Bot)   │
└─────────────┘    └─────────────┘    └─────────────┘
```


![alt text](https://private-user-images.githubusercontent.com/122672735/475675357-620ff826-6744-4c87-8780-7da92497dfef.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTQ1ODQ1NDUsIm5iZiI6MTc1NDU4NDI0NSwicGF0aCI6Ii8xMjI2NzI3MzUvNDc1Njc1MzU3LTYyMGZmODI2LTY3NDQtNGM4Ny04NzgwLTdkYTkyNDk3ZGZlZi5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI1MDgwNyUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNTA4MDdUMTYzMDQ1WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9OTdjMjg1YzA4ZTFjZTkwOTlhNDI1ZWQ2MGNkMTJhYTExMjcxMDgyMmI4YzNlNjBkZDExMThlMDAzNTI1YTkyNiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.f8MZnbv0wavXgbGqDAuQX2sumcwDUZFkaO2nOrbNg6w)

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Docker** and **Docker Compose**
- **Git**

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/chandankr111/Exchange-Final-project.git
   cd Exchange-Final-project
   ```

2. **Install dependencies for all services**
   ```bash
   # Install API dependencies
   cd api
   npm install
   cd ..

   # Install Engine dependencies
   cd engine
   npm install
   cd ..

   # Install Frontend dependencies
   cd frontend
   npm install
   cd ..

   # Install WebSocket dependencies
   cd ws
   npm install
   cd ..

   # Install Market Maker dependencies
   cd mm
   npm install
   cd ..
   ```

## 🚀 Running the Application

Follow these steps in order to start all services:

### Step 1: Start Redis Database
```bash
# Navigate to docker folder and start Redis using Docker Compose
cd docker
docker compose up -d
cd ..
```

### Step 2: Start API Server
```bash
cd api
npm run dev
```
*The API server will start on `http://localhost:3000`*

### Step 3: Start Trading Engine
```bash
cd engine
npm run dev
```

### Step 4: Start Frontend Application
```bash
cd frontend
npm run dev
```
*The frontend will be available at `http://localhost:5173`*

### Step 5: Start WebSocket Server
```bash
cd ws
npm run dev
```
*WebSocket server for real-time communications*

### Step 6: Start Market Maker
```bash
cd mm
npm run dev
```
*Automated market making bot for liquidity*

## 📚 API Documentation

### Order Management

#### Place Order
```http
POST /api/v1/order
```

**Request Body:**
```json
{
  "market": "TATA_INR",
  "price": "300",
  "quantity": "3",
  "side": "buy",
  "userId": "2"
}
```

**Response:**
```json
{
  "orderId": "dj6o0ua1vs4g9fnujfm64",
  "executedQty": 0,
  "fills": []
}
```

#### Cancel Order
```http
DELETE /api/v1/order
```

#### Get Order Book
```http
GET /api/v1/depth?symbol=TATA_INR
```

#### Get User Balances
```http
GET /api/v1/balances
```



## 🔧 Services Overview

### 🔌 API Service
- Handles HTTP requests and responses
- User authentication and authorization
- Order validation and processing
- Market data aggregation

### ⚙️ Trading Engine
- Order matching algorithm
- Trade execution
- Order book management
- Price calculation

### 🌐 Frontend
- Trading dashboard
- Order placement interface
- Real-time charts and data
- User portfolio management

### 🔗 WebSocket Server
- Real-time order book updates
- Live trade notifications
- Price feed streaming
- User-specific notifications

### 🤖 Market Maker (MM)
- Automated liquidity provision
- Spread management
- Market depth enhancement
- Price stabilization

### 💾 Redis Database
- Session management
- Real-time data caching
- Order book storage
- User data persistence

## 🛠️ Technologies Used

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Redis** - In-memory database
- **WebSocket** - Real-time communication
- **Docker** - Containerization

### Frontend
- **React.js** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Socket.io** - Real-time updates

### DevOps
- **Docker Compose** - Service orchestration
- **npm** - Package management
- **Git** - Version control

## 📈 Trading Features

- **Market Orders**: Execute trades at current market price
- **Limit Orders**: Set specific buy/sell prices
- **Stop Orders**: Risk management tools
- **Order History**: Track all trading activity
- **Real-time Charts**: Technical analysis tools
- **Portfolio Tracking**: Asset allocation overview



## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with modern web technologies
- Inspired by major cryptocurrency exchanges
- Community contributions and feedback

