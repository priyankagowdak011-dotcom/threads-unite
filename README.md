
# ThreadsUnite – Fashion Designer Marketplace

## Project Overview

ThreadsUnite is a web-based fashion marketplace that connects independent fashion designers with customers.

The platform aims to help designers register, showcase their fashion products and manage customer orders, while buyers can browse products and place orders through a simple shopping experience.

## Project Objectives

- Allow fashion designers to register.
- Enable designers to create and manage product listings with images.
- Allow buyers to browse available products.
- Provide shopping cart and checkout functionality.
- Create orders and route them to the correct designer.
- Provide a designer dashboard for order management.

## Technology Stack

- Backend: Laravel 13
- Programming Language: PHP
- Database: MariaDB / MySQL
- Frontend: HTML, CSS, JavaScript, Blade
- Version Control: Git and GitHub
- Development Environment: Ubuntu (WSL), Visual Studio Code

## Main Modules

1. Designer Registration
2. Designer Profile Management
3. Product and Category Management
4. Product Browsing
5. Shopping Cart
6. Order Creation and Routing
7. Designer Order Management Dashboard

## Illustrative Order Scenario

A buyer adds a kurti priced at ₹899 from Designer A and sandals priced at ₹599 from Designer B.

The cart subtotal is ₹1,498.

When the buyer confirms the order, the planned system will create the relevant order records and route each designer's items to the correct designer.

This is an illustrative planned workflow, not a completed feature.

## Project Setup

### Requirements

- PHP 8.3 or later
- Composer
- MariaDB / MySQL
- Node.js and npm

### Installation

Clone the repository:

```bash
git clone https://github.com/priyankagowdak011-dotcom/threads-unite.git
cd threads-unite
```

Install PHP dependencies:

```bash
composer install
```

Create the environment file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

Configure your database credentials in `.env`, then run:

```bash
php artisan migrate
```

Install frontend dependencies:

```bash
npm install
npm run build
```

Start the development server:

```bash
php artisan serve
```

## Week 1 Progress

- Laravel project created.
- Development environment configured.
- MySQL database created.
- Initial database migrations prepared.
- Git repository initialized.
- Initial project commit created.
- GitHub repository created and connected.
- Default Laravel tests passed.

## Project Status

This project is under development as part of the Full Stack Development Internship at Cynaris Solutions.

The marketplace modules will be developed and tested progressively according to the eight-week project plan.

## Repository

https://github.com/priyankagowdak011-dotcom/threads-unite

## Week 1 - Data Pack Findings

### fullstack_ecommerce_schema.sql

Contains seven tables: users, categories, products,
orders, order_items, cart and reviews.

Supports product catalogues, image references, carts
and basic order creation.

Gaps: No designer roles, designer profiles, product
ownership, designer-specific orders or notifications.
Images are stored as JSON references, but image upload
is not defined. Product variants and address tables
are also missing.

### fullstack_ecommerce_requirements.txt

Contains catalogue, search, cart, checkout, order
management, payments and seller/admin requirements.

Supports buyer shopping flows, product management
and basic order dashboard planning.

Gaps: It describes a different retailer using Next.js,
Node.js and PostgreSQL. It also requires Razorpay,
which conflicts with ThreadsUnite's confirm-order MVP.

### fullstack_ecommerce_api_spec.txt

Contains product, cart, checkout, order, return
and review endpoints.

Supports buyer browsing, cart and order creation.

Gaps: No designer registration, product creation,
image upload, designer-specific order routing,
notifications or designer order status updates.

### Conclusion

The supplied data pack is a generic ShopNest
e-commerce reference, not a complete ThreadsUnite
marketplace specification. It partially supports
the first four acceptance criteria but provides
no deployment instructions.

The ThreadsUnite client brief will guide MVP
development. Stack approval, designer order routing,
notification methods and hosting require clarification.
No real payment gateway will be implemented.

