# 🍽️ HungerHeal: Food Donation & Distribution Platform

A full-stack web application designed to **bridge the gap between food surplus and food scarcity**.
**HungerHeal** enables donors to list excess food, which is then assigned to agents for efficient collection and distribution.

---

## 📌 Overview

HungerHeal is built as a **role-based system** with three primary actors:

* 👩‍🍳 Donors → Provide food
* 🚚 Agents → Collect & distribute
* 🧑‍💼 Admin → Manage and assign tasks

The system focuses on **efficient task assignment, real-time tracking, and usability**, making it scalable for real-world deployment.

---

## ✨ Key Features

### 👩‍🍳 Donor Features

* Simple and intuitive **food donation form**
* 📍 **Location selection via interactive map (Leaflet)**
* 🖼️ Upload food images for better visibility
* 📊 Dashboard with donation insights
* 📂 Track **pending and completed donations**
* ✏️ Editable profile with geocoded address support

---

### 🚚 Agent Features

* 📊 Dashboard showing assigned and completed pickups
* 📋 Detailed view of assigned donations
* 📞 Access to donor contact and location
* ✅ Update status: *Collected / Rejected*
* 🖼️ View uploaded food images before pickup

---

### 🧑‍💼 Admin Features

* Centralized view of all donation requests
* 🧭 Manual assignment of tasks to agents
* 📊 System-wide status tracking
* Ensures efficient distribution workflow

---

## 🛠️ Tech Stack

### 🖥️ Frontend

* React.js (Vite)
* Tailwind CSS
* Shadcn/ui
* React Router DOM
* Framer Motion
* React Leaflet (Maps)
* Axios

---

### ⚙️ Backend

* Node.js + Express.js
* MongoDB (Mongoose)
* JWT Authentication + bcrypt
* Multer (File Uploads)
* OpenCage Geocoding API

---

## 🏗️ System Design Highlights

* **Role-based access control (RBAC)** for secure user flows
* **RESTful APIs** for frontend-backend communication
* **Geolocation-based data handling** for mapping and address resolution
* **File handling pipeline** using Multer for image uploads
* **Decoupled frontend and backend architecture** for scalability

---

## 🔄 Workflow

```text
Donor submits food → Stored in database → Admin assigns agent → Agent collects → Status updated
```

---

## 📁 Project Structure

```text
hungerheal/
├── frontend/
├── backend/
├── README.md
```

---

## 🚀 Getting Started

### 📋 Prerequisites

* Node.js & npm
* MongoDB Atlas (or local instance)
* OpenCage API Key

---

## ⚙️ Backend Setup

```bash
cd backend
npm install

# Create .env
echo "MONGO_URI=your_mongodb_connection_string" >> .env
echo "JWT_SECRET=your_jwt_secret_key" >> .env
echo "PORT=5000" >> .env
echo "OPENCAGE_API_KEY=your_opencage_api_key" >> .env

npm run dev
```

---

## ⚙️ Frontend Setup

```bash
cd frontend
npm install

# Create .env
echo "VITE_OPENCAGE_API_KEY=your_opencage_api_key" >> .env

npm run dev
```

---

## 🌐 Running Application

* Backend → http://localhost:5000
* Frontend → http://localhost:5173

---

## 📈 Possible Improvements

* Automated agent assignment (distance-based algorithm)
* Notification system (SMS / Email)
* Real-time updates using WebSockets
* Rating system for donors and agents
* Mobile app integration

---

## 🎯 Key Learnings

* Designing **role-based systems**
* Handling **real-time workflows and state transitions**
* Integrating **maps and geolocation services**
* Building **secure authentication systems**
* Managing **file uploads and APIs at scale**

---

## 👨‍💻 Author

**Yogesh Joshi**
Backend | Systems | Full Stack

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐
