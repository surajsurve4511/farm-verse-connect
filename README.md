<<<<<<< HEAD

# SmartFarm Direct - Local Setup Guide

SmartFarm Direct is a platform connecting farmers and consumers directly, promoting sustainable agriculture and community support.

## Running Locally

### Prerequisites

- Node.js (v16 or later)
- npm or yarn
- SQL Database (MySQL, PostgreSQL, or SQLite)

### Setup Steps

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/smartfarm-direct.git
cd smartfarm-direct
```

2. **Install dependencies**

```bash
npm install
# or
yarn install
```

3. **Configure Environment Variables**

Create a `.env` file in the root directory with the following variables:

```env
# API Configuration
VITE_API_BASE_URL=http://localhost:5000/api
VITE_USE_PRODUCTION_API=true

# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=smartfarm
```

4. **Setup Database**

- Create a new database named 'smartfarm' (or use the name you specified in the .env file)
- Run the database migration scripts (located in the `/scripts` directory)

```bash
npm run migrate
# or
yarn migrate
```

5. **Start the Development Server**

```bash
npm run dev
# or
yarn dev
```

6. **Access the Application**

Open your browser and navigate to `http://localhost:3000`

## Admin Access

Use the following credentials to access the admin dashboard:

- **Email:** surajsurve5411@gmail.com
- **Password:** password-suraj

## Directory Structure

```
smartfarm-direct/
├── public/              # Static assets
├── scripts/             # Database migration scripts
├── src/
│   ├── components/      # UI components
│   ├── config/          # Application configuration
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility libraries
│   ├── pages/           # Application pages/routes
│   ├── services/        # Service layer for API communications
│   └── main.tsx         # Application entry point
├── .env                 # Environment variables (create this)
└── package.json         # Project dependencies
```

## Additional Setup Notes

### API Backend

For local development, you'll need to set up a backend API service. You can use:

1. **Express.js API**
   - Create a simple Express server to handle API requests
   - Connect it to your SQL database
   - Implement authentication endpoints

2. **Mock API**
   - For testing purposes, you can set `VITE_USE_PRODUCTION_API=false` to use mock data

### SQL Database Schema

The basic schema includes tables for:

- Users (Customers, Farmers, Admins)
- Products
- Categories
- Orders
- Farms

A full database schema will be provided in the `scripts/schema.sql` file.

## Deployment

For production deployment:

1. Build the application:
```bash
npm run build
# or
yarn build
```

2. Deploy the built files (from the `dist` directory) to your hosting service

3. Ensure your API backend is properly deployed and accessible

## Contact

For questions or support, contact:
- Email: support@smartfarmdirect.com
=======
# 🌾 FarmVerse Connect (SmartFarm Direct) — AI-Integrated Direct Agricultural Marketplace

> Self-hosted, AI-enabled direct-to-consumer agricultural commerce platform empowering farmers to sell produce directly to consumers, restaurants, and wholesale institutions with transparent price discovery and multi-database support (SQL & MongoDB).

---

## 📐 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 Client Layer (React 18 + TypeScript)        │
│  ┌──────────────────┐  ┌────────────────┐  ┌──────────────┐ │
│  │ Farmer Portal    │  │ Buyer Store    │  │ Wholesale &  │ │
│  │ (Crops & Yields) │  │ (Cart & Order) │  │ B2B Quotes   │ │
│  └─────────┬────────┘  └───────┬────────┘  └──────┬───────┘ │
└────────────┼───────────────────┼──────────────────┼─────────┘
             │                   │                  │
             ▼                   ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                 Agricultural Logic & Market Matching        │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Dynamic Fair-Price Discovery & AI Market Guidance     │  │
│  │ Harvest Scheduling, Freshness Rating & Geolocation   │  │
│  │ Order Lifecycle & Delivery Coordination               │  │
│  └─────────────────────────────┬─────────────────────────┘  │
└────────────────────────────────┼────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────┐
│                 Dual Database Connectivity Tier             │
│  ┌─────────────────────────┐     ┌───────────────────────┐  │
│  │ Relational SQL Layer    │     │ Document Store Layer  │  │
│  │ (`Connect with SQL`)    │     │ (`New_try_connect_...`)│ │
│  │ ACID Transactions & POS │     │ Flexible Crop Catalogs│  │
│  └─────────────────────────┘     └───────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## ✨ Key Features

- **Direct Farmer-to-Consumer Commerce**: Eliminates exploitative middlemen, enabling farmers to retain fair market margins while offering fresh farm-gate prices to buyers.
- **Dynamic Fair-Price Engine**: AI-assisted market pricing analytics factoring in regional wholesale mandi rates, harvest seasonality, and transportation overhead.
- **Produce Catalog & Harvest Scheduling**: Farmers can list current inventory and future harvest dates, allowing buyers to pre-order fresh batches.
- **Dual Database Adapters**: Modular architecture supporting both structured relational SQL (`Connect with SQL`) and flexible NoSQL (`MongoDB`) data storage.
- **Responsive Mobile-First Interface**: Built with Vite, React, TypeScript, and shadcn/ui components optimized for low-bandwidth rural mobile networks.

---

## 💻 Tech Stack

| Category | Technology | Description |
|---|---|---|
| **Frontend Framework** | React 18, TypeScript | Type-safe, component-driven user interface |
| **Bundler & Tooling** | Vite, Bun | Modern build system and high-speed package execution |
| **UI Design System** | Tailwind CSS & shadcn/ui | Polished, accessible, responsive component library |
| **Database Connectors** | SQL (MySQL / Postgres) & MongoDB | Dual relational and NoSQL storage adapters |
| **Documentation** | PDF & PPTX Specs | `SmartFarm Direct A Self-Hosted AI-Integrated Marketplace.pdf` |

---

## 📋 Prerequisites & System Requirements

- **Node.js**: v18.0.0 or higher (or Bun runtime)
- **Database**: MySQL Server v8.0+ or MongoDB Community Server
- **Package Manager**: `npm`, `pnpm`, or `bun`
- **Modern Browser**: Chrome, Firefox, Safari, or Edge

---

## 🚀 Installation & Quickstart

```bash
# 1. Navigate to the frontend marketplace directory
cd "/home/suraj/Suraj/MY_OS/Farm to Direct You/farm-verse-connect-main/farm-verse-connect-main"

# 2. Install dependencies
npm install

# 3. Launch Vite development server
npm run dev

# 4. Build production bundle
npm run build
```
The marketplace portal will run locally at `http://localhost:5173`.

### Connecting Database Backends
```bash
# To launch the SQL connector:
cd "/home/suraj/Suraj/MY_OS/Farm to Direct You/Connect with SQL"
# Configure db credentials and run backend scripts

# To launch MongoDB connector:
cd "/home/suraj/Suraj/MY_OS/Farm to Direct You/New_try_connect_mongo_db"
# Configure MONGODB_URI and run adapter
```

---

## 📂 Directory Structure

```
Farm to Direct You/
├── SmartFarm Direct A Self-Hosted AI-Integrated Marketplace (1).pdf # Architecture & pitch spec
├── SmartFarm Direct.pptx       # Presentation deck
├── Prompt.txt                  # System prompt engineering and requirements
├── Connect with SQL/           # Relational SQL schema, queries, and connectors
├── New_try_connect_mongo_db/   # MongoDB database adapter and models
└── farm-verse-connect-main/    # Production marketplace application
    └── farm-verse-connect-main/
        ├── package.json        # Frontend dependencies
        ├── vite.config.ts      # Vite configuration
        ├── tailwind.config.ts  # Tailwind styling tokens
        └── src/                # Pages (Storefront, Farmer Dashboard, Orders)
```

---

## 👤 Author & Attribution

- **Author**: Suraj Prakash Surve
- **Project**: FarmVerse Connect / SmartFarm Direct
- **License**: Open-Source under the [MIT License](LICENSE)
>>>>>>> 14b56b9 (Automated Teamwork Commit (Docs & Sync))
