# ShopFlow — Technical Documentation
**Generated:** 2026-05-20
**Rails version:** 7.0.4 | **Ruby version:** 3.1.2

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Data Models](#2-data-models)
3. [API Endpoints](#3-api-endpoints)
4. [Services & Business Logic](#4-services--business-logic)
5. [Background Jobs](#5-background-jobs)
6. [External Integrations](#6-external-integrations)

---

## 1. Architecture Overview

ShopFlow is a multi-tenant e-commerce platform built on Rails 7 with a PostgreSQL database. It follows standard MVC conventions with service objects for complex business operations. The frontend uses Hotwire (Turbo + Stimulus) for reactive UI without a separate JavaScript framework.

**Tech stack:**
- **Backend:** Ruby 3.1.2, Rails 7.0.4
- **Database:** PostgreSQL 14 with Active Record
- **Frontend:** Hotwire (Turbo 7, Stimulus 3), Tailwind CSS
- **Authentication:** Devise + Pundit (role-based authorization)
- **Background jobs:** Sidekiq with Redis
- **File storage:** Active Storage → AWS S3
- **Payments:** Stripe (charges + webhooks)
- **Search:** Basic LIKE queries (migration to pg_search recommended)
- **Email:** Action Mailer → SendGrid

---

## 2. Data Models

### User
**Table:** `users`
**Purpose:** Represents both customers and admin staff. Role-based access via `role` enum.

| Column | Type | Description |
|--------|------|-------------|
| id | integer | Primary key |
| email | string | Unique, used for login |
| role | integer | `0=customer`, `1=staff`, `2=admin` |
| first_name | string | — |
| last_name | string | — |
| phone | string | Optional, used for SMS notifications |
| created_at | datetime | — |

**Associations:**
- `has_many :orders` — all orders placed by this user
- `has_one :cart` — current shopping cart (created on registration)
- `has_many :addresses` — saved shipping addresses

**Key methods:**
- `full_name` — returns `"#{first_name} #{last_name}"`
- `admin?` — returns `role == "admin"`
- `active_cart` — returns current cart or creates one

---

### Product
**Table:** `products`
**Purpose:** Sellable items in the catalog. Supports multiple variants (size, color).

| Column | Type | Description |
|--------|------|-------------|
| id | integer | Primary key |
| name | string | Display name |
| slug | string | URL-friendly identifier, unique |
| description | text | Rich text (Action Text) |
| price_cents | integer | Price stored in cents to avoid float errors |
| status | integer | `0=draft`, `1=active`, `2=archived` |
| category_id | integer | FK → categories |
| stock_count | integer | Available inventory |

**Associations:**
- `belongs_to :category`
- `has_many :variants`
- `has_many :order_items`
- `has_one_attached :featured_image` (Active Storage)
- `has_many_attached :gallery_images` (Active Storage)

**Scopes:**
- `active` — `where(status: :active)`
- `in_stock` — `where("stock_count > 0")`
- `by_category(id)` — filters by category

**Key methods:**
- `price` — returns `price_cents / 100.0`
- `available?` — `active? && stock_count > 0`

---

### Order
**Table:** `orders`
**Purpose:** Represents a completed purchase. Created from a Cart during checkout.

| Column | Type | Description |
|--------|------|-------------|
| id | integer | Primary key |
| user_id | integer | FK → users |
| status | integer | See status enum below |
| total_cents | integer | Final total including tax and shipping |
| stripe_payment_intent_id | string | Stripe reference for the payment |
| shipping_address_id | integer | FK → addresses |
| shipped_at | datetime | When the order was marked as shipped |
| notes | text | Optional customer notes |

**Status enum:**
`pending → processing → paid → fulfilled → shipped → delivered → cancelled → refunded`

**Associations:**
- `belongs_to :user`
- `has_many :order_items`
- `belongs_to :shipping_address, class_name: "Address"`

---

## 3. API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/products` | None | List all active products, paginated |
| GET | `/products/:slug` | None | Show product detail page |
| GET | `/cart` | Customer | Show current cart |
| POST | `/cart/items` | Customer | Add item to cart |
| DELETE | `/cart/items/:id` | Customer | Remove item from cart |
| GET | `/checkout` | Customer | Show checkout form |
| POST | `/orders` | Customer | Create order + initiate payment |
| GET | `/orders` | Customer | List user's orders |
| GET | `/orders/:id` | Customer | Show order detail |
| POST | `/webhooks/stripe` | Stripe signature | Handle Stripe payment events |
| GET | `/admin/orders` | Admin | List all orders with filters |
| PATCH | `/admin/orders/:id` | Admin | Update order status |
| GET | `/admin/products` | Admin | Product management |
| POST | `/admin/products` | Admin | Create new product |
| PATCH | `/admin/products/:id` | Admin | Update product |

**Authentication:** All `/admin/*` routes require `role: admin`. Customer routes require any authenticated user. Unauthenticated requests are redirected to `/login`.

---

## 4. Services & Business Logic

### `Orders::CreateOrder`
**Purpose:** Orchestrates the full order creation flow from a cart.
**Location:** `app/services/orders/create_order.rb`

**Input:**
```ruby
Orders::CreateOrder.new(
  cart: Cart,
  user: User,
  shipping_address_id: Integer,
  payment_method_id: String  # Stripe PaymentMethod ID
)
```

**Output:** Returns `{ success: true, order: Order }` or `{ success: false, errors: [] }`

**Side effects:**
- Creates `Order` and `OrderItem` records
- Decrements `stock_count` on each `Product`
- Creates Stripe PaymentIntent
- Enqueues `OrderConfirmationMailerJob`
- Destroys the cart

---

### `Payments::ProcessStripeWebhook`
**Purpose:** Handles incoming Stripe webhook events and updates order status accordingly.
**Location:** `app/services/payments/process_stripe_webhook.rb`

**Handles these events:**
- `payment_intent.succeeded` → transitions order to `paid`
- `payment_intent.payment_failed` → transitions order to `pending`, notifies user
- `charge.refunded` → transitions order to `refunded`

---

## 5. Background Jobs

| Job | Queue | Purpose |
|-----|-------|---------|
| `OrderConfirmationMailerJob` | mailers | Sends order confirmation email to customer |
| `ShippingNotificationJob` | mailers | Sends tracking info when order ships |
| `LowStockAlertJob` | default | Notifies admin when product stock < 5 |
| `SitemapGeneratorJob` | low | Regenerates sitemap daily |

All jobs use Sidekiq with Redis. Retry policy: 3 attempts with exponential backoff.

---

## 6. External Integrations

| Service | Purpose | Credentials |
|---------|---------|-------------|
| Stripe | Payment processing + webhooks | `credentials.stripe` |
| SendGrid | Transactional email delivery | `credentials.sendgrid` |
| AWS S3 | Product image storage | `credentials.aws` |
| Redis | Sidekiq job queue + caching | `REDIS_URL` env var |
