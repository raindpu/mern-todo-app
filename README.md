# Todo App

A full-stack MERN todo application with a clean and modern UI.

## Features

- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- View remaining and completed counts
- Persistent storage with MongoDB

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (running locally or provide connection string)

## Installation

### Backend Setup

bash
cd app/backend
npm install


Update `.env` file with your MongoDB connection string if needed.

bash
npm start


Backend will run on http://localhost:5000

### Frontend Setup

bash
cd app/frontend
npm install
npm start


Frontend will run on http://localhost:3000

## Tech Stack

- **Frontend**: React, Axios
- **Backend**: Node.js, Express
- **Database**: MongoDB with Mongoose
- **Styling**: CSS3

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PUT /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo
