# ThreadsUnite – Week 2 Architecture Plan

## 1. Project Overview
ThreadsUnite is a multi-designer fashion marketplace.
Designers manage their products and orders, while buyers
browse products and place orders.

## 2. Proposed Technology Stack
- Backend: Laravel 13 and PHP 8.5
- Database: MariaDB
- Frontend: Laravel Blade, HTML, Tailwind CSS and JavaScript
- Build tool: Vite
- Version control: Git and GitHub
- Development environment: Ubuntu WSL and VS Code

Note: This stack is provisional until mentor/client approval.
The supplied ShopNest requirements specify a different stack.

## 3. User Roles
### Buyer
- Register and log in.
- Browse products and view product details.
- Add products to the shopping cart.
- Confirm orders without online payment.

### Designer
- Register and maintain a designer profile.
- Add, edit and manage own products.
- Upload product images.
- View and manage orders containing own products.

### Admin
- Manage users and designer accounts.
- Manage product categories.
- Monitor marketplace activity.

## 4. Main Application Modules
1. Authentication and role management.
2. Designer profile management.
3. Category management.
4. Product management and image uploads.
5. Product browsing and search.
6. Shopping cart.
7. Checkout and order creation.
8. Designer-specific order management.
9. Admin management.

## 5. Proposed Database Structure
- users: account details and user roles.
- designer_profiles: designer shop information.
- categories: product categories and parent categories.
- products: product details, price, stock and designer ownership.
- carts: buyer cart records.
- cart_items: products and quantities in each cart.
- orders: buyer's overall order.
- designer_orders: designer-specific portions of an order.
- order_items: products, quantities and prices belonging to designer orders.

The final schema will be reviewed before implementation.

## 6. Main Order Workflow
1. Buyer browses available products.
2. Buyer adds products from one or more designers to cart.
3. Buyer confirms the order.
4. The application validates product availability and stock.
5. The application creates the overall buyer order.
6. Items are grouped into designer-specific orders.
7. Each designer can view and manage only their own orders.

No real payment gateway is included in the MVP.

## 7. Security and Validation
- Secure password hashing and authentication.
- Role-based access control.
- Designers can manage only their own products.
- Designers can access only their own orders.
- Validate product prices, quantities and stock.
- Validate uploaded image types and sizes.
- Protect order creation against invalid or insufficient stock.

## 8. Week 2 Risks and Open Questions
- Confirm whether Laravel and MariaDB are acceptable.
- Confirm how mixed-designer carts should be split into orders.
- Confirm designer order status workflow.
- Confirm whether order notifications are email or dashboard-based.
- Confirm image storage and deployment hosting.
- Define admin responsibilities and permissions.

## 9. Implementation Roadmap
- Week 2: Architecture and environment setup.
- Week 3: Designer registration and product listing.
- Week 4: Buyer browsing, cart and checkout.
- Week 5: Order creation and designer routing.
- Week 6: Designer dashboard and deployment.
- Week 7: Integration and testing.
- Week 8: Final delivery and demonstration.

## 10. Current Status
Architecture proposed. Existing Laravel environment and
initial database migrations are verified. Marketplace
features are not yet implemented.

## 11. Database Relationships and Business Rules

### Relationships
- A user can have one designer profile.
- A designer profile can own many products.
- A category can contain many products and child categories.
- A buyer can have one active cart and many orders.
- A cart can contain many cart items.
- Each cart item references one product.
- An order belongs to one buyer.
- An order can contain multiple designer orders.
- Each designer order belongs to one designer profile.
- Each designer order contains multiple order items.
- Each order item references a product.

### Important Business Rules
- Product ownership is linked to the designer profile.
- Order items retain the product price at purchase time.
- Stock availability is checked during order confirmation.
- Order creation and stock updates use a database transaction.
- Designers can access only their own products and orders.
- Admin privileges must not be assigned through public registration.
- No online payment gateway is required for the MVP.
