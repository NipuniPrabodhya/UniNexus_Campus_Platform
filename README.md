# UniNexus - Campus Platform

A full-stack campus platform developed using the MERN stack to provide university students with a centralized digital environment for campus commerce, user account management, and AI-assisted interactions.

UniNexus enables students to buy and sell products within their university community while providing administrators with tools to manage users and monitor platform activity.

## Project Overview

UniNexus is an academic software development project designed to simplify campus-based digital interactions. The platform integrates a student marketplace, user authentication, product management, shopping cart functionality, seller ratings, and administrative controls into a unified web application.



## Key Features

### User Management

- User registration and username-based authentication.
- Role-based access for students and administrators.
- User profile management and profile image customization.
- Password reset functionality.
- Account activation and deactivation.
- Seller ratings and trust score calculation.

### Campus Marketplace

- Browse products listed by university community members.
- View detailed product information.
- Create and manage product listings.
- Organize products by category.
- Track product views and availability.
- Shopping cart and order management functionality.

### Administration

- Centralized administrative dashboard.
- View and manage registered users.
- Update user information and roles.
- Activate or deactivate user accounts.
- Restrict administrative operations through role-based authorization.

### AI Integration

- Google Gemini API integration for AI-assisted chat functionality.

## Technology Stack

| Category          | Technologies                     |
| ----------------- | -------------------------------- |
| Frontend          | React.js, JavaScript, CSS        |
| Backend           | Node.js, Express.js              |
| Database          | MongoDB, Mongoose                |
| Authentication    | JSON Web Token (JWT), bcrypt.js  |
| API Communication | REST API, Axios                  |
| Routing           | React Router                     |
| AI Integration    | Google Gemini API                |
| Development Tools | Visual Studio Code, npm, Nodemon |
| Version Control   | Git, GitHub                      |

## System Architecture

The application follows a client-server architecture in which the React frontend communicates with the Express backend through RESTful APIs. MongoDB provides persistent storage for application data.

```text
React Frontend
      |
      | REST API / Axios
      v
Node.js + Express.js Backend
      |
      | Mongoose
      v
MongoDB Database
```

## Application Screenshots

### 1. Campus Marketplace

A centralized marketplace where students can explore products available within the university community.



### 2. Product Details

Detailed product information, including descriptions, pricing, product images, and seller information.



### 3. Shopping Cart

Shopping cart interface for managing selected marketplace products.



### 4. Product Management

Product management interface for creating and maintaining marketplace listings.



### 5. User Profile

Personal profile interface for viewing and updating user account information.



### 6. Admin Dashboard

Administrative interface for managing registered users, account roles, and account statuses.



## Project Structure

```text
UniNexus_Campus_Platform/
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   │   └── seed.js
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
├── screenshots/
├── .gitignore
└── README.md
```

## Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git
- Google Gemini API key (optional, for AI functionality)

### 1. Clone the Repository

```bash
git clone https://github.com/NipuniPrabodhya/UniNexus_Campus_Platform.git
cd UniNexus_Campus_Platform
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Replace the placeholder values with your own configuration. Do not commit environment variables or credentials to version control.

### 4. Start the Backend

```bash
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

### 5. Install and Start the Frontend

Open a separate terminal from the project root.

```bash
cd frontend
npm install
npm start
```

The frontend runs at:

```text
http://localhost:3000
```

## Demo Data

The project includes a database seeding script containing sample user accounts and marketplace products for local development and demonstration.

Run the following command from the project root:

```bash
node backend/scripts/seed.js
```

**Warning:** The seed script deletes existing user and product records before inserting sample data. Use it only with a dedicated development or demonstration database.

### Demo Accounts

| Role          | Username | Password |
| ------------- | -------- | -------- |
| Administrator | admin    | 1234     |
| Student       | student1 | 1234     |
| Student       | student2 | 1234     |

These accounts are intended for local demonstration purposes only.

## API Overview

| Endpoint        | Description                        |
| --------------- | ---------------------------------- |
| `/api/auth`     | Authentication and user management |
| `/api/products` | Marketplace product operations     |
| `/api/orders`   | Order management                   |
| `/api/chat`     | AI-assisted chat functionality     |

## Individual Contribution

Contributed to the development of the User Management and Campus E-Commerce components, focusing on user authentication, account management, marketplace functionality, product management, and frontend-backend integration.

## Learning Outcomes

- Full-stack web application development using the MERN stack.
- RESTful API design and integration.
- MongoDB database modeling and operations.
- User authentication and role-based authorization.
- E-commerce functionality and product management.
- Collaborative software development using Git and GitHub.

## Future Enhancements

- Real-time notifications.
- Enhanced marketplace search and filtering.
- Secure online payment integration.
- Improved product image storage.
- Production-ready password recovery.
- Automated testing and cloud deployment.

## Project Status

Academic full-stack web application developed for learning and demonstration purposes.

---

**UniNexus – Connecting Students Through a Unified Campus Platform.**
