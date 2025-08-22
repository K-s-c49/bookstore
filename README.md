MERN Bookstore Project

A full-stack Bookstore Web Application built with the MERN stack (MongoDB, Express, React, Node.js).
It provides authentication (signup, login, logout), book management, protected routes, and a dark/light mode toggle using localStorage.

🚀 Features

🔐 User Authentication:
Signup, Login, and Logout functionality.
Protected routes for authorized users only.

📖 Book Management:
Add books from the backend.
Display books on the frontend with dynamic rendering.

🌙 Dark/Light Mode:
User can toggle between dark mode and light mode.
Preference is saved in localStorage for persistence.

🛡 Protected Routes:
Books page and other restricted routes require login.
Unauthorized access is blocked.

🛠️ Tech Stack

Frontend: React.js, React Router, CSS
Backend: Node.js, Express.js
Database: MongoDB
Authentication: JWT (JSON Web Tokens)

State Management: React Hooks + LocalStorage

📂 Project Structure
Bookstore/
│── backend/           # Express + MongoDB API
│   ├── models/        # Mongoose Schemas
│   ├── routes/        # API Routes
│   ├── controllers/   # Controllers for routes
│   └── index.js      # Main server entry
│
│── frontend/          # React App
│   ├── src/
│   │   ├── components/(Banner,Navbar,Cart,Contact,Login, Signup, Books, etc.) # Reusable UI Components
│   │   └── App.js      # Main React File
|_etc

⚙️ Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/your-username/bookstore-mern.git
cd bookstore-mern

2️⃣ Install dependencies
Backend
cd backend
npm install

Frontend
cd frontend
npm install

3️⃣ Set up environment variables

Create a .env file inside backend/ with:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000

4️⃣ Run the application
Backend
cd backend
npm start

Frontend
cd frontend
npm start


The project should now be running at:

Frontend → http://localhost:3000
Backend → http://localhost:5000
