# TaskFlow API

Backend REST API for TaskFlow, built with **Node.js + Express**.

---

## 🚀 Features
- RESTful CRUD endpoints for tasks
- Middleware: CORS, Helmet (security), Morgan (logging)
- In-memory data store (DB integration in next step)
- Error handling

---

## 📂 Project Structure
```
taskflow-api/
├── server.js
├── package.json
├── .env
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── utils/
└── tests/
```

---

## 🖥️ How to Run
1. Install dependencies
   ```bash
   npm install
   ```

2. Start server
   ```bash
   npm run dev
   ```
   Server runs at `http://localhost:5000`

---

## 🌐 API Endpoints
- `GET /api/tasks` → Get all tasks
- `GET /api/tasks/:id` → Get a task
- `POST /api/tasks` → Create a task
- `PUT /api/tasks/:id` → Update task
- `DELETE /api/tasks/:id` → Delete task

---

## 🧪 Testing
Use **Postman** or **Thunder Client** to test CRUD operations.
