# Luna's POS — PHP Backend Setup Guide

## What's Included

```
pos_backend/
├── api/
│   ├── auth.php          ← Login, register, logout, session check
│   ├── products.php      ← Inventory CRUD + image upload
│   ├── orders.php        ← Place orders, list history, void
│   ├── dashboard.php     ← KPI cards + chart data
│   ├── sales_report.php  ← Daily/ranged sales summary
│   └── customers.php     ← Customer records CRUD
├── js/
│   └── api.js            ← Shared JS helper used by all pages
├── db.php                ← Database connection (edit credentials here)
├── schema.sql            ← Run once to create all tables + seed data
├── .htaccess             ← Apache security rules
│
├── login.html            ← ✅ Connected to backend
├── register.html         ← ✅ Connected to backend
├── dashboard.html        ← ✅ Live KPIs + real charts
├── inventory.html        ← ✅ Full CRUD, saves to DB
├── pos_terminal.html     ← ✅ Loads from inventory, submits orders
├── salesreport.html      ← ✅ Live date-filtered transactions
├── analytics.html
├── customer.html
├── settings.html
└── admin.html
```

---

## ⚙️ Step-by-Step Setup

### 1. Requirements
- **XAMPP**, **Laragon**, or any Apache + PHP 8.0+ + MySQL stack
- PHP extensions: `pdo_mysql`, `session` (enabled by default in XAMPP)

### 2. Place the files
Copy the entire `pos_backend/` folder into your web server root:
- **XAMPP (Windows):** `C:\xampp\htdocs\pos_backend\`
- **Laragon:**        `C:\laragon\www\pos_backend\`
- **Linux/Mac:**      `/var/www/html/pos_backend/`

### 3. Create the database
Open **phpMyAdmin** (http://localhost/phpmyadmin) or use the MySQL CLI:

```bash
mysql -u root -p < pos_backend/schema.sql
```

Or paste the contents of `schema.sql` directly into phpMyAdmin's SQL tab.

### 4. Configure the database connection
Open `db.php` and update these four lines:

```php
define('DB_HOST', 'localhost');   // usually localhost
define('DB_NAME', 'lunas_pos');   // created by schema.sql
define('DB_USER', 'root');        // your MySQL username
define('DB_PASS', '');            // your MySQL password (blank for XAMPP default)
```

### 5. Copy your images
Place your product images inside:
```
pos_backend/img/
```
The schema seeds the menu with filenames like `img/17233972.webp` — make sure these match your actual image files.

### 6. Open the app
Visit: **http://localhost/pos_backend/login.html**

**Default admin login:**
- Email: `admin@lunas.com`
- Password: `admin123`
- Role: **Admin**

---

## 🔗 How Everything Connects

```
Inventory Page  ──adds product──▶  products table in MySQL
                                        │
POS Terminal  ◀──loads products──────────┘
     │
     └──places order──▶  transactions + transaction_items tables
                                │
Dashboard  ◀──reads totals──────┘
Sales Report ◀──reads transactions──┘
```

### Key flow: Inventory → POS Terminal
1. Admin adds a product in **Inventory** (with name, price, category, stock, optional image)
2. The product is saved to the `products` table in MySQL
3. When a cashier opens the **POS Terminal**, it calls `api/products.php?action=list`
4. The product appears on the menu grid automatically
5. When an order is placed, stock is automatically **deducted** from the database
6. If stock reaches 0, the item shows as "OUT OF STOCK" and becomes un-clickable

---

## 🔒 Security Notes

- Passwords are hashed with **bcrypt** (`password_hash`)
- Sessions are used for authentication — no tokens needed for this setup
- `db.php` is blocked from direct browser access via `.htaccess`
- All inputs use **PDO prepared statements** (SQL injection safe)

---

## 🧪 Testing Checklist

- [ ] `http://localhost/pos_backend/login.html` loads without errors
- [ ] Login with `admin@lunas.com` / `admin123` works
- [ ] Dashboard shows live KPI cards (zeros are normal on first run)
- [ ] Inventory page loads the seeded menu items
- [ ] Adding a product in Inventory → appears in POS Terminal immediately
- [ ] Placing an order in POS Terminal → deducts stock in Inventory
- [ ] Sales Report shows today's completed orders

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Blank page / JSON error on login | Check `db.php` credentials; confirm MySQL is running |
| "Table not found" error | Run `schema.sql` again in phpMyAdmin |
| Images not showing | Copy your `img/` folder into `pos_backend/img/` |
| Session not persisting | Make sure PHP sessions are enabled; check `php.ini` |
| 403 on API files | Confirm `.htaccess` is in the root `pos_backend/` folder |
