Bootcamp Management Platform (MERN Stack)
🚀 A full-stack Bootcamp Management System built with the MERN stack (MongoDB, Express, React, Node.js). This project demonstrates role-based access control where users and publishers (admins) have different levels of authorization.

📌 Features

👤 User Role
View all available bootcamps
Browse bootcamp information easily

🛠️ Publisher Role (Admin)
Create new bootcamps
Update existing bootcamps
Create new courses for bootcamps
Update existing courses
Manage all bootcamp-related data

🔒 Authentication & Authorization
Secure login system using JWT (JSON Web Tokens)
Role-based access ensures that users can only access what they’re authorized to

🛠️ Tech Stack
Frontend: React.js, Context API, Tailwind CSS
Backend: Node.js, Express.js
Database: MongoDB (with MongoDB Compass for management)
API Testing: Postman

📡 API & Data Flow
Backend APIs tested with Postman
Frontend consumes the APIs securely
State management handled with React Context API

💡 Learning Outcomes
Implemented role-based access control in a real-world project
Practiced building secure REST APIs
Strengthened skills in React frontend development
Hands-on experience with MongoDB CRUD operations
Learned to integrate and test full-stack applications

🚀 How to Run Locally
Clone the repository
git clone https://github.com/your-username/mern-bootcamp-platform.git

Navigate into the project folder
cd mern-bootcamp-platform


Install dependencies for both backend and frontend
cd backend && npm install  
cd ../frontend && npm install

Set up your environment variables in a .env file (MongoDB URI, JWT secret, etc.)
Run the backend and frontend

# in backend folder
npm run dev  

# in frontend folder
npm run dev
Open the project in your browser at http://localhost:3000
