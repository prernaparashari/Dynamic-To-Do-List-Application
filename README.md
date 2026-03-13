# 📝 Full Stack To-Do List App

A simple and powerful **Full Stack To-Do List Application** that helps users manage daily tasks efficiently.
This project demonstrates **frontend + backend integration** using modern web development technologies.

---

## 🚀 Features

* ➕ Add new tasks
* 📋 View all tasks
* ✅ Mark tasks as completed
* ❌ Delete tasks
* 🔄 Real-time task updates
* 💾 Persistent storage using SQLite database

---

## 🏗️ Project Structure

```
to-do-list
│
├── backend
│   ├── server.js
│   ├── db.sqlite
│   ├── package.json
│
├── frontend
│   ├── index.html
│   ├── style.css
│   ├── script.js
│
└── node_modules
```

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* SQLite

### Tools

* Git
* GitHub
* VS Code

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/to-do-list.git
```

### 2️⃣ Navigate to project folder

```
cd to-do-list
```

### 3️⃣ Install dependencies

```
npm install
```

### 4️⃣ Run the server

```
node server.js
```

Server will start on:

```
http://localhost:3000
```

---

## 📡 API Endpoints

| Method | Endpoint          | Description            |
| ------ | ----------------- | ---------------------- |
| GET    | /tasks            | Get all tasks          |
| POST   | /tasks            | Create a new task      |
| PATCH  | /tasks/:id/status | Toggle task completion |
| DELETE | /tasks/:id        | Delete a task          |

---

## 💡 How It Works

1. User adds a task from the **frontend interface**
2. Request goes to **Node.js Express server**
3. Server processes data and stores it in **SQLite database**
4. Updated task list is sent back to the frontend

This demonstrates a **complete full-stack workflow**.

---

## 🌟 Future Improvements

* Task editing
* User authentication
* Due dates & reminders
* Task categories
* Responsive mobile UI

---

## 👩‍💻 Author

**Prerna Parashari**

Aspiring **Full Stack Developer** passionate about building real-world web applications.

GitHub:
https://github.com/prernaparashari

---

⭐ If you like this project, consider giving it a **star on GitHub**!
