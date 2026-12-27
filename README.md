# Royal Enfield Himalayan 452 — Full-Stack Showcase (Django + MongoDB)

A full-stack motorcycle showcase, configurator, gear store, expedition planner, and dealer dashboard built with **React + TypeScript + Tailwind CSS (Vite)** on the frontend and **Python + Django REST Framework + MongoDB (NoSQL)** on the backend.

## Features Included

### 1. Core Full-Stack (Django + MongoDB)
- **Test Ride Booking & Status Tracker**: Real MongoDB IDs (`HIM-XXXXXX`), live time-slot availability check (prevents double booking with HTTP `409 Conflict`), status workflow (`Pending → Confirmed → Completed → Cancelled`), public status lookup by ID or phone, and WhatsApp summary link.
- **Dealer / Admin Dashboard**: Single control panel to manage test-ride requests, gear orders, bike variant prices, city RTO tax & insurance rates, accessories stock, riding gear prices/stock, and rider review moderation.
- **Rider Login & Saved Builds**: Secure `bcrypt` password hashing, signed HMAC-SHA256 bearer tokens, rider signup/login, saved custom bike builds (variant + city + accessories + EMI summary), bookmarked riding gear, and saved expedition routes.
- **Persistent Gear Cart & Orders (₹ INR)**: Replaced the old USD mock toast with a persistent MongoDB cart, live stock validation & automatic decrement on checkout, size/color selection, and order history.

### 2. Interactive Rider Features
- **EMI & Loan Calculator**: Interactive sliders inside the On-Road Price Calculator for down payment, interest rate (`7%–16%`), and tenure (`12–60 months`) showing real-time monthly EMI, total interest, and total payable.
- **Variants & Side-by-Side Comparison**: Connected `ProductVariants.tsx` ("View Full Variant Details") and added a side-by-side comparison table across Hanle Black, Kamet White, Slate Poppy Blue, and Kaza Brown.
- **Downloadable PDF Quote / Brochure**: Generated server-side in Django with `reportlab` including bike variant, accessories, city RTO tax, insurance, total on-road price, EMI summary, and core specs.
- **Dealer / Showroom Locator**: Search dealerships by city or pincode, or sort by distance using MongoDB GeoJSON `2dsphere` geospatial coordinates (`Near Me` GPS button).
- **Real Rider Reviews & Ratings**: Real MongoDB ratings, review counts, and optional photo uploads saved to `backend/data/uploads/reviews/`.

### 3. Standout Features & Performance Upgrade
- **AI Himalayan Assistant (Chatbot)**: Floating chatbot connected live to MongoDB specs, variant prices, gear sizing guides, touring vs off-road accessory bundles, city on-road prices, and route fuel plans. Set `GEMINI_API_KEY` in `backend/.env` to optionally upgrade replies with Gemini 2.0 Flash.
- **Expedition Route Planner**: Pre-built Leh–Ladakh, Spiti Valley, and Manali routes with distance, altitude, **17L tank fuel-stop timelines**, and recommended gear/accessories.
- **Visual Accessory Configurator**: Toggle panniers, top box, crash guard, headlight grille, touring seat, and tall windscreen with live overlay badges on the bike preview.
- **Performance & Cleanup Upgrade**:
  - Removed unrelated `daikibo-telemetry-data.json` (58 MB), stale `app/dist/`, and unused `app/src/components/ui/` files.
  - Converted **1,520 animation frames** from JPG/PNG to optimized **WebP**: **`857.03 MB → 45.42 MB` (94.7% saved)**.
  - Removed the blocking 800-frame preloader and added `IntersectionObserver` progressive lazy-loading across all 360° bike and gear canvases.

---

## Project Structure

```
backend/
  manage.py
  requirements.txt
  .env.example
  himalayan_backend/     # Django settings, URLs, CORS middleware
  api/
    mongo.py             # PyMongo client + persistent mongomock fallback + 2dsphere index
    auth.py              # bcrypt hashing & signed tokens
    seed.py              # Idempotent seed data (variants, RTO, gear, dealers, routes, demo users)
    pdf_service.py       # ReportLab PDF quote generator
    ai_service.py        # MongoDB knowledge engine (+ optional Gemini 2.0 Flash)
    views.py             # All REST API endpoints
    urls.py              # URL routing
  scripts/
    seed_db.py           # CLI seed script
    convert_to_webp.py   # Frame optimization script
app/
  public/                # Optimized WebP 360° frames
  src/
    context/StoreContext.tsx
    lib/api.ts
    components/          # Hero, ProductVariants, VariantComparison, PriceCalculator, GearCards3D, etc.
```

---

## Quick Start

### 1. Start the Django + MongoDB Backend
From the workspace root:

```powershell
# Optional: copy .env.example to .env and set MONGODB_URI for live MongoDB or MongoDB Atlas
python backend/scripts/seed_db.py
python backend/manage.py runserver 8000
```

> **MongoDB Mode:** If a local `mongod` service or MongoDB Atlas `MONGODB_URI` is reachable, the backend connects directly via `pymongo`. If no `mongod` daemon is running locally, it automatically falls back to a **persistent JSON-backed `mongomock` database** (`backend/data/mongomock_snapshot.json`) so every booking, cart, order, build, and review still persists across restarts with zero extra setup!

### 2. Start the React + Vite Frontend
In a second terminal:

```powershell
cd app
npm install
npm run dev
```

Open `http://localhost:5173`. Vite automatically proxies `/api` and `/media` to Django at `http://127.0.0.1:8000`.

---

## Demo Accounts (Pre-Seeded)
| Role | Email | Password |
| :--- | :--- | :--- |
| **Dealer / Admin** | `admin@royalenfield.in` | `Admin@452` |
| **Rider** | `rider@example.com` | `Rider@452` |

Sample trackable booking ID: `HIM-202601` (Mumbai, Hanle Black, Confirmed).

---

## Key API Endpoints
- `GET /api/health/` — Server & MongoDB mode/collection counts
- `GET /api/catalog/` — Variants, RTO cities, accessories, gear (with real review stats), time slots
- `POST /api/auth/register/` · `POST /api/auth/login/` · `GET /api/auth/me/`
- `GET|POST /api/builds/` · `DELETE /api/builds/<build_id>/`
- `GET /api/bookings/slots/` · `POST /api/bookings/` · `GET /api/bookings/track/`
- `POST /api/quote/pdf/` — Downloadable ReportLab PDF quote
- `GET /api/cart/` · `POST /api/cart/items/` · `PATCH|DELETE /api/cart/items/<id>/`
- `POST /api/orders/checkout/` · `GET /api/orders/`
- `GET /api/dealers/?q=&lat=&lng=` — Geospatial dealer search
- `GET /api/routes/` — Expedition routes & 17L tank fuel stops
- `GET|POST /api/reviews/` — Rider reviews & photo uploads
- `POST /api/ai/chat/` — AI Himalayan Assistant
- `GET /api/admin/overview/` & admin CRUD routes for bookings, orders, variants, RTO cities, accessories, gear, and reviews
