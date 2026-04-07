# SANKA — Full Python Web Application

A fully working industry-grade clothing brand website built entirely in **Python** using Flask.

---

## Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Framework    | Flask 3.0                           |
| Database     | SQLite via SQLAlchemy ORM           |
| Auth         | Flask-Login (session-based)         |
| Templates    | Jinja2 (server-side rendering)      |
| Forms        | WTForms + Flask-WTF (CSRF protected)|
| Styling      | Custom CSS (no frameworks needed)   |
| Fonts        | Google Fonts (Bebas Neue, DM Sans)  |

---

## Quick Start

```bash
# 1. Make sure Python 3.9+ is installed
python --version

# 2. Create a virtual environment
python -m venv venv

# 3. Activate it
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run the app
python run.py
```

Open your browser at: **http://localhost:5000**

The database is created and seeded automatically on first run.

---

## Default Admin Login

```
Email:    admin@sanka.com
Password: sanka_admin_2026
```

---

## Project Structure

```
sanka-python/
├── run.py                          # Entry point — run this
├── requirements.txt                # Python dependencies
├── .env                            # Environment config
│
└── app/
    ├── __init__.py                 # App factory + DB seeding
    ├── models.py                   # All database models (ORM)
    ├── engine.py                   # Price negotiation engine
    │
    ├── routes/
    │   ├── main.py                 # Homepage + notify signup
    │   ├── auth.py                 # Register / Login / Profile
    │   ├── products.py             # Product listing + detail
    │   ├── negotiate.py            # Negotiation flow + API
    │   ├── orders.py               # Checkout + confirmation
    │   └── admin.py                # Admin panel (protected)
    │
    └── templates/
        ├── base.html               # Master layout (nav, footer, cursor)
        ├── index.html              # Homepage with all sections
        ├── auth/
        │   ├── login.html
        │   ├── register.html
        │   └── profile.html
        ├── products/
        │   ├── index.html
        │   └── detail.html
        ├── negotiate/
        │   ├── index.html          # Negotiation form
        │   └── result.html         # Result + lock deal
        ├── orders/
        │   ├── checkout.html
        │   ├── confirmation.html
        │   └── history.html
        └── admin/
            ├── dashboard.html
            ├── products.html
            ├── product_form.html
            ├── orders.html
            ├── negotiations.html
            ├── users.html
            └── signups.html
```

---

## Pages & Features

### Public Pages
| URL                    | Description                              |
|------------------------|------------------------------------------|
| `/`                    | Homepage — hero, products, negotiate widget, bulk tiers |
| `/products/`           | All T-shirts listing                     |
| `/products/<id>`       | Product detail with bulk pricing         |
| `/negotiate/`          | Full negotiation form                    |
| `/negotiate/result/<id>` | Negotiation result + lock deal         |
| `/auth/register`       | Sign up                                  |
| `/auth/login`          | Login                                    |

### Protected Pages (login required)
| URL                    | Description                              |
|------------------------|------------------------------------------|
| `/auth/profile`        | User profile + order/negotiation history |
| `/orders/checkout/<id>` | Place an order                          |
| `/orders/history`      | All past orders                          |

### Admin Panel (admin role required)
| URL                    | Description                              |
|------------------------|------------------------------------------|
| `/admin/`              | Dashboard with stats                     |
| `/admin/products`      | Manage products                          |
| `/admin/products/add`  | Add new product                          |
| `/admin/products/edit/<id>` | Edit product                        |
| `/admin/orders`        | All orders + status update               |
| `/admin/negotiations`  | All negotiations                         |
| `/admin/users`         | All users                                |
| `/admin/signups`       | Notify-me email signups                  |

### JSON API Endpoints
| URL                              | Description                      |
|----------------------------------|----------------------------------|
| `GET /products/api/price-preview?product_id=&quantity=` | Bulk price preview |
| `POST /negotiate/api/submit`     | Submit offer (returns JSON)      |
| `POST /negotiate/api/lock/<id>`  | Lock deal (returns JSON)         |
| `GET /api/tiers`                 | All bulk discount tiers          |

---

## Negotiation Engine Logic

The engine in `app/engine.py` runs three scenarios:

1. **Offer ≥ Bulk Price** → Accepted immediately, 48hr lock applied
2. **Offer between Floor and Bulk** → Counter at midpoint, customer can accept
3. **Offer < Floor Price** → Rejected, floor price offered as fallback

### Bulk Discount Tiers (seeded on startup)
| Quantity | Discount |
|----------|----------|
| 1–4      | 0%       |
| 5–19     | 10%      |
| 20–49    | 25%      |
| 50+      | 40%      |

---

## Environment Variables (`.env`)

```
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///sanka.db
PRICE_FLOOR_PERCENT=0.70
PRICE_LOCK_HOURS=48
```

---

## Database Models

- **User** — customer/admin accounts, hashed passwords
- **Product** — T-shirts with base price, floor price, stock
- **BulkTier** — discount tiers (seeded automatically)
- **Negotiation** — offer → counter → lock flow
- **Order** + **OrderItem** — confirmed purchases with stock deduction
- **NotifySignup** — coming-soon email collection

---

## Deployment (Production)

For production, replace the dev server with **Gunicorn**:

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 "app:create_app()"
```

And update `.env`:
```
FLASK_ENV=production
SECRET_KEY=<strong-random-key>
```
