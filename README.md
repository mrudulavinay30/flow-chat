# Flowtalk - Fullstack Chat Application

Flowtalk is a modern, real-time, full-stack chat application built using the MERN stack (MongoDB, Express, React, Node.js) along with Socket.io for instant messaging, TailwindCSS/DaisyUI for styling, and Cloudinary for media uploads.

---

## 🚀 Key Features

*   **Real-time Communication**: Instant messaging powered by Socket.io, showing when messages are sent and received in real-time.
*   **Online Presence Indicator**: Instant tracking and display of online/offline status of users in the sidebar.
*   **Media Sharing**: Send images within chat conversations seamlessly.
*   **Profile Customization**: Users can upload and update their profile pictures, which are stored securely on Cloudinary.
*   **32 Dynamic UI Themes**: Choose from 32 different DaisyUI themes (e.g. Dark, Retro, Luxury, Aqua, Forest, etc.) to customize the visual look and feel.
*   **Secure Authentication**: Secure sign-up and login utilizing JWT tokens stored in HTTP-only cookies and password hashing with `bcryptjs`.
*   **State Management**: Organized, modular state stores powered by `zustand` for high-performance React state management.
*   **Interactive Notifications**: Sleek user feedback toasts for successful log-ins, errors, and profile updates via `react-hot-toast`.
*   **Fully Responsive UI**: Mobile-first design that adjusts beautifully on all viewport sizes.

---

## 🛠️ Tech Stack & Dependencies

### Backend
*   **Express**: Lightweight web application framework for Node.js.
*   **Mongoose / MongoDB**: ODM for MongoDB to manage database schemas and connections.
*   **Socket.io**: Enables real-time, bi-directional event-based communication.
*   **Cloudinary Node SDK**: For uploading and managing media files in the cloud.
*   **jsonwebtoken**: Secure authentication token generation and verification.
*   **bcryptjs**: Secure password hashing.
*   **cookie-parser**: Parse Cookie headers and populate `req.cookies`.
*   **cors**: Cross-Origin Resource Sharing.
*   **dotenv**: Environment variable management.
*   **nodemon** (Dev Dependency): Automatically restarts the server upon file changes.

### Frontend
*   **React (Vite)**: High-performance frontend UI development.
*   **Socket.io Client**: Client-side library for connecting to the Socket.io server.
*   **Zustand**: Lightweight, hook-based state management.
*   **React Router DOM**: Declarative routing for React.
*   **Axios**: Promise-based HTTP client for API requests.
*   **Lucide React**: Clean, lightweight icon library.
*   **React Hot Toast**: Beautiful notification toasts.
*   **TailwindCSS & DaisyUI**: Utility-first CSS framework and customizable UI component library.

---

## 📋 Prerequisites

Before running the project, make sure you have:
1. **Node.js** installed (v18.x or above recommended).
2. **MongoDB** installed and running locally, or a remote MongoDB Atlas connection URI.
3. A **Cloudinary** account to set up image storage.

---

## ⚙️ Environment Configuration

Create a `.env` file inside the `backend` folder and populate it with the following keys:

```env
MONGODB_URI=your_mongodb_connection_uri
PORT=5001
JWT_SECRET=your_jwt_secret_key

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

NODE_ENV=development
```

> [!NOTE]
> Ensure the `PORT` is set to `5001`. The frontend development configuration requests API resources from `http://localhost:5001`.

---

## 💻 Installation & Setup

Follow these steps to run the application locally:

### 1. Clone the repository
```bash
git clone <repository-url>
cd fullstack-chat-app
```

### 2. Install Backend Dependencies
Navigate to the `backend` directory and install the packages:
```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies
Navigate to the `frontend` directory and install the packages:
```bash
cd ../frontend
npm install
```

---

## 🏃 Running the Application

### Running in Development Mode
You will need to run the backend server and frontend development server simultaneously.

#### Start the Backend Server:
From the `backend` directory, run:
```bash
npm run dev
```
The server will start on port `5001` and connect to MongoDB.

#### Start the Frontend Server:
From the `frontend` directory, run:
```bash
npm run dev
```
The client will start, typically available at `http://localhost:5173`. Open this URL in your web browser.

---

## 📦 Production Build

To build the application for production deployment, run the following command in the root folder:
```bash
npm run build
```
This script will:
1. Install dependencies for both the backend and frontend.
2. Build the frontend production files into `frontend/dist`.
3. The backend will automatically serve these static frontend assets when `NODE_ENV=production`.
