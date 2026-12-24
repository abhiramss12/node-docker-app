# Node.js Docker App

## 📌 Project Overview

This project is a Node.js application built using Express.js and containerized with Docker.

It demonstrates how to organize a Node.js application, manage dependencies using npm, and package the application into a Docker container for consistent deployment.

## 🛠️ Technologies Used

- **Node.js** – JavaScript runtime environment
- **Express.js** – Web application framework
- **Docker** – Application containerization
- **npm** – Package and dependency management

## 📂 Project Structure

```text
node-docker-app/
│
├── app.js
├── Dockerfile
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/abhiramss12/node-docker-app.git
```

### 2. Navigate to the project directory

```bash
cd node-docker-app
```

### 3. Install dependencies

```bash
npm install
```

### 4. Run the application

```bash
node app.js
```

## 🐳 Run with Docker

### 1. Build the Docker image

```bash
docker build -t node-docker-app .
```

### 2. Run the Docker container

```bash
docker run -p 3000:3000 node-docker-app
```

*Make sure port 3000 matches the port configured in your application.*

## 🎯 Learning Objectives

- Understanding Node.js application structure
- Working with Express.js
- Managing dependencies using npm
- Creating Docker images
- Running applications inside Docker containers
- Understanding basic containerization and deployment workflows

## 👨‍💻 Author

** Abhiram S S **

**Project:** Node Docker App

**GitHub:** [abhiramss12](https://github.com/abhiramss12)

## 📄 License

This project is intended for learning and educational purposes.
