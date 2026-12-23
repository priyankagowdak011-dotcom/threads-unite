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

## 12. Development Approach and Tools

### Development Approach
- Follow an incremental, module-by-module development approach.
- Complete and test each module before integrating it.
- Use Laravel MVC architecture to separate models, views and controllers.
- Use database migrations to manage schema changes.
- Use Git branches and commits to track development progress.
- Test role permissions and order workflows throughout development.

### Development Tools
- Visual Studio Code: Code editor.
- Ubuntu WSL: Development environment.
- PHP and Laravel: Backend development.
- Composer: PHP dependency management.
- MariaDB: Relational database.
- Blade, HTML, Tailwind CSS and JavaScript: User interface.
- Vite and npm: Frontend asset management.
- Git and GitHub: Version control and source code hosting.

## 13. Risk Register and Mitigation

| Risk | Possible Impact | Mitigation |
|---|---|---|
| Technology stack not confirmed | Rework may be required | Obtain mentor/client approval before expanding implementation |
| Mixed-designer cart handling unclear | Incorrect order routing | Confirm order splitting rules before checkout development |
| Unauthorized data access | Exposure of designer or buyer data | Implement role-based authorization and ownership checks |
| Invalid product images | Upload failures or security issues | Validate file type, size and storage permissions |
| Stock changes during checkout | Overselling products | Use database transactions and stock validation |
| Notification method unclear | Designers may miss new orders | Confirm notification requirements |
| Hosting limitations | Deployment delays | Verify PHP, database and image storage support before Week 6 |

## 14. Client Clarification Questions

1. Is Laravel 13 with MariaDB acceptable, or must we follow the supplied Next.js, Node.js and PostgreSQL stack?
2. If a buyer purchases products from multiple designers, should the system create one main order with separate designer orders?
3. Which order statuses should designers be allowed to update?
4. Should designers receive email notifications, dashboard notifications, or both?
5. Are there any required product image formats and upload size limits?
6. Will the client provide hosting, domain and deployment credentials?
7. What administrative permissions are expected for the marketplace administrator?
8. Should stock be reduced immediately when the buyer confirms the order?

## 15. Deployment Timeline

- Weeks 2–5: Architecture and core marketplace development.
- Week 6: Initial live deployment and designer dashboard.
- Week 7: Integration testing and acceptance criteria verification.
- Week 8: Final delivery, documentation and demonstration.

The live marketplace is not yet deployed. Deployment is planned for Week 6.

## 16. Week 2 Completion Status

- Laravel and PHP environment verified.
- MariaDB connection and existing migrations verified.
- Project structure and dependencies reviewed.
- Proposed application architecture documented.
- Database relationships and business rules documented.
- Development tools and approach documented.
- Risks, mitigations and client questions documented.

Technology stack approval remains pending.
Marketplace features and live deployment remain future milestones.
