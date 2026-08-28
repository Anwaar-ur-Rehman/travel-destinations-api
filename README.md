# 🌍 Travel Destinations API

A lightweight RESTful API built with Node.js for retrieving and filtering travel destination data.

The project demonstrates how to build a backend REST API using Node.js's built-in HTTP module, ES modules, modular utility functions, and a local dataset.

---

## 🚀 Features

- 🌍 Retrieve travel destination data
- 🔎 Filter destinations using query parameters
- 🌎 Filter destinations by continent
- 🏳️ Filter destinations by country
- ⚡ Lightweight Node.js HTTP server
- 🧩 Modular project structure
- 📦 JSON-based destination dataset
- ❌ Proper 404 response for unsupported routes
- 🔄 Asynchronous data loading
- 🛠️ No external backend framework required

---

## 🛠️ Technologies Used

- **Node.js**
- **JavaScript (ES Modules)**
- **HTTP Module**
- **REST API**
- **JSON**
- **Git & GitHub**

---

## 📁 Project Structure

```text
travel-destinations-api/
│
├── data/
│   └── data.js
│
├── database/
│   └── db.js
│
├── utils/
│   ├── getDataByPathParams.js
│   ├── getDataByQueryParams.js
│   └── sendJSONResponse.js
│
├── package.json
├── package-lock.json
├── server.js
├── .gitignore
└── README.md
