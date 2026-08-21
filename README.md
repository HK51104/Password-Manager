# 🔐 PassOP — Personal Password Manager

A full-stack password manager built with **React, Vite, Tailwind CSS, Express, and MongoDB** for securely organizing website credentials in one place.

PassOP provides a simple interface to save, view, edit, delete, and copy credentials while keeping the database connection and application logic separated between a React frontend and Express backend.

---

## 🚀 Overview

Managing credentials across multiple websites can quickly become messy.

**PassOP** provides a centralized dashboard where users can store:

* 🌐 Website URLs
* 👤 Usernames
* 🔑 Passwords

The application communicates with an Express backend, which persists password records in MongoDB.

The frontend focuses on the user experience while the backend handles database operations and API requests.

---

## ✨ Features

### 🔐 Password Management

* Add new website credentials
* Edit existing credentials
* Delete saved credentials
* Display saved passwords in a structured table
* Generate unique IDs using UUID
* Password visibility toggle

### 📋 Quick Copy

Copy individual:

* Website URLs
* Usernames
* Passwords

directly to the clipboard with one click.

### 🔔 User Feedback

Toast notifications provide immediate feedback for:

* Password saved
* Password deleted
* Content copied
* Failed operations

### 🎨 Responsive Interface

Built with:

* Tailwind CSS
* Responsive layouts
* Mobile-friendly input structure
* Green-themed visual design
* Responsive credential table

### 🗄️ Persistent Storage

Credentials are stored in a MongoDB collection through the Express backend.

The backend exposes endpoints for:

```text
GET    /
POST   /
DELETE /
```

---

## 🏗️ Architecture

```text
┌───────────────────────────────┐
│        React Frontend         │
│                               │
│  PassOP UI                    │
│  Credential Form              │
│  Password Table               │
│  Copy / Edit / Delete         │
└───────────────┬───────────────┘
                │
                │ HTTP / JSON
                ▼
┌───────────────────────────────┐
│       Express Backend         │
│                               │
│  GET credentials              │
│  POST credential              │
│  DELETE credential            │
│                               │
│        dotenv + CORS          │
└───────────────┬───────────────┘
                │
                │ MongoDB Driver
                ▼
┌───────────────────────────────┐
│           MongoDB             │
│                               │
│         passwords             │
│          collection           │
└───────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Frontend

* **React 18**
* **Vite**
* **Tailwind CSS**
* **React Toastify**
* **UUID**
* **JavaScript**

### Backend

* **Node.js**
* **Express.js**
* **MongoDB**
* **MongoDB Node.js Driver**
* **dotenv**
* **CORS**
* **body-parser**

The frontend dependencies and build configuration are defined in the project's `package.json`.

---

## 📂 Project Structure

```text
Password-Manager/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env
│
├── public/
│   ├── icons/
│   │   ├── eye.png
│   │   ├── eyecross.png
│   │   ├── github.svg
│   │   └── heart.png
│   └── favicon.png
│
├── src/
│   ├── components/
│   │   ├── Manager.jsx
│   │   ├── Navbar.jsx
│   │   └── Footer.jsx
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

The current repository contains separate frontend and backend directories, with `Manager.jsx` implementing the main credential-management interface and `server.js` handling MongoDB-backed API operations.

---

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/HK51104/Password-Manager.git
cd Password-Manager
```

---

### 2. Install frontend dependencies

```bash
npm install
```

---

### 3. Configure the backend

```bash
cd backend
npm install
```

Create a local `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
DB_NAME=your_database_name
```

**Never commit this file to GitHub.**

---

### 4. Start the backend

```bash
node server.js
```

The backend runs locally on:

```text
http://localhost:3000
```

---

### 5. Start the frontend

Open another terminal:

```bash
cd Password-Manager
npm run dev
```

Vite will provide the local development URL.

---

## 🔌 API

### Get all passwords

```http
GET /
```

Returns all stored credentials.

### Save a password

```http
POST /
Content-Type: application/json
```

Example:

```json
{
  "id": "unique-id",
  "site": "https://example.com",
  "username": "user@example.com",
  "password": "example-password"
}
```

### Delete a password

```http
DELETE /
Content-Type: application/json
```

Example:

```json
{
  "id": "unique-id"
}
```

---

## 🧠 How It Works

### Saving a credential

```text
User enters credentials
        ↓
Frontend validates input
        ↓
UUID generated
        ↓
POST request
        ↓
Express receives credential
        ↓
MongoDB stores document
        ↓
Frontend updates UI
```

### Editing a credential

```text
User clicks Edit
        ↓
Existing credential loaded
        ↓
User modifies fields
        ↓
Old record deleted
        ↓
Updated record inserted
        ↓
UI refreshed
```

### Deleting a credential

```text
User clicks Delete
        ↓
Confirmation dialog
        ↓
DELETE request
        ↓
MongoDB removes record
        ↓
Frontend removes it from state
```

---

## 🔒 Security Note

> **PassOP is currently a learning/full-stack project and should not be treated as a production-grade password vault.**

The current backend stores credential documents directly in MongoDB and does not implement end-to-end encryption, authentication, or a zero-knowledge architecture.

For a production password manager, the next security layer should include:

* User authentication
* Strong password hashing
* Encryption at rest
* Client-side encryption
* Secure session/token management
* HTTPS
* Input validation
* Rate limiting
* Secure secret management
* Database access controls
* Zero-knowledge architecture

---

## 🗺️ Future Roadmap

* [ ] User authentication
* [ ] Master password
* [ ] Encrypted credential storage
* [ ] Password strength meter
* [ ] Secure password generator
* [ ] Search and filtering
* [ ] Credential categories
* [ ] Import/export
* [ ] Automatic password generation
* [ ] Session management
* [ ] Production-grade security model
* [ ] Browser extension

---

## 📸 Screenshots

Add screenshots of:

```text
1. PassOP dashboard
2. Add credential form
3. Password table
4. Edit credential flow
5. Mobile responsive view
```

---

## 🎯 What This Project Demonstrates

This project demonstrates practical experience with:

* React component development
* React state management
* REST API communication
* Express backend development
* MongoDB integration
* CRUD operations
* Environment variables
* UUID-based identifiers
* Clipboard APIs
* Responsive UI development
* Tailwind CSS
* Frontend/backend separation
* Async JavaScript
* Error handling
* Full-stack application architecture

---

## 👨‍💻 Author

**Himanshu Khureja**

Computer Science Engineering
VIPS — GGSIPU

GitHub:
https://github.com/HK51104

---

## ⭐ Project

If you found this project useful or interesting, consider giving it a ⭐ on GitHub.

**PassOP — Your own Password Manager.**
