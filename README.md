# Kerides - Ride Sharing Application

A comprehensive ride-sharing platform built with a modern tech stack, featuring separate backend and frontend applications with support for both users and drivers.

## 📋 Project Overview

Kerides is a full-stack ride-sharing application that connects users and drivers. The platform includes user authentication, real-time booking management, driver verification, vehicle management, and rating systems.

### Key Features

- **User Management**: User registration, authentication, and profile management
- **Driver Management**: Driver registration, verification, and profile management
- **Vehicle Management**: Driver vehicle registration and management
- **Booking System**: Real-time booking creation, status updates, and cancellation
- **Rating System**: User and driver rating after completed rides
- **Authentication**: JWT-based authentication with role-based access control
- **AWS S3 Integration**: Document and image storage
- **Location Services**: Map integration for ride tracking
- **Error Handling**: Comprehensive global exception and validation filters

## 🏗️ Project Structure

```
kerides/
├── backend/                 # NestJS Backend Application
│   ├── src/
│   │   ├── auth/           # Authentication module (JWT, strategies)
│   │   ├── user/           # User management module
│   │   ├── driver/         # Driver management module
│   │   ├── booking/        # Booking management module
│   │   ├── common/         # Shared utilities, guards, filters, middleware
│   │   ├── schemas/        # Mongoose database schemas
│   │   ├── app.module.ts   # Main application module
│   │   └── main.ts         # Application entry point
│   ├── test/               # E2E tests
│   ├── package.json        # Backend dependencies
│   └── tsconfig.json       # TypeScript configuration
│
├── frontend/                # React + Vite Frontend Application
│   ├── src/
│   │   ├── components/     # Reusable React components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API services and authentication
│   │   ├── routes/         # Routing configuration
│   │   ├── assets/         # Images and static files
│   │   ├── App.tsx         # Main app component
│   │   └── main.tsx        # Entry point
│   ├── public/             # Public static assets
│   ├── package.json        # Frontend dependencies
│   └── vite.config.ts      # Vite configuration
│
├── .gitignore              # Git ignore configuration
└── README.md               # This file
```

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: NestJS
- **Language**: TypeScript
- **Database**: MongoDB (with Mongoose)
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Class Validator
- **Testing**: Jest
- **File Storage**: AWS S3
- **Linting**: ESLint
- **Code Formatting**: Prettier

### Frontend
- **Framework**: React 18+
- **Build Tool**: Vite
- **Language**: TypeScript
- **Styling**: CSS
- **HTTP Client**: Axios (via api.tsx)
- **Linting**: ESLint
- **Package Manager**: npm

## 📦 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- MongoDB (local or cloud)
- AWS S3 account (optional, for file storage)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory with the following variables:
```
# Database
MONGO_URI=mongodb://your_mongo_connection_string

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRATION=7d

# AWS S3
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_S3_BUCKET_NAME=your_bucket_name
AWS_REGION=your_aws_region

# Server
PORT=3000
NODE_ENV=development
```

4. Run the development server:
```bash
npm run start:dev
```

The backend will be available at `http://localhost:3000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the frontend directory with API configuration:
```
VITE_API_URL=http://localhost:3000
```

4. Run the development server:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

## 🚀 Running the Application

### Development Mode

**Terminal 1 - Backend:**
```bash
cd backend
npm run start:dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

### Production Build

**Backend:**
```bash
cd backend
npm run build
npm run start:prod
```

**Frontend:**
```bash
cd frontend
npm run build
```

## 🧪 Testing

### Backend Tests

Run unit tests:
```bash
cd backend
npm run test
```

Run E2E tests:
```bash
cd backend
npm run test:e2e
```

### Frontend Testing

Currently, test configuration can be added as needed using Jest or Vitest.

## 📚 API Documentation

The backend provides REST API endpoints organized by modules:

### Authentication Endpoints
- `POST /auth/register` - User registration
- `POST /auth/login` - User login
- `POST /auth/refresh` - Refresh JWT token

### User Endpoints
- `GET /user/:id` - Get user profile
- `PATCH /user/:id` - Update user profile
- `DELETE /user/:id` - Delete user account

### Driver Endpoints
- `POST /driver/register` - Driver registration
- `GET /driver/:id` - Get driver profile
- `PATCH /driver/:id` - Update driver profile

### Vehicle Endpoints
- `POST /driver/vehicle` - Add vehicle
- `GET /driver/vehicle/:id` - Get vehicle details
- `PATCH /driver/vehicle/:id` - Update vehicle
- `DELETE /driver/vehicle/:id` - Delete vehicle

### Booking Endpoints
- `POST /booking` - Create booking
- `GET /booking/:id` - Get booking details
- `PATCH /booking/:id/status` - Update booking status
- `POST /booking/:id/rate` - Rate booking/driver

## 🔐 Authentication

The application uses JWT-based authentication:

1. User registers/logs in and receives a JWT token
2. Token is stored in localStorage on the client
3. Token is sent in the `Authorization` header for protected routes
4. Backend validates token using JWT strategy
5. Role-based access control is enforced using guards

## 🗄️ Database Schema

The application uses MongoDB with the following main collections:

- **users**: User accounts and profiles
- **drivers**: Driver information and documents
- **vehicles**: Driver vehicles
- **bookings**: Ride bookings
- **ratings**: User and driver ratings
- **admins**: Administrator accounts

## 📝 Code Quality

- **ESLint**: Enforces code style and quality standards
- **Prettier**: Automatic code formatting
- **TypeScript**: Static type checking
- **Jest**: Unit and E2E testing framework

## 🤝 Contributing

1. Clone the repository
2. Create a feature branch
3. Make your changes
4. Commit with clear messages
5. Push to your branch
6. Create a Pull Request

## 📄 Environment Variables

Never commit `.env` files. Create a `.env.example` for reference:

**Backend .env.example:**
```
MONGO_URI=mongodb://localhost:27017/kerides
JWT_SECRET=your_secret_key
JWT_EXPIRATION=7d
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET_NAME=kerides-bucket
AWS_REGION=us-east-1
PORT=3000
NODE_ENV=development
```

**Frontend .env.example:**
```
VITE_API_URL=http://localhost:3000
```

## 🐛 Troubleshooting

### Backend won't start
- Check if MongoDB is running
- Verify `.env` file is correctly configured
- Check if port 3000 is available

### Frontend can't connect to backend
- Ensure backend is running on the correct port
- Verify `VITE_API_URL` in frontend `.env`
- Check browser console for CORS errors

### Database connection errors
- Verify MongoDB connection string
- Check MongoDB service is running
- Ensure network access is allowed

## 📦 Deployment

### Backend Deployment

Can be deployed to services like:
- Heroku
- AWS EC2
- DigitalOcean
- Railway
- Vercel (with serverless adapter)

### Frontend Deployment

Can be deployed to services like:
- Vercel
- Netlify
- AWS S3 + CloudFront
- GitHub Pages
- Heroku

## 📞 Support

For issues and questions, please create an issue in the GitHub repository.

## 📄 License

This project is proprietary and all rights are reserved.

## 👥 Team

**Project**: Kerides - Ride Sharing Platform

---

**Last Updated**: December 2025

For more information, visit the GitHub repository: https://github.com/sourabhoncode/kerides.git
