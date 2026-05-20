# Architecture Improvement Suggestions — ShopFlow
**Date:** 2026-05-20
**Total suggestions:** 8

---

## ⚡ Quick Wins (< 2 hours each)

### Suggestion #1: Extract `Order` status transitions to a state machine
**Priority:** High | **Effort:** ~1 hour | **Impact:** Maintainability + Bug prevention

**Problem:**
`app/models/order.rb` lines 67–89 contain manual status transition logic with `if/elsif` chains. Invalid transitions (e.g., going from `shipped` back to `pending`) are not prevented.

**Current code:**
```ruby
# app/models/order.rb
def transition_to(new_status)
  if new_status == "paid" && status == "processing"
    update(status: new_status)
  elsif new_status == "fulfilled" && status == "paid"
    update(status: new_status)
  # ... 6 more elsif branches
  else
    errors.add(:status, "invalid transition")
  end
end
```

**Suggested refactor:**
```ruby
# Gemfile
gem "aasm"

# app/models/order.rb
include AASM

aasm column: :status do
  state :pending, initial: true
  state :processing, :paid, :fulfilled, :shipped, :delivered, :cancelled, :refunded

  event :process do
    transitions from: :pending, to: :processing
  end

  event :pay do
    transitions from: :processing, to: :paid
    after { OrderConfirmationMailerJob.perform_later(self) }
  end

  event :fulfill do
    transitions from: :paid, to: :fulfilled
  end

  event :ship do
    transitions from: :fulfilled, to: :shipped
    after { ShippingNotificationJob.perform_later(self) }
  end

  event :cancel do
    transitions from: [:pending, :processing], to: :cancelled
  end
end
```

**Why this matters:**
Eliminates invalid state transitions at the model level. The `after` callbacks on events make side effects explicit and easy to find.

---

### Suggestion #2: Replace Paperclip with Active Storage
**Priority:** High | **Effort:** ~2 hours | **Impact:** Future-proofing

**Problem:**
`app/models/product.rb` line 5 uses `has_attached_file` from Paperclip, which was deprecated in 2018 and is no longer maintained.

**Current code:**
```ruby
# app/models/product.rb
has_attached_file :featured_image, styles: { thumb: "100x100>", medium: "400x400>" }
validates_attachment_content_type :featured_image, content_type: /\Aimage\/.*\z/
```

**Suggested refactor:**
```ruby
# app/models/product.rb
has_one_attached :featured_image
has_many_attached :gallery_images

# For image variants, use Active Storage variants:
# In views: image_tag product.featured_image.variant(resize_to_limit: [400, 400])
```

**Migration steps:**
1. Run `rails active_storage:install && rails db:migrate`
2. Replace model declarations
3. Update views to use `image_tag` with variants
4. Run `PaperclipToActiveStorageMigration` to copy existing files

---

## 📅 This Sprint (2–8 hours each)

### Suggestion #3: Extract payment logic into a dedicated service
**Priority:** High | **Effort:** ~4 hours | **Impact:** Testability + Separation of concerns

**Problem:**
`app/controllers/orders_controller.rb` lines 23–67 contain 45 lines of Stripe API calls, error handling, and order creation mixed together. This is impossible to unit test without hitting the Stripe API.

**Current code:**
```ruby
# app/controllers/orders_controller.rb
def create
  @order = Order.new(order_params)
  @order.user = current_user

  begin
    payment_intent = Stripe::PaymentIntent.create(
      amount: @order.total_cents,
      currency: "usd",
      payment_method: params[:payment_method_id],
      confirm: true
    )
    @order.stripe_payment_intent_id = payment_intent.id
    @order.status = "paid"
    @order.save!
    Cart.find_by(user: current_user)&.destroy
    OrderMailer.confirmation(@order).deliver_now
    redirect_to @order
  rescue Stripe::CardError => e
    flash[:error] = e.message
    redirect_to checkout_path
  end
end
```

**Suggested refactor:**
```ruby
# app/services/orders/create_order.rb
class Orders::CreateOrder
  def initialize(user:, cart:, payment_method_id:, shipping_address_id:)
    @user = user
    @cart = cart
    @payment_method_id = payment_method_id
    @shipping_address_id = shipping_address_id
  end

  def call
    ActiveRecord::Base.transaction do
      order = build_order
      payment = charge_stripe(order)
      order.update!(stripe_payment_intent_id: payment.id, status: :paid)
      @cart.destroy!
      OrderConfirmationMailerJob.perform_later(order)
      { success: true, order: order }
    end
  rescue Stripe::CardError => e
    { success: false, error: e.message }
  rescue ActiveRecord::RecordInvalid => e
    { success: false, error: e.message }
  end

  private

  def build_order
    Order.create!(
      user: @user,
      shipping_address_id: @shipping_address_id,
      order_items: @cart.items.map { |i| OrderItem.new(product: i.product, quantity: i.quantity, price_cents: i.product.price_cents) },
      total_cents: @cart.total_cents
    )
  end

  def charge_stripe(order)
    Stripe::PaymentIntent.create(
      amount: order.total_cents,
      currency: "usd",
      payment_method: @payment_method_id,
      confirm: true
    )
  end
end

# app/controllers/orders_controller.rb — now just 8 lines
def create
  result = Orders::CreateOrder.new(
    user: current_user,
    cart: current_cart,
    payment_method_id: params[:payment_method_id],
    shipping_address_id: params[:shipping_address_id]
  ).call

  result[:success] ? redirect_to(result[:order]) : flash_error_and_redirect(result[:error])
end
```

**Why this matters:**
The service is now fully unit testable with a Stripe mock. The controller drops from 45 lines to 8. Error handling is centralized in one place.

---

### Suggestion #4: Add query object for product search
**Priority:** Medium | **Effort:** ~3 hours | **Impact:** Maintainability + Performance

**Problem:**
Product filtering logic is duplicated across `ProductsController#index` and `Api::ProductsController#index` with slightly different implementations.

**Suggested refactor:**
```ruby
# app/queries/products_query.rb
class ProductsQuery
  def initialize(scope = Product.active)
    @scope = scope
  end

  def call(params = {})
    @scope
      .then { |s| params[:category_id].present? ? s.where(category_id: params[:category_id]) : s }
      .then { |s| params[:q].present? ? s.where("name ILIKE ?", "%#{params[:q]}%") : s }
      .then { |s| params[:min_price].present? ? s.where("price_cents >= ?", params[:min_price].to_i * 100) : s }
      .then { |s| params[:max_price].present? ? s.where("price_cents <= ?", params[:max_price].to_i * 100) : s }
      .then { |s| params[:in_stock] == "true" ? s.in_stock : s }
      .order(sort_column(params[:sort]))
  end

  private

  def sort_column(sort)
    case sort
    when "price_asc"  then { price_cents: :asc }
    when "price_desc" then { price_cents: :desc }
    when "newest"     then { created_at: :desc }
    else { name: :asc }
    end
  end
end

# Usage in any controller:
@products = ProductsQuery.new.call(params).page(params[:page]).per(24)
```

---

## 🗓 Planned Refactors (1–3 days each)

### Suggestion #5: Introduce a caching layer for product catalog
**Priority:** Medium | **Effort:** ~1 day | **Impact:** Performance at scale

The product catalog is read-heavy and rarely changes. Introducing fragment caching and a Redis-backed low-level cache would reduce database load significantly at scale.

```ruby
# config/environments/production.rb
config.cache_store = :redis_cache_store, { url: ENV["REDIS_URL"] }

# app/views/products/_product.html.erb
<% cache product do %>
  <!-- product card markup -->
<% end %>

# app/controllers/products_controller.rb
def index
  @categories = Rails.cache.fetch("categories", expires_in: 1.hour) do
    Category.active.includes(:products).to_a
  end
end
```

---

### Suggestion #6: Migrate to background job for inventory management
**Priority:** Medium | **Effort:** ~1 day | **Impact:** Reliability

Stock decrements currently happen synchronously during checkout. Under concurrent load, two users can purchase the last item simultaneously due to a race condition.

```ruby
# Fix with database-level locking:
def decrement_stock!(product, quantity)
  product.with_lock do
    raise InsufficientStockError if product.stock_count < quantity
    product.decrement!(:stock_count, quantity)
  end
end
```
