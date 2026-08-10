# Employee Management System (EMS)

A web-based **Employee Management System** built with **React.js, Vite, and Tailwind CSS**. The application provides separate dashboards for administrators and employees and demonstrates role-based login, dashboard management, and client-side state handling.

## 🚀 Features

* 🔐 Admin and Employee Login
* 👑 Separate Admin Dashboard
* 👨‍💼 Employee Dashboard
* 📊 Employee management interface
* 🔄 Conditional rendering based on user role
* 💾 Login persistence using Local Storage
* 📱 Responsive user interface
* 🎨 Modern UI with Tailwind CSS
* ⚡ Fast development and build using Vite
* 🧩 Reusable React components

## 🛠️ Tech Stack

* **Frontend:** React.js
* **Build Tool:** Vite
* **Styling:** Tailwind CSS
* **Language:** JavaScript
* **State Management:** React Hooks, Context API
* **Authentication:** Local Storage
* **Package Manager:** npm

## 📂 Project Structure

```text
Employee-Management-System/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Auth/
│   │   │   └── Login.jsx
│   │   │
│   │   └── Dashboard/
│   │       ├── AdminDashboard.jsx
│   │       └── EmployeeDashboard.jsx
│   │
│   ├── context/
│   │   └── AuthProvider.jsx
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
├── package-lock.json
├── tailwind.config.js
├── vite.config.js
└── index.html
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/SudhaVerma25/Employee-Management-System.git
```

### 2. Navigate to the project directory

```bash
cd Employee-Management-System
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

## 🔑 Demo Credentials

### Admin Login

```text
Email: admin@me.com
Password: 123
```

### Employee Login

Employee credentials are based on the employee data configured in the application.

## 🎯 Project Purpose

The purpose of this project is to build a simple and interactive **Employee Management System** using React.js.

The project demonstrates practical concepts such as:

* React component-based architecture
* State management using React Hooks
* Context API
* Conditional rendering
* Role-based dashboard access
* Form handling
* Local Storage
* Responsive UI development
* Tailwind CSS styling

## 📌 Future Improvements

* Backend API integration
* Database integration
* JWT-based authentication
* Employee CRUD operations
* Role-based authorization
* Attendance management
* Leave management
* Employee search and filtering
---

⭐ If you find this project useful, consider giving it a star!
