# Employee Management System (EMS)

A web-based **Employee Management System** built with **React.js and Vite**. The application provides separate dashboards for administrators and employees, making it easy to manage employee-related information and tasks.

## 🚀 Features

* 🔐 Employee and Admin Login
* 👨‍💼 Employee Dashboard
* 👑 Admin Dashboard
* 📊 Dashboard-based employee management
* 💾 Local storage-based login persistence
* 📱 Responsive user interface
* ⚡ Fast development with Vite
* 🎨 Modern UI using Tailwind CSS

## 🛠️ Tech Stack

* **Frontend:** React.js
* **Build Tool:** Vite
* **Styling:** Tailwind CSS
* **Language:** JavaScript
* **State Management:** React Hooks & Context API
* **Authentication:** Local Storage
* **Package Manager:** npm

## 📂 Project Structure

```text
EMS/
├── public/
├── src/
│   ├── components/
│   │   ├── Auth/
│   │   │   └── Login.jsx
│   │   └── Dashboard/
│   │       ├── AdminDashboard.jsx
│   │       └── EmployeeDashboard.jsx
│   ├── context/
│   │   └── AuthProvider.jsx
│   ├── App.jsx
│   └── main.jsx
├── package.json
├── vite.config.js
├── tailwind.config.js
└── index.html
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/SudhaVerma25/Employee-Management-System.git
```

### 2. Navigate to the project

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

## 🔑 Demo Login

### Admin

```text
Email: admin@me.com
Password: 123
```

### Employee

Employee credentials depend on the employee data configured in the application.

## 📸 Application

The application includes:

* Login page
* Admin dashboard
* Employee dashboard
* Employee management interface

## 🎯 Project Purpose

The main purpose of this project is to demonstrate a role-based employee management interface using React.js. It focuses on component-based development, state management, conditional rendering, authentication flow, and responsive UI design.

⭐ If you find this project useful, consider giving it a star!
