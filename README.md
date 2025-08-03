# E-commerce Backend

This is the backend server for the e-commerce application that handles user authentication, shopping cart management, and order processing.

## Features

- User authentication (register/login)
- User profile management
- Shopping cart functionality
- Order management
- MongoDB integration

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (Make sure MongoDB is running locally or provide a connection string)

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the root directory with the following variables:
```
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_jwt_secret_key
PORT=5000
```

3. Start the server:
```bash
npm start
```

## API Endpoints

### Users
- POST /api/users/register - Register a new user
- POST /api/users/login - Login user
- GET /api/users/profile - Get user profile
- PUT /api/users/profile - Update user profile

### Cart
- GET /api/cart - Get user's cart
- POST /api/cart/add - Add item to cart
- PUT /api/cart/update/:itemId - Update cart item quantity
- DELETE /api/cart/remove/:itemId - Remove item from cart
- DELETE /api/cart/clear - Clear cart

### Orders
- POST /api/orders - Create new order
- GET /api/orders - Get user's orders
- GET /api/orders/:id - Get specific order
- PUT /api/orders/:id/status - Update order status

## Authentication

The API uses JWT (JSON Web Token) for authentication. Include the token in the Authorization header:

```
Authorization: Bearer your_jwt_token
``` 