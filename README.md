# 🚗 Car Rental Web Application

A full-stack **Car Rental Web Application** built using the MERN stack.
This platform allows users to browse available cars, book rentals
online, and manage their bookings. It also provides an admin dashboard
for managing cars, users, and reservations.

------------------------------------------------------------------------

## 📌 Features

### 👤 User Features

-   User registration and login (secure authentication)
-   Browse available cars
-   View detailed car information
-   Book cars with date selection
-   View booking history

### 🧑‍💼 Admin Features

-   Add, update, and delete cars
-   Upload car images
-   Manage bookings
-   Manage users

------------------------------------------------------------------------

## 🛠️ Tech Stack

### Frontend

-   React (Vite)
-   Tailwind CSS
-   React Router DOM
-   Axios
-   React Hot Toast
-   Framer Motion

### Backend

-   Node.js
-   Express.js

### Database

-   MongoDB (Mongoose)

### Authentication & Tools

-   JWT (JSON Web Token)
-   bcrypt (password hashing)
-   Multer (file upload)
-   ImageKit (image storage)

------------------------------------------------------------------------

## 🔐 Authentication

-   JWT-based authentication system
-   Passwords securely hashed using bcrypt
-   Protected routes for users and admin

------------------------------------------------------------------------

## 🔄 Application Flow

### User Flow

1.  User registers or logs in\
2.  JWT token is generated after authentication\
3.  User browses available cars\
4.  Selects a car and books it\
5.  Booking details are stored in the database

### Admin Flow

1.  Admin logs in\
2.  Adds or manages car listings\
3.  Uploads images using Multer + ImageKit\
4.  Monitors and manages bookings

If you like this project, give it a ⭐ on GitHub!
