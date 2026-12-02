# MERN E-Commerce Platform

A full-stack e-commerce application built using the MERN stack with TypeScript. The platform supports role-based access control for administrators, salespersons, and customers, along with product management, image uploads, shopping cart, wishlist, and online payments through Razorpay.

## Live Application

- **Frontend:** https://mern-ecommerce-frontend-194x2xinb-full-stack-9421.vercel.app
- **Backend:** https://mern-ecommerce-3esi.onrender.com
- **API Documentation (Swagger):** https://mern-ecommerce-3esi.onrender.com/api-docs
- **GitHub Repository:** https://github.com/KunwarPratapSinghPramar/mern-ecommerce/tree/main

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Axios

### Backend

- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose
- JSON Web Tokens (JWT)
- bcrypt
- Swagger UI

### Third-Party Services

- **MongoDB Atlas:** Cloud database hosting
- **Cloudinary:** Product image storage and uploads
- **Razorpay:** Online payment processing in test mode
- **Render:** Backend deployment
- **Vercel:** Frontend deployment

## Features

### 1. Authentication and Authorization

- User registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.
- Protected backend routes.

### 2. User Roles

| Feature                             | Admin | Salesperson | Customer |
| ----------------------------------- | ----- | ----------- | -------- |
| Browse products                     | Yes   | Yes         | Yes      |
| Manage all products                 | Yes   | No          | No       |
| Manage own products                 | Yes   | Yes         | No       |
| Manage users and roles              | Yes   | No          | No       |
| View all orders                     | Yes   | No          | No       |
| View orders containing own products | Yes   | Yes         | No       |
| Shopping cart                       | Yes   | Yes         | Yes      |
| Wishlist                            | Yes   | Yes         | Yes      |
| Place orders                        | Yes   | Yes         | Yes      |
| View own order history              | Yes   | Yes         | Yes      |
| View sales statistics               | Yes   | No          | No       |

All sensitive permissions are enforced on the backend, not just through frontend visibility.

### 3. Product Management

- Create, read, update, and delete products.
- Product ownership linked to salesperson accounts.
- Administrators can manage all products.
- Salespersons can manage only their own products.
- Product images uploaded through Cloudinary.
- Product listing and category filtering.
- Search and price filtering.
- Product sorting.

### 4. Shopping Cart

- Add products to cart.
- Update product quantities.
- Remove products from cart.
- View cart contents and totals.

### 5. Wishlist

- Add products to wishlist.
- View saved products.
- Remove products from wishlist.

### 6. Inventory Management

- Inventory-related product management.
- Stock quantity handling.

### 7. Online Payments

- Razorpay test-mode integration.
- Backend payment order creation.
- Payment signature verification.
- Order processing after successful payment verification.
- Cart clearing only after verified payment.

### 8. Order Management

- Customers can view their own order history.
- Administrators can view all orders.
- Salespersons can view orders containing their products.
- Order status and payment status management.

### 9. Admin Dashboard

- Total order count.
- Total paid sales.
- Order counts grouped by status.

### 10. API Documentation

Swagger UI is available at:

https://mern-ecommerce-3esi.onrender.com/api-docs

## Project Structure

```text
mern-ecommerce/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   ├── services/
│   ├── server.ts
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   └── ...
│   ├── package.json
│   └── vite.config.ts
│
├── .gitignore
└── README.md
```

## Local Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB local installation or MongoDB Atlas account
- Cloudinary account
- Razorpay account

### 1. Clone the repository

```bash
git clone https://github.com/KunwarPratapSinghPramar/mern-ecommerce/tree/main
cd mern-ecommerce
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory using `.env.example` as a reference.

Configure the required variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Start the backend development server:

```bash
npm run dev
```

Backend default local address:

http://localhost:5000

Swagger documentation:

http://localhost:5000/api-docs

### 3. Frontend setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Frontend default local address:

http://localhost:5173

## Environment Variables

### Backend

| Variable                | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| `MONGO_URI`             | MongoDB connection string                                         |
| `JWT_SECRET`            | JWT signing secret                                                |
| `CLIENT_URL`            | Allowed frontend origin(s) for CORS                               |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name                                             |
| `CLOUDINARY_API_KEY`    | Cloudinary API key                                                |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret                                             |
| `RAZORPAY_KEY_ID`       | Razorpay key ID                                                   |
| `RAZORPAY_KEY_SECRET`   | Razorpay key secret                                               |
| `PORT`                  | Server port, provided by deployment platform or defaulted locally |

### Frontend

| Variable       | Description                            |
| -------------- | -------------------------------------- |
| `VITE_API_URL` | Backend API base URL, including `/api` |

**Security:** Never commit `.env` files or expose backend secrets in frontend environment variables. Only non-sensitive frontend configuration should use the `VITE_` prefix.

## Deployment

### Backend — Render

- Root directory: `backend`
- Build command: `npm install --include=dev && npm run build`
- Start command: `npm start`
- Configure backend environment variables in Render.

### Frontend — Vercel

- Root directory: `frontend`
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Environment variable: `VITE_API_URL`
- Set the environment variable for Production and redeploy after changes.

Configure `CLIENT_URL` in Render to match the actual production Vercel origin.

## Testing

The application was tested in the deployed production environment.

Testing included:

- User registration and login.
- Role-based access restrictions.
- Product creation and management.
- Product image uploads.
- Cart and wishlist operations.
- Product browsing and filtering.
- Razorpay test payment flow.
- Order creation and order history.
- Salesperson order access.
- Admin dashboard and statistics.
- Frontend-to-backend communication.

## Test Accounts

Add your actual test credentials before submission. Never include real passwords used for personal accounts.

| Role        | Email                        | Password            |
| ----------- | ---------------------------- | ------------------- |
| Admin       | admin@example.com            | Admin@12345         |
| Salesperson | seller.a.test@example.com    | SellerTest123       |
| Customer    | user@example.com             | User@12345          |

## Screenshots

Suggested screenshots:

1. Home page and product listing.
2. Login and registration.
3. Product details.
4. Cart.
5. Wishlist.
6. Admin dashboard.
7. Product management.
8. Salesperson dashboard or order view.
9. Razorpay test payment.
10. Order history.
11. Swagger API documentation.

```

## Git Workflow

The project was developed using Git and GitHub with a feature branch and pull request workflow.

- Feature development on a separate branch.
- Descriptive commits for implementation milestones.
- Pull request from the feature branch into `main`.
- Final changes merged into the main branch.

## Future Improvements

- Additional automated backend and frontend tests.
- Improved search relevance and filtering.
- Production payment gateway activation after completing required merchant verification.
- Enhanced reporting and analytics.
- Additional security and performance optimizations.

## Author

Name: Kunwar Pratap Singh Pramar
Project: MERN E-Commerce Internship Project
GitHub: https://github.com/KunwarPratapSinghPramar/mern-ecommerce/tree/main
```
