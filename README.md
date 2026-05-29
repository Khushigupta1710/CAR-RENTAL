# 🚗 Car Rental MERN Stack Application

A full-stack Car Rental web application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js). This platform allows users to browse and book cars, while owners/admins can manage listings and bookings.

---

# 📌 Features

## 👤 User Features

* User Authentication (Signup/Login)
* Browse available cars
* View car details
* Book rental cars
* Responsive UI for all devices
* Secure JWT Authentication

## 🚘 Owner/Admin Features

* Add new cars
* Upload car images
* Manage car listings
* View bookings
* Update booking status

---

# 🛠️ Tech Stack

## Frontend

* React.js
* Vite
* Tailwind CSS
* React Router DOM
* Axios
* React Hot Toast

## Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Multer
* ImageKit

---

# 📂 Project Structure

```bash
CarRental-fullstack/
│
├── client/         # React Frontend
├── server/         # Node.js Backend
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/CAR-RENTAL.git
cd CAR-RENTAL
```

---

# 🔧 Backend Setup

## Navigate to Server Folder

```bash
cd server
```

## Install Dependencies

```bash
npm install
```

## Create `.env` File

Create a `.env` file inside the `server` folder and add:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_URL_ENDPOINT=your_url_endpoint
```

## Start Backend Server

```bash
npm run server
```

Server will run on:

```bash
http://localhost:5000
```

---

# 💻 Frontend Setup

## Navigate to Client Folder

```bash
cd client
```

## Install Dependencies

```bash
npm install
```

## Create `.env` File

Create a `.env` file inside the `client` folder and add:

```env
VITE_BASE_URL=http://localhost:5000
```

## Start Frontend

```bash
npm run dev
```

Frontend will run on:

```bash
http://localhost:5173
```

---

# 🔐 Environment Variables

## Backend `.env`

| Variable              | Description               |
| --------------------- | ------------------------- |
| PORT                  | Server Port               |
| MONGODB_URI           | MongoDB Connection String |
| JWT_SECRET            | Secret Key for JWT        |
| IMAGEKIT_PUBLIC_KEY   | ImageKit Public Key       |
| IMAGEKIT_PRIVATE_KEY  | ImageKit Private Key      |
| IMAGEKIT_URL_ENDPOINT | ImageKit Endpoint         |

## Frontend `.env`

| Variable      | Description          |
| ------------- | -------------------- |
| VITE_BASE_URL | Backend API Base URL |

---

# 🚀 Available Scripts

## Client

```bash
npm run dev       # Start frontend
npm run build     # Build frontend
npm run preview   # Preview production build
```

## Server

```bash
npm run server    # Start backend with nodemon
npm start         # Start production server
```

---

# 🌐 API Routes

## User Routes

* `/api/user/register`
* `/api/user/login`
* `/api/user/profile`

## Booking Routes

* `/api/bookings/create`
* `/api/bookings/user`
* `/api/bookings/update`

## Owner Routes

* `/api/owner/add-car`
* `/api/owner/cars`
* `/api/owner/bookings`

---

# 📸 Screenshots

Add your project screenshots here.

```bash
client/src/assets/
```

---

# 🚀 Deployment

## Frontend Deployment

You can deploy the frontend on:

* Vercel
* Netlify

## Backend Deployment

You can deploy the backend on:

* Render
* Railway
* Cyclic

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

# 📜 License

This project is licensed under the MIT License.

---

# 👩‍💻 Author

 Khushi Gupta



