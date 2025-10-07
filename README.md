# 🛰️ Project Sentry — Automated Inventory Replenishment System

**Project Sentry** is an **event-driven microservices system** built with **Node.js**, **TypeScript**, **MongoDB**, and **Apache Kafka** that completely automates the inventory replenishment process — from low-stock detection to delivery confirmation.

---

## ⚙️ Overview

Project Sentry simplifies inventory management by automating every stage of replenishment through an event-driven pipeline:

- **Stock Alert Management** → Detects low stock and raises automatic alerts  
- **Transfer Order Automation** → Creates transfer orders from available warehouses  
- **Shipment Tracking** → Manages shipment lifecycle events in real-time  
- **Delivery Confirmation** → Confirms deliveries and updates final order status  

---

## 🔄 Event Flow

1. **Stock Alert Raised** → Produces message to the `transfer-order` topic  
2. **Transfer Order Created** → Produces message to the `shipment` topic  
3. **Shipment Event Emitted** → Produces message to the `delivery` topic  
4. **Delivery Confirmed** → Updates inventory and closes the loop  

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Backend** | Node.js, TypeScript, Express.js |
| **Database** | MongoDB |
| **Event Broker** | Apache Kafka |
| **Containerization** | Docker & Docker Compose |

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- Docker & Docker Compose
- npm or yarn

---

### 🧩 Option A: Run Everything with Docker (Recommended)

Build and start all services:
```bash
docker-compose build
docker-compose up -d
```

Check service status:
```bash
docker-compose ps
```

View logs:
```bash
docker-compose logs -f backend
```

App runs by default at: **http://localhost:3003**

---

### 🧑‍💻 Option B: Run Backend Locally (For Development)

1. Start only **MongoDB** and **Kafka** in Docker:
   ```bash
   docker-compose up -d mongo broker
   ```

2. Install dependencies and start backend:
   ```bash
   npm install
   cp .env.template .env
   npm run dev
   ```

Make sure `.env` has the correct hostnames and ports if your containers differ from defaults.

---

## 🧵 Kafka Topics Setup

Run the included script to create Kafka topics after the broker is ready:

```bash
npm run create-topics
```

(The script internally runs `create-topics.ts`)

---

## 🧪 Seeding Warehouse Data

Use the following command to populate initial items:

```bash
curl -X POST http://localhost:3003/api/warehouse/additems     -H "Content-Type: application/json"     -d '{
      "items": [
        {"item_name": "Zara Oversized Blazer", "quantity": 150, "price": 79, "description": "Black oversized blazer with shoulder pads"},
        {"item_name": "H&M Skinny Jeans", "quantity": 200, "price": 29, "description": "High-waisted skinny fit denim jeans"},
        {"item_name": "Forever 21 Crop Top", "quantity": 180, "price": 12, "description": "Basic cotton crop top in various colors"},
        {"item_name": "Shein Maxi Dress", "quantity": 120, "price": 24, "description": "Floral print summer maxi dress"},
        {"item_name": "Urban Outfitters Mom Jeans", "quantity": 100, "price": 69, "description": "Vintage-style high-waisted mom jeans"}
      ]
    }'
```

💡 *Windows users can use PowerShell or Postman to send the same request.*

---

## 🧭 API Endpoints (Main)

| Method | Route | Description |
|--------|--------|-------------|
| **POST** | `/api/warehouse/additems` | Add multiple items to the warehouse |
| **GET** | `/api/warehouse` | Retrieve all available items |
| **POST** | `/api/replenishment/raise` | Raise a low-stock alert (if implemented) |

---

## 🧠 Architecture Overview

Project Sentry follows an **event-driven microservices** model using Kafka to decouple workflow stages.  
Core components include:

- **Express API** — for manual triggers, seeding data, and testing  
- **Kafka Producers/Consumers** — to handle event chaining between stages  
- **MongoDB Models** — to persist warehouse and replenishment state  

High-level flow:
1. Low stock detected → Message to `transfer-order`  
2. Transfer order created → Message to `shipment`  
3. Shipment updates → Message to `delivery`  
4. Delivery confirmed → Database updated  

*(See `./assets/api-and-data-schema.png` for the architecture diagram, if available.)*

---

## 🧰 Troubleshooting

**Kafka connection issues**  
- Verify broker’s advertised listeners are reachable.  

**MongoDB connection issues**  
- Check `MONGODB_URI` in your `.env` file and review container logs.  

**Port conflicts**  
- Default API port is `3003`. Change it in `.env` if needed.

View logs anytime:
```bash
docker-compose logs -f
```
or  
```bash
docker-compose logs -f backend
```

---

## 🧑‍💼 Developer Notes

- Source code: `src/` (controllers, producers, consumers, models, routes)  
- Kafka setup: `src/config/` and `create-topics.ts`  
- Default environment variables: `.env.template`

---

## 🤝 Contributing

Contributions are welcome!  
Open an issue or PR with a short description of your change.

---

## ⚖️ License

No license file yet — please add a `LICENSE` before distributing publicly.

---

### 🧩 Optional Improvements (Available on Request)

I can help you:
- Add a **health-check endpoint**
- Write **npm scripts** for easier Kafka topic creation
- Create a **Postman collection** for testing endpoints
