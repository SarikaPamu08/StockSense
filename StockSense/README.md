# StockSense – Inventory Management System

StockSense is a full-stack inventory management application designed to simplify stock tracking and inventory operations.

## Features

- Dashboard for inventory overview and statistics
- Product management
- Stock tracking and adjustments
- Stock receipts and deliveries
- Inventory transfers between locations
- Ledger for tracking inventory transactions
- Authentication and protected routes
- Alerts for inventory monitoring

## Tech Stack

**Frontend**
- React.js
- Vite
- Tailwind CSS

**Backend**
- Node.js
- Express.js

**Database**
- SQLite

## Project Structure

```text
StockSense/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
│
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/SarikaPamu08/StockSense.git
cd StockSense
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Start the backend

```bash
npm start
```

### 4. Install frontend dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 5. Start the frontend

```bash
npm run dev
```

## Future Improvements

- Enhanced inventory analytics
- Improved reporting and visualization
- Additional inventory management features