# Internship Project Implementation Report

## Project Title

**MERN Stack E-Commerce Application with Role-Based Access Control and Online Payment Integration**

## 1. Introduction

The objective of this internship project was to design and develop a full-stack e-commerce application using the MERN stack and TypeScript.

The application provides an online shopping platform where customers can browse products, manage their shopping cart and wishlist, and place orders using online payments.

The system also supports administrators and salespersons with different permissions. Administrators have complete control over the platform, while salespersons can manage their own products and access orders containing those products.

The project demonstrates practical implementation of frontend development, backend API development, database management, authentication, authorization, third-party integrations, version control, and cloud deployment.

## 2. Objectives

The main objectives were:

1. Develop a complete e-commerce application using the MERN stack.
2. Implement authentication and role-based authorization.
3. Design and manage database models using MongoDB and Mongoose.
4. Implement product CRUD operations with ownership restrictions.
5. Integrate Cloudinary for product image uploads.
6. Develop shopping cart and wishlist functionality.
7. Integrate Razorpay for online test payments.
8. Implement order management for customers, salespersons, and administrators.
9. Document backend APIs using Swagger.
10. Manage source code through Git and GitHub.
11. Deploy the frontend and backend using Vercel and Render.

## 3. Technologies Used

| Technology | Purpose                                |
| ---------- | -------------------------------------- |
| React      | Frontend user interface                |
| TypeScript | Static typing and maintainable code    |
| Vite       | Frontend development and build tooling |
| Node.js    | Backend runtime                        |
| Express.js | REST API development                   |
| MongoDB    | Database                               |
| Mongoose   | Database modeling and queries          |
| bcrypt     | Password hashing                       |
| JWT        | Authentication                         |
| Axios      | Frontend API communication             |
| Cloudinary | Image upload and storage               |
| Razorpay   | Payment gateway integration            |
| Swagger    | API documentation                      |
| Git        | Version control                        |
| GitHub     | Repository and pull request management |
| Render     | Backend hosting                        |
| Vercel     | Frontend hosting                       |

## 4. System Architecture

The application follows a client-server architecture.

### Frontend

The React application provides the user interface for customers, salespersons, and administrators. It communicates with the backend using HTTP requests through Axios.

### Backend

The Express application exposes REST APIs for authentication, products, cart, wishlist, inventory, payments, and orders.

Authentication and authorization middleware protect restricted endpoints.

### Database

MongoDB stores user accounts, product information, cart data, wishlist data, and orders.

### External Integrations

- Cloudinary handles product image storage.
- Razorpay handles test-mode payment processing.
- MongoDB Atlas provides the hosted database.

### Deployment

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas

## 5. Implementation Details

### 5.1 Authentication and Authorization

Authentication was implemented using JSON Web Tokens.

Passwords are hashed using bcrypt before being stored in the database.

The backend validates JWTs and identifies the authenticated user. Role-based middleware restricts access to protected routes.

The application supports three roles:

- **Admin:** Full administrative access.
- **Salesperson:** Restricted product and order access based on ownership.
- **Customer:** Shopping and personal order management.

Permissions are enforced on the backend to prevent unauthorized API access.

### 5.2 Database Design

MongoDB and Mongoose were used to define and manage application data.

The main data entities include:

- Users
- Products
- Cart
- Wishlist
- Orders

Product ownership is associated with the salesperson who created the product. Orders contain the information required for order history and role-specific order access.

### 5.3 Product Management

Product CRUD operations were implemented.

Administrators can manage all products, while salespersons can create, update, and delete only their own products.

The application also supports product listing, category filtering, search, price filtering, and sorting.

### 5.4 Cloudinary Integration

Cloudinary was integrated to handle product image uploads.

Uploaded images are stored through Cloudinary, and the resulting image URLs are saved with product records.

This avoids storing uploaded image files directly in the application database.

### 5.5 Shopping Cart

The shopping cart allows users to add products, change quantities, remove products, and view cart totals.

Cart functionality is integrated with the order and payment process.

### 5.6 Wishlist

Users can save products to their wishlist and remove them when no longer needed.

Wishlist data is associated with the relevant user.

### 5.7 Payment Integration

Razorpay was integrated in test mode.

The payment process includes:

1. Requesting payment order creation from the backend.
2. Creating a Razorpay payment order.
3. Completing the payment through the Razorpay checkout flow.
4. Sending payment details to the backend.
5. Verifying the payment signature on the backend.
6. Processing the order only after successful verification.
7. Clearing the cart after verified payment.

The backend performs payment verification rather than relying solely on frontend payment results.

### 5.8 Order Management

Order management supports different access levels:

- Customers can access their own order history.
- Salespersons can view orders containing their products.
- Administrators can access all orders.

Order and payment statuses are maintained for tracking.

### 5.9 Admin Dashboard

A basic administration dashboard was implemented to display:

- Total orders.
- Total paid sales.
- Orders grouped by status.

These statistics provide a basic overview of platform activity.

### 5.10 Swagger API Documentation

Swagger UI was configured to document and test backend API endpoints.

The deployed API documentation is available at:

https://mern-ecommerce-3esi.onrender.com/api-docs

### 5.11 Git and GitHub Workflow

Git was used for source code version control.

A feature branch was used for development, and the completed work was merged into the main branch through a GitHub pull request.

Descriptive commits were used to maintain a development history.

### 5.12 Deployment

The backend was deployed to Render, the frontend to Vercel, and the database was hosted using MongoDB Atlas.

Environment variables were configured separately for frontend and backend deployments.

CORS was configured to allow requests from the deployed frontend origin.

The deployed frontend and backend were tested together to verify API communication.

## 6. Challenges Faced and Solutions

### Challenge 1: Role-Based Access Control

**Problem:** Different users required different permissions for products and orders.

**Solution:** Implemented JWT authentication and backend authorization middleware. Product ownership checks were used to restrict salesperson operations.

### Challenge 2: Product Image Management

**Problem:** Product images needed to be uploaded and accessed without storing files directly in MongoDB.

**Solution:** Integrated Cloudinary and stored image URLs in product records.

### Challenge 3: Payment Verification

**Problem:** Payment completion needed to be verified securely before creating a paid order and clearing the cart.

**Solution:** Implemented backend Razorpay signature verification and performed order processing only after successful verification.

### Challenge 4: MongoDB Atlas Connectivity

**Problem:** Database connectivity required correct connection configuration between the backend and MongoDB Atlas.

**Solution:** Configured the Atlas connection string and tested database connectivity.

### Challenge 5: TypeScript Deployment Build

**Problem:** The deployment build reported missing TypeScript declaration packages for backend dependencies.

**Solution:** Added the required development type packages and configured the deployment build to install development dependencies before compiling TypeScript.

### Challenge 6: Frontend and Backend Deployment

**Problem:** The frontend and backend were hosted on different domains, requiring correct API URL and CORS configuration.

**Solution:** Configured `VITE_API_URL` in Vercel and `CLIENT_URL` in Render. The CORS origin was checked against the actual deployed Vercel domain and corrected to match it exactly.

## 7. Testing and Verification

The application was tested in the deployed production environment.

The following areas were verified:

| Test Area                      | Result |
| ------------------------------ | ------ |
| User registration              | Passed |
| User login                     | Passed |
| JWT authentication             | Passed |
| Role-based authorization       | Passed |
| Product CRUD                   | Passed |
| Product ownership restrictions | Passed |
| Cloudinary image uploads       | Passed |
| Product browsing and filtering | Passed |
| Shopping cart                  | Passed |
| Wishlist                       | Passed |
| Razorpay test payment          | Passed |
| Payment verification           | Passed |
| Customer order history         | Passed |
| Salesperson order access       | Passed |
| Admin order access             | Passed |
| Admin statistics               | Passed |
| Swagger documentation          | Passed |
| Frontend-backend communication | Passed |
| Production deployment          | Passed |

## 8. Project Deliverables

The completed project deliverables include:

1. GitHub source code repository.
2. Deployed frontend application.
3. Deployed backend API.
4. MongoDB Atlas database integration.
5. Swagger API documentation.
6. README documentation.
7. Internship implementation report.

## 9. Limitations and Future Enhancements

The following improvements can be considered in future development:

- Add comprehensive automated unit and integration tests.
- Improve search relevance and filtering accuracy.
- Enable live Razorpay payments after merchant account verification and production configuration.
- Add more detailed sales reporting if required.
- Improve application monitoring and error logging.
- Introduce additional security and performance optimizations.

The current Razorpay integration is configured for test-mode transactions.

## 10. Conclusion

The internship project successfully demonstrates the development and deployment of a full-stack e-commerce application using the MERN stack and TypeScript.

The project covers frontend development, backend API creation, database modeling, authentication, role-based access control, product management, image uploads, cart and wishlist functionality, payment integration, order management, API documentation, Git workflow, and cloud deployment.

The production application was tested, and the main functional requirements were verified.

This project provided practical experience in building, integrating, testing, and deploying a real-world full-stack web application.

## 11. Project Links

- **GitHub Repository:** https://github.com/KunwarPratapSinghPramar/mern-ecommerce/tree/main
- **Frontend:** https://mern-ecommerce-frontend-194x2xinb-full-stack-9421.vercel.app
- **Backend:** https://mern-ecommerce-3esi.onrender.com
- **Swagger Documentation:** https://mern-ecommerce-3esi.onrender.com/api-docs
