# 🥐 Sellora – Full Stack Bakery E-commerce Platform

Sellora is a full-stack bakery e-commerce platform that provides customers with a smooth online shopping experience and gives administrators complete control over products, categories, customers, and orders.

The platform features separate customer and admin interfaces, secure authentication, role-based access control, dynamic product and category management, Stripe payment integration, and automated newsletter notifications.

## ✨ Features

### 🛍️ Customer Website

- Browse bakery products through a dynamic navigation menu.
- Explore parent, child, and nested product categories.
- View products automatically updated from the admin dashboard.
- Register and log in to a personal account.
- Place orders using Stripe payment integration.
- View personal order history.
- Subscribe to newsletters for product updates.

### ⚙️ Admin Dashboard

- Secure authentication and role-based authorization.
- Separate access permissions for administrators and customers.
- Protected admin routes to prevent unauthorized access.
- Create and manage parent and child categories.
- Organize products using nested category structures.
- Add and manage products with:
  - Product name
  - Parent category
  - Child category
  - Product description
  - Price
- View customer information, including names, email addresses, and roles.
- Access customer order history.

### 📧 Newsletter & Email Notifications

- Collect newsletter subscriptions.
- Send product announcement emails to newsletter subscribers.
- Notify subscribers when new products are added.
- Nodemailer integration for email delivery.

### 💳 Payment Integration

- Stripe integration for online payment processing.

### ☁️ Image Management

- Cloudinary integration for image management.
- Multer for handling file uploads.

## 🛠️ Tech Stack

| Category         | Technologies               |
| ---------------- | -------------------------- |
| Frontend         | React.js, React Router DOM |
| Styling          | Tailwind CSS               |
| Build Tool       | Vite                       |
| Backend          | Node.js, Express.js        |
| Database         | MongoDB, Mongoose          |
| Authentication   | JWT, bcryptjs              |
| HTTP Requests    | Axios                      |
| Payments         | Stripe                     |
| Image Management | Cloudinary, Multer         |
| Email Services   | Nodemailer                 |

## 📁 Project Structure

```text
Sellora/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── index.js
│   ├── package.json
│   └── ...
│
└── README.md
```

_Note: Simplified project structure. Actual folders may vary._

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js
- npm
- MongoDB database
- Stripe account
- Cloudinary account
- Email service credentials

### 1. Clone the Repository

```bash
git clone https://github.com/Procoderrs/Sellora.git
cd Sellora
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory and configure the required environment variables.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

STRIPE_SECRET_KEY=your_stripe_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

EMAIL_USER=your_email
EMAIL_PASS=your_email_app_password
```

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will provide a local development URL in the terminal.

_Important: Environment variable names and values must match the actual application configuration. Configure the frontend API URL to point to your backend._

## 🔒 Authentication & Authorization

Sellora implements role-based access control to separate administrative and customer functionality.

- JWT-based user authentication.
- Password hashing with bcryptjs.
- Role-based authorization.
- Protected admin routes.
- Restricted admin access for regular customers.

## 🌐 Deployment

The frontend and backend applications are deployed.

The application uses Vercel-related deployment support packages in its backend dependencies.

## 👩‍💻 Developer

**Zeenat Riaz**

GitHub: [Procoderrs](https://github.com/Procoderrs)

Project Repository: [Sellora](https://github.com/Procoderrs/Sellora)

---

_Sellora – Bringing bakery shopping online with dynamic product management, secure access control, and integrated payments._
