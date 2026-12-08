# Prostore

Prostore is a full-stack e-commerce application built with Next.js that allows users to browse products, manage shopping carts, place orders, and complete purchases through integrated payment providers. Authenticated users can manage their profiles, view order history, and submit product reviews. Administrators can manage products, customers, and orders through a dedicated admin dashboard.

This project demonstrates modern full-stack e-commerce development using Next.js App Router, Server Actions, Prisma ORM, PostgreSQL, authentication, and third-party payment integrations.

---

## 🌐 Live Demo

🔗 https://prostore-app-one.vercel.app/

### Demo Account

**Customer**

- Email: `demo@example.com`
- Password: `demo123`

Use this account to explore the storefront, shopping cart, checkout, and order history. Payments are for demonstration only.

The demo account has customer-level access and does not include admin permissions.

### Test Payments

Payments on this demo are for testing only. Do not enter real payment details.

**Stripe**

- Card number: `4242 4242 4242 4242`
- Expiry: Any future date
- CVC: Any 3 digits
- Email: Enter a validly formatted email address

**PayPal**

- PayPal checkout uses the PayPal Sandbox.
- Use a PayPal Sandbox personal test account to complete a test payment.

---

## 📸 Screenshots

Screenshots below can showcase the key user flows of the application.

- Home Page – Featured products and newest arrivals
  ![Home Page](./docs/screenshots/home.png)

- Product Listing – Product catalogue and search
  ![Product Listing](./docs/screenshots/product-listing.png)

- Product Detail – Product information and reviews
  ![Product Detail](./docs/screenshots/product-detail.png)

- Shopping Cart – Cart items and order summary
  ![Shopping Cart](./docs/screenshots/shopping-cart.png)

- Checkout – Shipping address and payment selection
  ![Shipping Address](./docs/screenshots/shipping-address.png)

  ![Payment Method](./docs/screenshots/payment-method.png)

  ![Order Detail](./docs/screenshots/order-detail.png)

- Admin Dashboard – Store management
  ![Admin Dashboard](./docs/screenshots/admin-dashboard.png)

---

## 🧩 Core Features

### 🛍️ Product Discovery (Public)

- Browse featured products and newest arrivals
- View product details and image galleries
- Search products
- Browse products by category
- View product ratings and customer reviews
- Deal countdown and promotional sections

### 🛒 Shopping Cart & Checkout

- Add products to shopping cart
- Update product quantities and remove items
- Persistent shopping cart using session cookies
- Automatically associate guest carts with user accounts after sign-in
- Calculate item totals, shipping costs, taxes, and order totals
- Multi-step checkout process
- Shipping address management
- Multiple payment options

### 💳 Payment Integration

- PayPal Checkout integration
- Stripe payment integration
- Cash on Delivery option
- Stripe webhook handling for payment confirmation
- Automatic order payment status updates

### 🔐 User Account Features (Authenticated)

- User registration and sign-in
- Credential-based authentication
- Profile management
- Shipping address management
- Order history
- Order details and payment status
- Submit product reviews

### ⚙️ Admin Dashboard (Admin Only)

- Admin dashboard and overview
- Create, edit, and delete products
- Manage product inventory and pricing
- Manage customer accounts
- Manage customer roles
- View and manage orders
- Update order delivery status

### 📧 Notifications & File Uploads

- Purchase receipt emails using Resend
- Customizable React Email templates
- Product image uploads using UploadThing
- Authenticated image upload authorization

---

## 🔐 Authentication & Authorization

Prostore uses NextAuth.js (Auth.js) with the Credentials Provider to authenticate users using email and password.

The Credentials Provider handles the authentication flow, while the application's authorization logic validates user credentials. NextAuth manages authenticated user sessions, and the Prisma Adapter connects NextAuth to the PostgreSQL database through Prisma ORM to persist and retrieve authentication-related information.

Prisma provides the database interface, while PostgreSQL stores user records and other authentication-related data.

### Authentication

- Credentials-based authentication (email and password)
- Password hashing and verification using bcrypt
- JWT-based session strategy
- 30-day session expiration
- User role information included in the session

### Authorization

Protected routes include:

- `/shipping-address`
- `/payment-method`
- `/place-order`
- `/profile`
- `/user/*`
- `/order/*`
- `/admin/*`

The application uses authentication middleware to restrict access to protected routes.

Administrative functionality is restricted to users with the appropriate role.

---

## 🏗 Application Architecture & Data Flow

### Architecture Overview

Prostore is built as a full-stack Next.js App Router application, combining frontend rendering and backend functionality within a unified framework.

The application follows a server-centric architecture:

- Next.js App Router for routing and page composition
- React Server Components for server-side rendering
- Server Actions for backend operations and data mutations
- NextAuth.js for authentication and session management
- Prisma ORM for database access
- PostgreSQL (Neon) for relational data persistence
- API Route Handlers for payment webhooks and file uploads

This architecture provides centralized business logic, server-side data access, and secure handling of authenticated operations.

### Database Design

The application uses PostgreSQL with Prisma ORM to manage relational data and enforce relationships between users, products, shopping carts, orders, and reviews.

**Core Models**

- **User** – User information, authentication details, roles, addresses, and account relationships
- **Product** – Product details, categories, brands, images, pricing, stock, and ratings
- **Cart** – Shopping cart items, session identifiers, and calculated totals
- **Order** – Customer orders, shipping information, payment information, and fulfillment status
- **OrderItem** – Products and quantities associated with individual orders
- **Review** – Customer ratings and written product reviews
- **Account** – Authentication provider account information
- **Session** – User session information
- **VerificationToken** – Authentication verification tokens

The database uses foreign-key relationships and cascading deletion where appropriate.

Product prices, cart totals, and order amounts are stored using PostgreSQL Decimal fields to support accurate financial calculations.

Prisma Client is configured with the Neon serverless adapter to connect to the PostgreSQL database.

### Server Action Flow

Most application mutations follow a consistent server-side workflow:

1. Validate incoming data using Zod schemas
2. Verify authentication and authorization when required
3. Perform database operations through Prisma
4. Revalidate relevant pages and cached data
5. Return results or redirect the user

This approach keeps sensitive business logic on the server while maintaining a responsive user experience.

---

## 🔄 Example Feature Flow: Shopping & Checkout

1. User browses products on the storefront
2. User selects a product and adds it to the shopping cart
3. Cart information is stored and associated with a session identifier
4. User signs in or creates an account
5. Existing guest cart is transferred to the authenticated account
6. User enters shipping information
7. User selects a payment method (PayPal, Stripe, or Cash on Delivery)
8. Order is created with the selected products and calculated totals
9. Payment is processed through the selected provider, where applicable
10. Payment confirmation updates the order status
11. Purchase receipt email is sent through Resend

This flow demonstrates session-based cart management, authentication, relational database operations, payment integration, and automated email notifications.

---

## 🛠 Tech Stack

### Frontend

- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui
- Radix UI
- Lucide React
- React Hook Form
- Zod
- Recharts
- Sonner (toast notifications)
- next-themes (theme management)

### Backend

- Next.js Server Actions
- Next.js API Route Handlers
- NextAuth.js (Auth.js v5)
- Prisma ORM
- PostgreSQL (Neon)
- bcrypt-ts-edge
- Zod (data validation)

### Payment & Third-Party Services

- PayPal Checkout
- Stripe Payments
- UploadThing (image storage)
- Resend (transactional emails)
- React Email (email templates)

### Testing & Development

- Jest
- ts-jest
- ESLint
- TypeScript

---

## ⚙️ Environment Variables

Create a `.env` file in the project root and configure the following environment variables.

### Database

```env
DATABASE_URL=<neon-postgresql-connection-string>
```

### Application

```env
NEXT_PUBLIC_APP_NAME=Prostore
NEXT_PUBLIC_APP_DESCRIPTION=A modern ecommerce store built with Next.js
NEXT_PUBLIC_SERVER_URL=http://localhost:3000
```

### Optional Application Configuration

```env
LATEST_PRODUCTS_LIMIT=4
PAGE_SIZE=12
PAYMENT_METHODS=PayPal, Stripe, CashOnDelivery
DEFAULT_PAYMENT_METHOD=PayPal
USER_ROLES=admin, user
```

### Authentication (NextAuth)

```env
NEXTAUTH_SECRET=<nextauth-secret>
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_URL_INTERNAL=http://localhost:3000
```

- `NEXTAUTH_SECRET`: Secret used to encrypt and sign authentication tokens and session data.
- `NEXTAUTH_URL`: Canonical URL of the application, used by NextAuth for authentication callbacks and redirects.
- `NEXTAUTH_URL_INTERNAL`: Optional internal URL used by NextAuth for server-side requests. Generally not required for a standard Vercel deployment.

### PayPal

```env
PAYPAL_API_URL=https://api-m.sandbox.paypal.com
PAYPAL_CLIENT_ID=<paypal-client-id>
PAYPAL_APP_SECRET=<paypal-app-secret>
```

For production, use the PayPal production API endpoint and production credentials.

### UploadThing

Configure the following credentials for the UploadThing integration:

```env
UPLOADTHING_TOKEN=<uploadthing-token>
UPLOADTHING_SECRET=<uploadthing-secret>
UPLOADTHING_APPID=<uploadthing-app-id>
```

### Stripe

```env
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=<stripe-publishable-key>
STRIPE_SECRET_KEY=<stripe-secret-key>
STRIPE_WEBHOOK_SECRET=<stripe-webhook-secret>
```

Use Stripe test-mode credentials during development and testing. Switch to live-mode credentials when processing real payments in production.

### Resend

```env
RESEND_API_KEY=<resend-api-key>
SENDER_EMAIL=<verified-sender-email>
```

The sender email address must be verified with Resend.

### Production Deployment (Vercel)

When deploying to Vercel, configure the environment variables under **Project Settings → Environment Variables**.

Update the following variables for production:

| Variable                 | Production Value                                       |
| ------------------------ | ------------------------------------------------------ |
| `NEXT_PUBLIC_SERVER_URL` | URL of the deployed backend API server                 |
| `NEXTAUTH_URL`           | Public URL of the deployed Next.js application         |
| `NEXTAUTH_URL_INTERNAL`  | Generally not required for standard Vercel deployments |

Use the appropriate production credentials and endpoints for PayPal, Stripe, UploadThing, and Resend.

After changing environment variables in Vercel, redeploy the application for the changes to take effect.

**Important:** Never commit your `.env` file or expose secret keys in client-side code or public repositories. Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser and should never contain sensitive information.

### Deployment

The application can be deployed on Vercel.

Configure the environment variables under:

Vercel Project Settings → Environment Variables

Use production credentials for payment providers and configure the Stripe webhook endpoint to point to the deployed application's webhook route:

`/api/webhooks/stripe`

---

## 🚀 Getting Started (Local Development)

### Prerequisites

- Node.js (20+ recommended)
- npm
- PostgreSQL database (Neon recommended)
- PayPal Developer account (if testing PayPal)
- Stripe account (if testing Stripe)
- UploadThing account (for image uploads)
- Resend account (for transactional emails)

### Installation

Clone the repository:

```bash
git clone https://github.com/ahung1709/prostore-app.git

cd prostore-app
```

Install dependencies:

```bash
npm install
```

Configure the environment variables in `.env`.

Generate the Prisma Client:

```bash
npx prisma generate
```

Apply database migrations:

```bash
npx prisma migrate dev
```

Start the development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

### Available Scripts

| Command              | Description                              |
| -------------------- | ---------------------------------------- |
| `npm run dev`        | Start the development server             |
| `npm run build`      | Build the application for production     |
| `npm run start`      | Start the production server              |
| `npm run lint`       | Run ESLint                               |
| `npm run test`       | Run Jest tests                           |
| `npm run test:watch` | Run Jest in watch mode                   |
| `npm run email`      | Start the React Email development server |

---

## 🧪 Testing

The project uses Jest and ts-jest for automated testing.

Current test coverage includes PayPal-related functionality:

- Generate PayPal access tokens
- Create PayPal checkout orders
- Simulate payment capture responses

Run tests using:

```bash
npm test
```

To run tests continuously during development:

```bash
npm run test:watch
```

---

## 🎯 What This Project Demonstrates

- Full-stack e-commerce application development
- Modern Next.js App Router architecture
- Server Components and Server Actions
- Authentication and role-based authorization
- Relational database design using PostgreSQL
- Prisma ORM and Neon serverless database integration
- Session-based shopping cart management
- Complete e-commerce checkout workflow
- Third-party payment gateway integration (PayPal and Stripe)
- Stripe webhook and payment status handling
- Image storage integration using UploadThing
- Transactional email integration using Resend
- Form validation and data integrity using Zod
- Automated testing using Jest
- Responsive user interface development

---

## 📄 License

This project is intended for educational and portfolio purposes.
