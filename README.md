# E-Commerce Website

<p align="center">
  <img src="template/images/amazona.jpg" alt="E-Commerce Website" width="700"/>
</p>

<h3 align="center">A Full-Stack E-Commerce Application Built with the MERN Stack</h3>

<p align="center">
  A feature-rich online shopping platform with product browsing, secure authentication, shopping cart, order management, payment integration, seller functionality, and an admin dashboard.
</p>

---

## Project Overview

This project is a full-stack e-commerce web application inspired by modern online shopping platforms. It provides customers with an intuitive shopping experience while allowing administrators and sellers to manage products, orders, and users.

The application is developed using the **MERN stack (MongoDB, Express.js, React.js, and Node.js)**, with Redux for frontend state management and Socket.IO for real-time customer support.

## Key Features

### Customer Features
- **User Authentication:** Register, sign in, and securely manage user profiles.
- **Product Browsing:** Explore products with images, descriptions, prices, and ratings.
- **Product Search:** Search products by name.
- **Advanced Filtering:** Filter products by category, price range, and customer rating.
- **Product Sorting:** Sort products by newest arrivals, price, and ratings.
- **Product Reviews:** Submit ratings and reviews for products.
- **Shopping Cart:** Add products, update quantities, and remove items.
- **Checkout Process:** Complete shipping address and payment selection steps.
- **Google Maps Integration:** Select a shipping location using Google Maps.
- **Order Management:** Place orders, view order details, and track payment and delivery status.
- **Order History:** Access previously placed orders.
- **Real-Time Support:** Communicate with administrators through live chat.

### Admin Features
- **Admin Dashboard:** View sales, order statistics, user counts, and product category charts.
- **Product Management:** Create, update, and delete products.
- **Order Management:** View customer orders, delete orders, and update delivery status.
- **User Management:** View, edit, and delete user accounts.
- **Access Control:** Restrict administrative functionality to authorized users.
- **Customer Support:** View online customers and respond to messages.

### Seller Features
- **Seller Profiles:** Display seller information and store details.
- **Seller Product Management:** Manage products associated with a seller.
- **Seller Order Management:** View orders associated with the seller.
- **Top Sellers:** Display top-rated sellers on the home page.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| State Management | Redux, Redux Thunk |
| Routing | React Router DOM |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| API Communication | Axios, REST APIs |
| Real-Time Communication | Socket.IO |
| Payment Integration | PayPal |
| Maps Integration | Google Maps API |
| Charts | React Google Charts |
| File Upload | Multer |
| Development Tools | ESLint, Nodemon, Git, GitHub |

## Application Screens

The repository includes sample product images in `frontend/public/images/`. You can add actual application screenshots to this section as the project evolves.

<p align="center">
  <img src="frontend/public/images/p1.jpg" alt="Sample Product 1" width="180"/>
  <img src="frontend/public/images/p2.jpg" alt="Sample Product 2" width="180"/>
  <img src="frontend/public/images/p3.jpg" alt="Sample Product 3" width="180"/>
</p>

## Project Structure

```text
E-commerce/
│
├── backend/
│   ├── models/
│   │   ├── orderModel.js
│   │   ├── productModel.js
│   │   └── userModel.js
│   │
│   ├── routers/
│   │   ├── orderRouter.js
│   │   ├── productRouter.js
│   │   ├── uploadRouter.js
│   │   └── userRouter.js
│   │
│   ├── data.js
│   ├── server.js
│   └── utils.js
│
├── frontend/
│   ├── public/
│   │   └── images/
│   │
│   ├── src/
│   │   ├── actions/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── reducers/
│   │   ├── screens/
│   │   ├── App.js
│   │   ├── index.js
│   │   ├── index.css
│   │   └── store.js
│   │
│   └── package.json
│
├── template/
│   ├── images/
│   ├── index.html
│   └── style.css
│
├── uploads/
│
├── .eslintrc.js
├── .gitignore
├── package.json
└── Procfile
```

## Run Locally

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Anuradha011/E-commerce.git

cd E-commerce
```

### 2. Install Backend Dependencies

From the project root directory, run:

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add the following configuration:

```env
MONGODB_URL=mongodb://localhost/amazona
JWT_SECRET=your_secret_key
PORT=5000

PAYPAL_CLIENT_ID=your_paypal_client_id
GOOGLE_API_KEY=your_google_maps_api_key

MAILGUN_API_KEY=your_mailgun_api_key
MAILGUN_DOMIAN=your_mailgun_domain
```

**Configuration notes:**
- `MONGODB_URL`: MongoDB connection string. You can use a local MongoDB instance or MongoDB Atlas.
- `JWT_SECRET`: Secret key used to sign and verify authentication tokens.
- `PORT`: Backend server port. Defaults to `5000`.
- `PAYPAL_CLIENT_ID`: PayPal client ID required for payment integration.
- `GOOGLE_API_KEY`: Google Maps API key used for address selection.
- Mailgun variables are used for order confirmation email functionality.

Keep your actual credentials private. Do not commit your `.env` file to GitHub.

### 4. Set Up MongoDB

You can configure either a local MongoDB database or MongoDB Atlas.

**Option A: Local MongoDB**

1. Download and install [MongoDB Community Server](https://www.mongodb.com/try/download/community).
2. Start your MongoDB service.
3. Set the connection string in your `.env` file:

```env
MONGODB_URL=mongodb://localhost/amazona
```

**Option B: MongoDB Atlas**

1. Create an account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Create a new database cluster.
3. Configure your database user and network access.
4. Copy your database connection string.
5. Update `MONGODB_URL` in your `.env` file.

### 5. Start the Backend Server

From the project root directory:

```bash
npm start
```

The backend server will run at:

```text
http://localhost:5000
```

### 6. Install and Start the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend

npm install

npm start
```

The React application will start at:

```text
http://localhost:3000
```

The frontend is configured to communicate with the backend running on port `5000`.

## Seed Sample Users and Products

The project provides API endpoints to populate the MongoDB database with sample users and products.

### 1. Seed Sample Users

Open the following URL in your browser:

```text
http://localhost:5000/api/users/seed
```

This creates the sample user accounts, including the seller and administrator accounts defined in the project's seed data.

### 2. Seed Sample Products

After creating the sample users, open:

```text
http://localhost:5000/api/products/seed
```

This creates the sample products in the database and associates them with an existing seller.

**Important:** Seed endpoints are intended for development and testing. Do not expose them publicly in a production deployment.

## Admin Login

Once the sample users have been created:

1. Open the application:

```text
http://localhost:3000/signin
```

2. Sign in using the administrator credentials defined in `backend/data.js`.
3. After successful authentication, access the administrative features from the application navigation.

## Available API Routes

The backend provides REST API routes for the application's main operations.

| Route | Description |
|---|---|
| `/api/users` | User management |
| `/api/users/signin` | User authentication |
| `/api/users/register` | User registration |
| `/api/users/top-sellers` | Retrieve top sellers |
| `/api/products` | Product listing and management |
| `/api/products/categories` | Retrieve product categories |
| `/api/orders` | Order management |
| `/api/orders/mine` | Retrieve current user's orders |
| `/api/orders/summary` | Retrieve dashboard statistics |
| `/api/uploads` | Upload product images |
| `/api/config/paypal` | Retrieve PayPal client configuration |
| `/api/config/google` | Retrieve Google Maps API configuration |

## Build for Production

To create an optimized frontend production build, run the following command from the project root:

```bash
npm run build
```

The generated frontend build is stored in:

```text
frontend/build/
```

The Express backend is configured to serve the production frontend build and API routes from the same server.

To run the backend in production:

```bash
npm start
```

Make sure your production environment has the required environment variables and a reachable MongoDB database.

## Deployment

The repository includes a `Procfile` for deployment platforms that support Procfile-based application startup.

```text
web: node --experimental-modules backend/server.js
```

Configure the required environment variables on your hosting platform before deploying.

## Future Improvements

- Add automated testing for frontend and backend functionality.
- Improve application security and API validation.
- Add additional payment gateway options.
- Improve product recommendations and personalization.
- Enhance the user interface and mobile responsiveness.

## About the Developer

**Anuradha Pradhan**

- GitHub: [Anuradha011](https://github.com/Anuradha011)
- Project Repository: [E-Commerce Website](https://github.com/Anuradha011/E-commerce)

---

<p align="center">
  Developed with ❤️ using the MERN Stack.
</p>
