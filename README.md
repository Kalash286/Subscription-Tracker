# SubTrack — Personal Subscription & Expense Tracker

## 1. Project Name and Description
**SubTrack (Subscription Tracker)** is a full-stack MERN web application designed to help users manage, track, and monitor all their recurring monthly and annual subscriptions (such as Netflix, Spotify, Amazon Prime, and cloud services) in one unified dashboard. It prevents unexpected charges by highlighting upcoming renewals and calculating total monthly spending automatically.

## 2. Features and Functionality
- **User Authentication:** Secure user registration and login using JWT (JSON Web Tokens) and bcrypt password hashing.
- **Subscription Management (CRUD):** Add, view, update, and delete subscriptions with details like amount, billing cycle (monthly/yearly), category, and payment method.
- **Smart Dashboard Analytics:** Automatically calculates total active subscriptions and normalized monthly equivalent expenses.
- **Upcoming Renewal Alerts:** Highlights subscriptions due within the next 7 days with visual alerts and notification badges.
- **Responsive UI:** Clean, modern, and responsive user interface built for both desktop and mobile screens.

## 3. Technologies Used
- **Frontend:** React.js, Vite, Tailwind CSS, Lucide Icons
- **Backend:** Node.js, Express.js, RESTful APIs
- **Database:** MongoDB Atlas with Mongoose ODM
- **Authentication & Security:** JSON Web Tokens (JWT), bcryptjs, CORS, dotenv

## 4. Application Architecture
The application follows a decoupled **Client-Server (MERN) Architecture**:
- **Frontend (`/frontend`):** Single Page Application (SPA) built with React.js that communicates with the backend via REST APIs and manages user state and protected routes.
- **Backend (`/backend`):** Node.js & Express.js server structured into `models`, `routes`, `controllers`, and `middleware` for clean separation of concerns and JWT authentication verification.
- **Database (MongoDB Atlas):** Cloud-hosted NoSQL database storing `Users` and `Subscriptions` collections linked via user references.

## 5. Setup and Installation Instructions

### Prerequisites
- Node.js (v18 or higher)
- MongoDB Atlas account or local MongoDB instance

### Installation Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Subscription-Tracker
   ```
2. **Backend Setup:**
   ```bash
   cd backend
   npm install
   ```
   Create a `.env` file inside the `backend` folder and configure the following environment variables:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key_minimum_32_characters
   JWT_EXPIRES_IN=1h
   CLIENT_ORIGIN=http://localhost:5173
   ```
3. **Frontend Setup:**
   ```bash
   cd ../frontend
   npm install
   ```

## 6. Instructions to Run the Application
1. **Start the Backend Server:**
   ```bash
   cd backend
   npm start
   ```
   The API server will run on `http://localhost:5000`.
2. **Start the Frontend Development Server:**
   ```bash
   cd frontend
   npm run dev
   ```
   Open `http://localhost:5173` in your browser to use the application.

## 7. Screenshots / Demonstration
- **Landing & Authentication:** Clean onboarding screen with secure Sign Up and Sign In flows.
- **Main Dashboard:** Displays active subscription count, total monthly cost, upcoming 7-day payment alerts, and itemized subscription cards.
- **Add Subscription Workflow:** Intuitive modal/form to record service name, category, pricing, currency, and next renewal date.

## 8. AI Development Experience (Using Code0)
During the development of **SubTrack**, I used the **Code0 VS Code Extension** as an AI coding assistant to accelerate development, understand boilerplate patterns, and improve code structure. Rather than blindly accepting generated code, I reviewed, tested, and verified every module locally to ensure clean API error handling, proper Mongoose schema validation, and secure JWT middleware execution.

## 9. Specific Tasks Where Code0 Was Used
1. **Database Schema & Mongoose Modeling:** Used Code0 to draft the initial `Subscription` and `User` Mongoose schemas with proper field types and validation rules, then independently verified required fields and default values.
2. **REST API Routes & Controller Structuring:** Leveraged Code0 to generate CRUD endpoints (`GET`, `POST`, `PUT`, `DELETE`) in Express.js and verified HTTP status codes and user-ownership checks so users can only access their own subscriptions.
3. **JWT Authentication Middleware:** Used Code0 to scaffold token verification middleware and tested protected routes using invalid and expired tokens to confirm proper `401 Unauthorized` responses.
4. **Dashboard Expense Calculation Logic:** Used Code0 to refine the logic that converts yearly subscriptions into monthly equivalents and filters renewals due within the next 7 days, verifying accuracy with multiple test entries.
5. **Error Handling & Debugging:** Used Code0 to diagnose CORS and environment variable loading issues during local integration between Vite (`5173`) and Express (`5000`).
