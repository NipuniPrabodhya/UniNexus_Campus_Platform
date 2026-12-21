# UniNexus - Campus Platform

### Individual Contribution | User Management & Campus E-Commerce

A full-stack web application developed using the MERN stack as part of the UniNexus academic group project.

This repository showcases my individual implementation of the User Management and Campus E-Commerce components, including user authentication, profile management, administrative controls, marketplace operations, shopping cart functionality, and AI-assisted chat integration.

## Project Overview

UniNexus was designed as a centralized digital platform for university students to support campus-related services and interactions.

This repository specifically contains my individual contribution to the original group project. It does not represent the complete group implementation.

The implemented components enable students to manage their accounts, browse marketplace products, create product listings, and participate in campus-based commerce.

![UniNexus Home Page](./screenshots/UniNexus_Home.png)

## Individual Contribution

My responsibilities focused on the design, development, and integration of the following components:

### User Management

- User registration and username-based authentication.
- JWT-based authentication and authorization.
- Role-based access for students and administrators.
- User profile management.
- Profile image customization.
- Password reset functionality for demonstration purposes.
- Account activation and deactivation.
- Seller ratings and trust score calculation.

### Campus E-Commerce

- Campus marketplace for buying and selling products.
- Product creation and management.
- Product categorization.
- Detailed product information.
- Product image management.
- Product view tracking.
- Shopping cart functionality.
- Order management.
- Seller ratings and product availability tracking.

### Administration

- Administrative dashboard.
- Registered user management.
- User information and role management.
- Account status management.
- Role-based access control.

### AI Integration

- Google Gemini API integration.
- AI-assisted chat functionality.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt.js |
| API Communication | REST API, Axios |
| Routing | React Router |
| AI Integration | Google Gemini API |
| Development Tools | VS Code, npm, Nodemon |
| Version Control | Git, GitHub |

## Application Screenshots

### Campus Marketplace

Marketplace interface for browsing products available within the university community.

![Campus Marketplace](./screenshots/UniNexus_Marketplace.png)

### Product Details

Detailed product information, pricing, descriptions, images, and seller information.

![Product Details](./screenshots/UniNexus_Product_Details.png)

### Shopping Cart

Shopping cart interface for managing selected marketplace products.

![Shopping Cart](./screenshots/UniNexus_Cart.png)

### Product Management

Interface for managing personal marketplace product listings.

![Product Management](./screenshots/UniNexus_Product_Management.png)

### User Profile

Personal account interface for viewing and updating user information.

![User Profile](./screenshots/UniNexus_Profile.png)

### Admin Dashboard

Administrative interface for managing registered users, roles, and account statuses.

![Admin Dashboard](./screenshots/UniNexus_Admin_Dashboard.png)

## System Architecture

## System Architecture

The application follows a three-tier client-server architecture, where the React frontend communicates with the Node.js and Express.js backend through RESTful APIs. MongoDB provides persistent storage for user, product, and order data.

```text
┌───────────────────────────────┐
│       Presentation Layer      │
│    React.js, JavaScript, CSS  │
└───────────────┬───────────────┘
                │
          REST API / Axios
                │
                ▼
┌───────────────────────────────┐
│       Application Layer       │
│     Node.js + Express.js      │
│                               │
│  • User Authentication        │
│  • User Management            │
│  • Product Management         │
│  • Cart & Order Management    │
│  • AI Chat Integration        │
└───────────────┬───────────────┘
                │
             Mongoose
                │
                ▼
┌───────────────────────────────┐
│          Data Layer           │
│           MongoDB             │
│                               │
│  • Users                      │
│  • Products                   │
│  • Orders                     │
└───────────────────────────────┘
```

The architecture separates the user interface, application logic, and database operations to support maintainability and future enhancements.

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
- Google Gemini API key (optional)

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

Create a `.env` file inside the backend directory.

```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Replace the placeholder values with your own configuration.

Do not commit the `.env` file or sensitive credentials to version control.

### 4. Start the Backend

```bash
npm run dev
```

Backend URL: http://localhost:5000

### 5. Install and Start the Frontend

Open a separate terminal from the project root.

```bash
cd frontend
npm install
npm start
```

Frontend URL: http://localhost:3000

## Demo Data

The repository includes a database seeding script that generates sample user accounts and marketplace products for demonstration purposes.

Run the following command from the project root:

```bash
node backend/scripts/seed.js
```

> Warning: The seed script deletes existing user and product records. Run it only against a dedicated demonstration database.

### Demo Login Credentials

| Role | Username | Password |
|---|---|---|
| Administrator | admin | 1234 |
| Student | student1 | 1234 |
| Student | student2 | 1234 |

These credentials are intended for local demonstration only.

## API Overview

| Endpoint | Description |
|---|---|
| `/api/auth` | Authentication and user management |
| `/api/products` | Marketplace product operations |
| `/api/orders` | Order management |
| `/api/chat` | AI-assisted chat functionality |

## Learning Outcomes

- Full-stack application development using the MERN stack.
- RESTful API development and integration.
- Database modeling and management.
- User authentication and role-based authorization.
- E-commerce application development.
- Frontend and backend integration.
- Collaborative software development using Git and GitHub.

## Future Enhancements

- Real-time notifications.
- Online payment integration.
- Improved product image storage.
- Enhanced marketplace search and filtering.
- Production-ready password recovery.
- Enhanced registration security and server-side role assignment.
- Automated testing and cloud deployment.

## Project Context

- Project Type: Academic Group Project
- Repository Scope: Individual Contribution
- Implemented Components: User Management and Campus E-Commerce
- Development Stack: MERN
- Purpose: Academic development and portfolio demonstration

The complete group project is not included in this repository.

---

UniNexus - Connecting Students Through a Unified Campus Platform.
