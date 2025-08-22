# 📚 Bookstore MERN Project

Welcome to the Bookstore MERN App!
This is a simple but powerful full-stack project built using **MongoDB, Express, React, and Node.js**.  
The goal of this project is to create a small online bookstore where users can sign up, log in, and manage books securely.

---

## ✨ Features

- 📝 **User Registration & Login** – New users can create an account, and existing users can log in securely.  
- 🔐 **Protected Routes** – Some routes (like viewing courses/books) are only available after logging in.  
- 🚪 **Logout** – Users can log out, clearing their session/token.  
- 📚 **Add Books (Backend)** – Admins (or authenticated users) can add new books via the backend API.  
- 👀 **View Books (Frontend)** – Books added from the backend are displayed on the frontend in a clean interface.  

---

## 📸 Screenshots  

### 🏠 Home Page  
![Home Page](Screenshot%20(2).png)

### 📚 Free Offered Courses  
(Add screenshot here)

### 📖 Course List  
(Add screenshot here)

### 🌙 Dark Mode  
(Add screenshot here)

### 📝 Signup Page  
(Add screenshot here)

### 🔐 Login Page  
(Add screenshot here)

### 📚 Protected Course Page  
(Add screenshot here)

### 🚪 Logout Success  
(Add screenshot here)

---

## 🛠️ Tech Stack  

- **Frontend:** React.js (with React Router for navigation)  
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB + Mongoose  
- **Authentication:** JWT (JSON Web Token) & bcrypt.js for password security  

---

## ⚙️ How to Run  

git clone https://github.com/your-username/bookstore-mern.git
cd bookstore-mern

cd backend
npm install

Create a .env file inside backend and add:  
env
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
PORT=5000

Start backend:  

npm start


Now setup frontend:  

cd frontend
npm install
npm run dev


Then open **http://localhost:5173/** in your browser 🎉

---
