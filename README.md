
# FastAPI CRUD Example

Small **FastAPI** project demonstrating a **complete CRUD (Create, Read, Update, Delete)** using:

* FastAPI
* SQLAlchemy
* Pydantic
* SQLite database

This project serves as a solid foundation for building a modern, clean, and extensible REST API.

---

## 🚀 Features

* Create users
* Retrieve the list of users
* Retrieve a user by ID
* Update a user
* Delete a user
* Automatic data validation (Pydantic)
* Automatic API documentation (Swagger / ReDoc)

---

## 🗂️ Project Structure

```text
fastapi-crud/
│
├── app/
│   ├── main.py        # FastAPI entry point
│   ├── database.py    # Database configuration
│   ├── models.py      # SQLAlchemy models
│   ├── schemas.py     # Pydantic schemas
│   └── crud.py        # CRUD logic
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Requirements

* Python >= 3.8
* pip

---

## 📦 Installation

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install fastapi uvicorn sqlalchemy "pydantic[email]"
```

---

## ▶️ Run the application

```bash
uvicorn app.main:app --reload
```

---

## 🌐 Access

* API: [http://127.0.0.1:8000](http://127.0.0.1:8000)
* Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
* ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 🔗 CRUD Endpoints

| Method | Endpoint    | Description      |
| ------ | ----------- | ---------------- |
| POST   | /users      | Create a user    |
| GET    | /users      | List all users   |
| GET    | /users/{id} | Get a user by ID |
| PUT    | /users/{id} | Update a user    |
| DELETE | /users/{id} | Delete a user    |

---

## 🧪 Example payload (POST /users)

```json
{
  "name": "Username",
  "email": "username@example.com"
}
```

---

## 🔒 Notes

* Authentication is not included (JWT can be added)
* SQLite is used for simplicity
* The project is ready to be dockerized or connected to PostgreSQL / MySQL

---

## 📌 Possible Improvements

* JWT authentication
* Pagination
* Docker / Docker Compose
* Unit tests (Pytest)
* `routers/` separation
* Security (CORS, rate limiting)

---

## 🧑‍💻 Author

Ismael <mihaja.ismael@gmail.com>

---

👉 Educational project to learn FastAPI and REST API best practices.
