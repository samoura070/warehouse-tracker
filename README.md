
# Warehouse Pick & Stock Tracker

A full-stack web application for managing warehouse inventory, monitoring low-stock items and tracking daily picking activity.

## Application Preview

![WarehouseTracker Dashboard](dashboard.png)

## Project Motivation

My experience working in a pharmacy fulfilment warehouse inspired me to create a practical application that simplifies inventory management, stock monitoring and daily picking activity.

## Features

- View stock items, quantities and warehouse locations
- Add and remove stock items
- Automatically identify low-stock items
- Record picking activity and update stock quantities
- Dashboard displaying total items, low-stock items and daily picks
- REST API supporting inventory CRUD operations

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, CSS, Vite |
| Backend | Node.js, Express |
| API | REST |
| Data Storage | In-memory storage |
| Tools | Git, GitHub, npm |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/samoura070/warehouse-tracker.git
cd warehouse-tracker
```

### 2. Start the backend

From the repository root:

```bash
cd warehouse-tracker/server
npm install
npm start
```

The backend runs on http://localhost:4000.

### 3. Start the frontend

Open another terminal at the repository root:

```bash
cd warehouse-tracker/client
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

## Project Structure

```text
warehouse-tracker/
├── README.md
└── warehouse-tracker/
    ├── client/
    │   ├── src/
    │   │   ├── components/
    │   │   ├── App.jsx
    │   │   ├── api.js
    │   │   └── main.jsx
    │   └── package.json
    └── server/
        ├── index.js
        └── package.json
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/items | Retrieve inventory |
| POST | /api/items | Add a stock item |
| PUT | /api/items/:id | Update an item |
| DELETE | /api/items/:id | Remove an item |
| POST | /api/items/:id/pick | Record a pick |
| GET | /api/stats | Retrieve dashboard statistics |

## Future Improvements

- [ ] Database integration for persistent storage
- [ ] Edit stock items through the frontend
- [ ] Search, sorting and filtering
- [ ] Picking history with timestamps
- [ ] Improved form validation and error handling
- [ ] User authentication
- [ ] Automated testing
- [ ] Live deployment

