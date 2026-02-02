# 🌐 Node.js & Express.js Learning Projects

[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A comprehensive collection of Node.js and Express.js projects exploring fundamental backend web development concepts including server setup, HTTP requests, middleware, and authentication.

## 📋 Table of Contents
- [Projects Overview](#-projects-overview)
  - [Express Server](#-express-server)
  - [HTTP Requests](#-http-requests)
  - [Postman Testing](#-postman-testing)
  - [Middleware](#-middleware)
  - [Secrets Project](#-secrets-project)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)

## 🚀 Projects Overview

### 🖥️ Express Server
Introduction to setting up a basic Express.js server, understanding server initialization and port configuration.

### 📡 HTTP Requests
Exploration of different HTTP methods (GET, POST, PUT, PATCH, DELETE) and routing in Express.js applications.

### 🧪 Postman Testing
Hands-on practice with API testing using Postman, covering different HTTP methods and status codes.

### 🔧 Middleware
Understanding and implementing Express.js middleware for request processing, logging, and body parsing.

### 🔐 Secrets Project
A complete authentication project implementing password protection and middleware-based access control.

## 🛠 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm (Node Package Manager)
- Postman (for API testing)
- Basic understanding of JavaScript
- Text editor (VS Code recommended)

### Installation
1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   ```

2. **Install dependencies**
   ```bash
   # Navigate to any project folder
   cd "1 Express Server"
   npm install
   ```

3. **Run the server**
   ```bash
   node index.js
   # or for development with auto-restart
   npm install -g nodemon
   nodemon index.js
   ```

## 📁 Project Structure

```
Section 24/
├── 1 Express Server/              # Basic server setup
│   ├── index.js
│   ├── package.json
│   └── node_modules/
│
├── 2 HTTP Requests/               # HTTP methods and routing
│   ├── index.js
│   ├── package.json
│   └── node_modules/
│
├── 3 Postman/                     # API testing practice
│   ├── index.js
│   ├── package.json
│   └── node_modules/
│
├── 4 Middleware/                  # Middleware implementation
│   ├── index1.js
│   ├── index2.js
│   ├── index3.js
│   ├── index4.js
│   ├── package.json
│   ├── public/
│   │   └── index.html
│   └── node_modules/
│
└── 5 Secrets Project/             # Authentication project
    ├── index.js
    ├── package.json
    ├── public/
    │   ├── index.html
    │   └── secret.html
    └── node_modules/
```

## 🎯 Key Learning Points

### Core Backend Concepts
- **Server Setup**: Initializing Express.js servers and port configuration
- **HTTP Methods**: Understanding GET, POST, PUT, PATCH, DELETE operations
- **Routing**: Creating and managing API endpoints
- **Middleware**: Implementing request processing pipelines
- **Authentication**: Password protection and access control
- **Static Files**: Serving HTML, CSS, and client-side assets

### Development Skills
- Node.js and ES6 modules
- Express.js framework fundamentals
- API design and implementation
- Request/response handling
- Error handling and status codes
- Body parsing and form data
- Security best practices
- API testing with Postman

## 💻 How to Use

1. **For Learning**:
   - Start with "1 Express Server" and work through sequentially
   - Run each project and test the endpoints
   - Use Postman for API testing in projects 3-5
   - Experiment with modifying code to see different behaviors

2. **For Reference**:
   - Each project builds upon previous concepts
   - Read code comments for explanations
   - Use the package.json files to understand dependencies
   - Test different HTTP methods and status codes

3. **Testing with Postman**:
   - Import requests for each endpoint
   - Test different HTTP methods (GET, POST, PUT, PATCH, DELETE)
   - Verify status codes and response bodies
   - Test form submissions in the Secrets Project

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>