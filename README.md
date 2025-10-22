# Task List Backend API

This repository contains the backend API for the **Task List** application, implemented with **Firebase Functions**, **Express**, and **Firestore**.

---

## Table of Contents
- [Overview](#overview)
- [Technologies](#technologies)
- [Installation](#installation)
- [Running Locally](#running-locally)
- [API Routes](#api-routes)
- [Health Check](#health-check)
- [Deployment](#deployment)

---

## Overview
The backend provides API endpoints for user authentication and task management. It's built on Firebase Functions and stores data in Firestore.

---

## Technologies
- Node.js
- Firebase Functions
- Firestore
- Express.js
- CORS

---

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
Install dependencies:
npm install
Running Locally
Start the Firebase emulator:
firebase emulators:start
The API will be available at http://localhost:5001/<project-id>/us-central1/api.
API Routes
Authentication
POST /login - Log in a user
Request body: { email: string }
Response: user info or error
POST /register - Register a new user
Request body: { email: string }
Response: user info or error
Tasks
GET /tasks - Retrieve all tasks
Response: Array of tasks
POST /tasks - Add a new task
Request body example:
{
  "titulo": "Task title",
  "descripcion": "Task description",
  "fecha_creacion": "2025-10-21T12:00:00Z",
  "estado": false
}
Response: Created task
PUT /tasks/:id - Update a task
Request body: Partial task object (fields to update)
Response: Updated task
DELETE /tasks/:id - Delete a task
Response: Deleted task id
Health Check
GET /health
Returns "API Running!" to verify that the backend is active.
Deployment
Make sure you are logged into Firebase CLI:
firebase login
Deploy functions:
firebase deploy --only functions
The API will be hosted at:
https://<project-id>.cloudfunctions.net/api
Notes
Firestore is initialized in the index.js using admin.initializeApp().
CORS is enabled for all origins.
JSON request bodies are automatically parsed with express.json().