# VELKAR — VOID CURVE

> Luxury minimal streetwear e-commerce platform.

---

## Tech Stack

- **Frontend**: Next.js 14 + Tailwind CSS + Framer Motion
- **Backend**: Node.js + Express
- **Database**: PostgreSQL (Supabase)
- **Deployment**: Vercel (frontend) + Render (backend)

---

## Project Structure

```
velkar/
├── frontend/                 # Next.js application
│   ├── pages/
│   │   ├── index.js          # Homepage
│   │   ├── shop/
│   │   │   ├── index.js      # Shop grid
│   │   │   └── [id].js       # Product detail
│   │   ├── cart.js           # Cart page
│   │   ├── checkout.js       # Checkout page
│   │   ├── success.js        # Order success
│   │   └── admin/
│   │       ├── index.js      # Admin login
│   │       ├── dashboard.js  # Stats overview
│   │       ├── products.js   # Product CRUD
│   │       └── orders.js     # Order management
│   ├── components/
│   │   ├── layout/           # Navbar, Footer
│   │   ├── shop/             # ProductCard
│   │   ├── admin/            # AdminLayout
│   │   └── ui/               # Cursor
│   ├── context/              # CartContext, AdminContext
│   ├── lib/
│   │   └── api.js            # API utility functions
│   └── styles/
│       └── globals.css       # Global styles + fonts
│
├── backend/                  # Express API
│   ├── routes/
│   │   ├── products.js       # Product CRUD + admin routes
│   │   ├── orders.js         # Checkout + admin order routes
│   │   └── admin.js          # Auth + stats
│   ├── middleware/
│   │   └── auth.js           # JWT auth middleware
│   ├── config/
│   │   └── upload.js         # Multer image upload
│   ├── db/
│   │   ├── pool.js           # PostgreSQL connection pool
│   │   └── init.js           # DB schema + seed data
│   ├── uploads/              # Product image storage
│   └── server.js             # Express app entry point
│
├── render.yaml               # Render backend config
├── vercel.json               # Vercel frontend config
└── README.md
```

---

## Local Development

### Prerequisites
- Node.js 18+
- PostgreSQL database (local or Supabase)

### 1. Clone & Setup Backend

```bash
cd backend
cp .env.example .env
# Fill in your DATABASE_URL and other values
npm install
node db/init.js   # Initialize database + seed data
npm run dev       # Runs on http://localhost:5000
```

### 2. Setup Frontend

```bash
cd frontend
cp .env.local.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:5000
npm install
npm run dev       # Runs on http://localhost:3000
```

---

## Environment Variables

### Backend (.env)

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@host:5432/velkar` |
| `JWT_SECRET` | Secret for JWT tokens | `a-long-random-secret-string` |
| `ADMIN_USERNAME` | Admin login username | `admin` |
| `ADMIN_PASSWORD` | Admin login password | `your-secure-password` |
| `PORT` | Server port | `5000` |
| `NODE_ENV` | Environment | `production` |
| `FRONTEND_URL` | For CORS | `https://your-site.vercel.app` |

### Frontend (.env.local)

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend URL | `https://velkar-api.onrender.com` |

---

## Deployment Guide

### Step 1 — Database (Supabase)

1. Go to [supabase.com](https://supabase.com) → New project
2. Copy the **Connection string** from Settings → Database
3. Run `node db/init.js` with your `DATABASE_URL` to initialize tables
4. Or use the Supabase SQL editor to run the schema manually

### Step 2 — Backend (Render)

1. Go to [render.com](https://render.com) → New Web Service
2. Connect your GitHub repository
3. Settings:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Add environment variables from the table above
5. Deploy → copy your service URL (e.g. `https://velkar-api.onrender.com`)

### Step 3 — Frontend (Vercel)

1. Go to [vercel.com](https://vercel.com) → New Project
2. Import your repository
3. Set **Root Directory** to `frontend`
4. Add environment variable:
   - `NEXT_PUBLIC_API_URL` = your Render backend URL
5. Deploy

---

## API Endpoints

### Public

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/products` | Get all products |
| `GET` | `/products/:id` | Get single product |
| `POST` | `/checkout` | Place an order |

### Admin (requires Bearer token)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/admin/login` | Admin login |
| `GET` | `/admin/me` | Get current admin |
| `GET` | `/admin/stats` | Dashboard statistics |
| `POST` | `/products/admin` | Create product |
| `PUT` | `/products/admin/:id` | Update product |
| `DELETE` | `/products/admin/:id` | Delete product |
| `GET` | `/admin/orders` | List all orders |
| `GET` | `/admin/orders/:id` | Get order details |
| `PUT` | `/admin/orders/:id/status` | Update order status |

---

## Admin Dashboard

Access at: `https://your-site.vercel.app/admin`

Default credentials (set in `.env`):
- **Username**: `admin`
- **Password**: `velkar_admin_2024`

⚠️ **Change these before deploying to production!**

### Features:
- **Dashboard**: Revenue, order counts, status breakdown
- **Products**: Add, edit, delete products with image uploads
- **Orders**: View all orders, filter by status, update to: Pending → Confirmed → Shipped → Delivered

---

## Database Schema

```sql
-- Products
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  description TEXT,
  image VARCHAR(500),
  collection VARCHAR(100) DEFAULT 'VOID CURVE',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Orders
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_name VARCHAR(255) NOT NULL,
  phone VARCHAR(50) NOT NULL,
  address TEXT NOT NULL,
  city VARCHAR(100) NOT NULL,
  status VARCHAR(50) DEFAULT 'Pending',
  total_amount DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Order Items
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID REFERENCES products(id) ON DELETE SET NULL,
  product_name VARCHAR(255) NOT NULL,
  product_price DECIMAL(10, 2) NOT NULL,
  quantity INTEGER NOT NULL DEFAULT 1,
  size VARCHAR(10) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Admins
CREATE TABLE admins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## Image Uploads

- Images are stored on the backend server in `/backend/uploads/`
- **For production**: Configure cloud storage (Cloudinary, AWS S3) for persistent image hosting
- On Render's free tier, the filesystem resets between deploys

### Adding Cloudinary (optional):
```bash
npm install cloudinary multer-storage-cloudinary
```
Update `backend/config/upload.js` with Cloudinary storage.

---

## Brand Design System

```
Colors:
  Black:      #0F0F0F
  Dark:       #1a1a1a
  Grey:       #2a2a2a
  Mid:        #404040
  Light:      #8a8a8a
  White:      #F5F5F5

Typography:
  Display:    Bebas Neue (headings, labels)
  Body:       Barlow Light/Regular
  Mono:       Space Mono (prices, tags, codes)
```

---

## License

VELKAR — Internal use only.
