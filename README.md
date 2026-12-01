# 🎓 Student Management Portal

### Streamlit Frontend · REST API · CRUD Operations

A student-management interface built with Streamlit and connected to a REST API for CRUD operations.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/) [![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/) [![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

---

## ✨ Features

- 📋 View all students
- 🔎 Search by student ID
- ➕ Add a student
- ✏️ Update a student
- 🗑️ Delete a student
- 🔍 Filter students by course

## 🏗️ Architecture

**Streamlit UI → REST API → Student Data**

The Streamlit frontend accepts a configurable backend API URL, making the interface reusable with different API deployments.

## ▶️ Run Locally

Install the dependencies from `requirements.txt`, then run `streamlit run app.py`.

Set the backend API URL from the sidebar when the application starts.

## 🛠️ Tech Stack

**Python · Streamlit · Requests · FastAPI · REST API**

## 📁 Key Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit frontend |
| `main.py` | Backend/API entry point |
| `requirements.txt` | Dependencies |
| `.github/workflows/` | CI configuration |

## 👤 Author

**Yash Aware** · AI / ML · Data Analytics · Python

[GitHub](https://github.com/yashaware) · [LinkedIn](https://linkedin.com/in/yash-aware-a5980330b)

---

*Educational full-stack practice project demonstrating frontend-to-API integration and CRUD workflows.*