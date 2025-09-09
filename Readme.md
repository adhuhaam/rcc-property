Here’s a clear, developer-ready build brief for a **Property Showcase & Booking System** on PHP + MySQL, Tailwind, deployable to **Namecheap shared hosting** with an **/admin** panel.

# 1) Objective

Build a responsive property marketing site with real-time availability, bookings, and an admin panel to manage properties, units, media, pricing, blackout dates, and reservations.

# 2) Tech & Hosting

* **Frontend:** PHP templates + Tailwind CSS (precompiled CSS; no Node on server)
* **Backend:** PHP 8.1+ (no heavy framework), simple MVC-ish structure + Composer (optional but preferred for PHPMailer)
* **DB:** MySQL 5.7+/8.0 (InnoDB, utf8mb4)
* **Auth:** PHP sessions, password\_hash()/password\_verify()
* **Mail:** SMTP via PHPMailer
* **Hosting:** Namecheap cPanel (shared). Use `.htaccess` rewrites, `public/` as web root if feasible; else harden `/app` and `/config` with deny rules.

# 3) Core Features

* **Public site**

  * Home (search bar, featured properties)
  * Property list (filters: location, price, bedrooms, type, available dates)
  * Property details (gallery, amenities, map embed, unit types, calendar, CTA)
  * Availability check (date range)
  * Booking flow (guest info, optional extras, price summary, confirmation email)
  * Contact/Enquiry form
* **Admin (/admin)**

  * Dashboard (KPIs: upcoming check-ins, occupancy, revenue summary)
  * Properties CRUD (title, slug, location, description, amenities, SEO)
  * Units CRUD (per property: capacity, beds, base price, min stay)
  * Media manager (upload images; set cover)
  * Pricing rules (seasonal rates, day-of-week rates)
  * Blackout dates / manual blocks
  * Bookings (list, view, edit, status, refunds/notes)
  * Customers (basic CRM)
  * Coupons (optional)
  * Users & roles (SuperAdmin, Admin, Agent, ReadOnly)
  * Settings (brand, SMTP, currency, time zone, payment toggles)
  * Activity log (who changed what)
* **Optional (phase 2)**

  * Online payment integration (Stripe/PayPal)
  * iCal export/import (channel sync)
  * Multi-language

# 4) Data Model (MySQL)

Create tables with foreign keys, soft deletes where useful, audit timestamps.

```sql
-- users & roles
CREATE TABLE roles (
  id TINYINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) UNIQUE NOT NULL
);
INSERT INTO roles (name) VALUES ('superadmin'), ('admin'), ('agent'), ('readonly');

CREATE TABLE users (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  role_id TINYINT UNSIGNED NOT NULL,
  name VARCHAR(120) NOT NULL,
  email VARCHAR(160) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NULL DEFAULT NULL,
  FOREIGN KEY (role_id) REFERENCES roles(id)
);

-- properties & units
CREATE TABLE properties (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  title VARCHAR(160) NOT NULL,
  slug VARCHAR(180) UNIQUE NOT NULL,
  summary VARCHAR(255) NULL,
  description MEDIUMTEXT NULL,
  country VARCHAR(80), region VARCHAR(80), city VARCHAR(80),
  address VARCHAR(255), latitude DECIMAL(10,7), longitude DECIMAL(10,7),
  type ENUM('apartment','villa','hotel','room','house') NOT NULL DEFAULT 'apartment',
  bedrooms TINYINT UNSIGNED DEFAULT 0, bathrooms TINYINT UNSIGNED DEFAULT 0,
  amenities JSON NULL,
  seo_title VARCHAR(160), seo_description VARCHAR(200),
  is_published TINYINT(1) DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NULL DEFAULT NULL
);

CREATE TABLE units (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  property_id INT UNSIGNED NOT NULL,
  name VARCHAR(120) NOT NULL,               -- e.g., "Deluxe Room"
  reference_code VARCHAR(60) NULL,          -- internal code
  max_guests TINYINT UNSIGNED NOT NULL,
  bedrooms TINYINT UNSIGNED DEFAULT 0,
  bathrooms TINYINT UNSIGNED DEFAULT 0,
  base_price DECIMAL(10,2) NOT NULL,
  min_stay_nights TINYINT UNSIGNED DEFAULT 1,
  is_active TINYINT(1) DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NULL DEFAULT NULL,
  FOREIGN KEY (property_id) REFERENCES properties(id) ON DELETE CASCADE
);

-- media
CREATE TABLE media (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  property_id INT UNSIGNED NOT NULL,
  unit_id INT UNSIGNED NULL,
  file_path VARCHAR(255) NOT NULL,
  alt_text VARCHAR(160) NULL,
  is_cover TINYINT(1) DEFAULT 0,
  sort_order SMALLINT UNSIGNED DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (property_id) REFERENCES properties(id) ON DELETE CASCADE,
  FOREIGN KEY (unit_id) REFERENCES units(id) ON DELETE SET NULL
);

-- pricing rules (seasonal/DoW)
CREATE TABLE pricing_rules (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  unit_id INT UNSIGNED NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  day_of_week SET('1','2','3','4','5','6','7') NULL, -- 1=Mon...7=Sun
  price DECIMAL(10,2) NOT NULL,
  min_stay_nights TINYINT UNSIGNED NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (unit_id) REFERENCES units(id) ON DELETE CASCADE
);

-- blackout / manual blocks
CREATE TABLE blocks (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  unit_id INT UNSIGNED NOT NULL,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  reason VARCHAR(160) NULL,
  created_by INT UNSIGNED,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (unit_id) REFERENCES units(id) ON DELETE CASCADE,
  FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE SET NULL
);

-- customers & bookings
CREATE TABLE customers (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  first_name VARCHAR(80), last_name VARCHAR(80),
  email VARCHAR(160), phone VARCHAR(40),
  notes TEXT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bookings (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  unit_id INT UNSIGNED NOT NULL,
  customer_id INT UNSIGNED NOT NULL,
  check_in DATE NOT NULL,
  check_out DATE NOT NULL,
  nights SMALLINT UNSIGNED NOT NULL,
  guests TINYINT UNSIGNED NOT NULL,
  status ENUM('pending','confirmed','cancelled','checked_in','checked_out','refunded')
         NOT NULL DEFAULT 'pending',
  subtotal DECIMAL(10,2) NOT NULL,
  discounts DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  taxes DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  total DECIMAL(10,2) NOT NULL,
  currency CHAR(3) NOT NULL DEFAULT 'USD',
  payment_ref VARCHAR(120) NULL,
  meta JSON NULL,                            -- special requests, extras
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NULL DEFAULT NULL,
  FOREIGN KEY (unit_id) REFERENCES units(id) ON DELETE CASCADE,
  FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE,
  INDEX (unit_id, check_in, check_out)
);

-- coupons (optional)
CREATE TABLE coupons (
  id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  code VARCHAR(40) UNIQUE NOT NULL,
  type ENUM('percent','fixed') NOT NULL,
  value DECIMAL(10,2) NOT NULL,
  valid_from DATE NULL, valid_to DATE NULL,
  max_redemptions INT UNSIGNED NULL,
  redemptions INT UNSIGNED NOT NULL DEFAULT 0,
  is_active TINYINT(1) DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- simple audit trail
CREATE TABLE audit_logs (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  user_id INT UNSIGNED,
  entity VARCHAR(50), entity_id INT UNSIGNED,
  action VARCHAR(30),                         -- create/update/delete/status_change
  before_json JSON NULL,
  after_json JSON NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

# 5) Booking & Availability Logic

* A unit is **available** if the requested date range does **not** intersect any **bookings (confirmed|checked\_in)** or **blocks**.
* Price = base\_price or overridden by first matching **pricing\_rule** (date range + optional day\_of\_week). Apply **min\_stay** rule failure → block booking with error.
* Compute nights = (check\_out − check\_in).
* Optional **coupon**: validate window, active status, and remaining redemptions.

# 6) URL Structure / Routes

**Public**

* `/` Home
* `/properties` (paginated, filters via query string)
* `/property/{slug}` (details, gallery, availability widget)
* `/availability?unit_id=..&check_in=YYYY-MM-DD&check_out=YYYY-MM-DD` (JSON)
* `/booking/start?unit_id=..&check_in=..&check_out=..`
* `/booking/review` (POST: guest details)
* `/booking/confirm` (POST: persist, email)
* `/contact` (POST email to admin)

**Admin (/admin)**

* `/admin/login`, `/admin/logout`
* `/admin/dashboard`
* `/admin/properties` (CRUD)
* `/admin/units` (CRUD)
* `/admin/media` (upload/delete, set cover)
* `/admin/pricing` (CRUD)
* `/admin/blocks` (CRUD)
* `/admin/bookings` (list, view, edit status)
* `/admin/customers` (list, view)
* `/admin/coupons` (CRUD)
* `/admin/users` (CRUD, role assignment)
* `/admin/settings` (brand, SMTP, timezone, currency)

**API (JSON)**

* `/api/availability`
* `/api/pricing/quote`
* `/api/bookings` (POST create; GET show if needed)
* Require CSRF token for POSTs from admin UI.

# 7) Folder Structure

```
/app
  /Controllers
    FrontController.php
    BookingController.php
    Admin/
      AuthController.php
      DashboardController.php
      PropertiesController.php
      ...
  /Models
    BaseModel.php
    Property.php, Unit.php, Booking.php, ...
  /Services
    PricingService.php
    AvailabilityService.php
    Mailer.php
    Auth.php
  /Helpers
    functions.php
/config
  config.php            # constants, DB creds via env
  smtp.php
/public
  index.php             # front controller for public
  admin.php             # front controller for admin
  /assets
    /css/app.css        # precompiled Tailwind
    /js/app.js
    /uploads            # media (protect via rules)
  /.htaccess
/views
  /layouts
  /public
  /admin
/vendor                 # composer (PHPMailer)
/storage
  /logs
```

# 8) Tailwind Setup

* Develop locally with Node/Tailwind JIT, output a single `app.css`.
* Commit `/public/assets/css/app.css`, **do not** compile on server.
* Use minimal custom components for cards, tables, forms, modals.

# 9) Security

* CSRF tokens on all POST/PUT/DELETE (store token in session, verify on submit)
* Input validation + output escaping (htmlspecialchars)
* Parameterized queries (PDO prepared statements)
* Role-based authorization checks in each admin route
* Brute-force throttle on `/admin/login` (e.g., 5 tries / 15 minutes / IP)
* File uploads: restrict MIME/size, randomize filename, store outside web root if possible; generate web-safe derivatives
* `.htaccess` to deny direct script execution in uploads

**Example `.htaccess` in `/public`:**

```apache
RewriteEngine On
# Force index routers
RewriteCond %{REQUEST_URI} !^/assets/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ admin.php [QSA,L]

# Security headers (add more in server/cPanel if available)
Header set X-Content-Type-Options "nosniff"
Header set X-Frame-Options "SAMEORIGIN"
Header set Referrer-Policy "strict-origin-when-cross-origin"
```

If you keep one entry point for public and another for admin, ensure admin routes dispatch only from `admin.php` with its own middleware.

# 10) Config & Env

Create `/config/config.php` (not web-accessible):

```php
<?php
return [
  'app_name' => 'Acme Stays',
  'base_url' => 'https://example.com',
  'admin_base' => 'https://example.com/admin',
  'db' => [
    'host' => 'localhost',
    'name' => 'dbname',
    'user' => 'dbuser',
    'pass' => 'dbpass',
    'charset' => 'utf8mb4',
  ],
  'timezone' => 'Indian/Maldives',
  'currency' => 'USD',
  'smtp' => [
    'host' => 'smtp.example.com',
    'port' => 587,
    'user' => 'no-reply@example.com',
    'pass' => '***',
    'secure' => 'tls',
    'from_email' => 'no-reply@example.com',
    'from_name' => 'Acme Stays',
  ],
];
```

# 11) Emails

* **On booking confirmed** (customer copy + admin copy)
* **Admin alerts** (failed payment, new enquiry)
* Use PHPMailer with SMTP; templates in `/views/emails`.

# 12) Admin UX Requirements

* Clean Tailwind admin theme (cards, data tables with search & pagination)
* Date pickers for check-in/out, pricing rules, blocks
* Image uploader with drag-drop and reordering
* Calendar: per-unit monthly view (availability & price overlay)
* Export bookings CSV

# 13) Payments (Phase 2 toggle)

* Strategy: create payment\_intents; on success → set `bookings.status='confirmed'`, store `payment_ref`
* Webhook endpoint `/payment/webhook` to update status asynchronously

# 14) Deployment (Namecheap)

1. Create DB & user in cPanel; grant privileges.
2. Upload code to `public_html/` (or map `public` to web root if using addon domain).
3. Move `/app` and `/config` one level above web root if possible; otherwise protect via `.htaccess`.
4. Set file permissions (644 files, 755 dirs; `/public/uploads` writable).
5. Update `/config/config.php` with production creds.
6. Import SQL schema.
7. Create initial **superadmin** user (seed script or manual INSERT).
8. Verify SMTP via test email page in `/admin/settings`.

# 15) Performance

* Page output caching for property lists and details (invalidate on CRUD)
* Optimized image derivatives (e.g., 400/800/1600px)
* DB indexes: `(property_id)`, `(unit_id, check_in, check_out)`, filtered fields used in search

# 16) Logging & Backups

* DB backups via cPanel cron (daily, keep 7)
* App logs to `/storage/logs/app.log`
* Audit changes in `audit_logs`

# 17) Coding Standards

* Namespaced classes, PSR-4 autoload (Composer)
* Controllers return View or JSON; Models encapsulate queries; Services for business rules
* One responsibility per file; no inline SQL inside views

# 18) Acceptance Criteria (MVP)

* Public browsing, search, property detail with gallery
* Accurate availability & pricing for a unit with at least one seasonal rule
* End-to-end booking (pending → confirmed), confirmation emails
* Admin CRUD for properties, units, media, pricing rules, blocks, bookings
* Role-based access working
* Deployed and functioning on Namecheap with HTTPS

---

## Seed Commands (quick start)

* After schema import, create a superadmin:

```sql
INSERT INTO users (role_id, name, email, password_hash)
VALUES (1, 'Owner', 'owner@example.com', '{PUT_PASSWORD_HASH_HERE}');
-- Generate in PHP: password_hash('StrongPass!234', PASSWORD_DEFAULT)
```

---

If any constraint on shared hosting forces a change (e.g., web root cannot point to `/public`), keep **index.php/admin.php** in root and adjust include paths, while protecting sensitive folders via `.htaccess` deny rules.
