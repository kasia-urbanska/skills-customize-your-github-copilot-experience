# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a REST API with FastAPI that supports creating, reading, updating, and deleting task records using typed request and response data.

## 📝 Tasks

### 🛠️ Create the FastAPI Application

#### Description
Set up a FastAPI application and define a Pydantic model for task records.

#### Requirements
Completed program should:

- Create a FastAPI application instance.
- Define a task model with `id`, `title`, `description`, and `completed` fields.
- Use an in-memory list to store task records.
- Run the application with Uvicorn.

### 🛠️ Add Create and Read Endpoints

#### Description
Add endpoints that create tasks and return task records.

#### Requirements
Completed program should:

- Provide a `POST /tasks` endpoint that adds a task and returns the created task.
- Provide a `GET /tasks` endpoint that returns all tasks.
- Provide a `GET /tasks/{task_id}` endpoint that returns a specific task.
- Return a `404` response when a requested task does not exist.

### 🛠️ Add Update and Delete Endpoints

#### Description
Complete the API by allowing clients to update and remove task records.

#### Requirements
Completed program should:

- Provide a `PUT /tasks/{task_id}` endpoint that updates an existing task.
- Provide a `DELETE /tasks/{task_id}` endpoint that removes an existing task.
- Return a `404` response when an update or delete targets a missing task.
- Return the updated task from the update endpoint and a confirmation message from the delete endpoint.

### 🛠️ Validate API Behavior

#### Description
Test the API endpoints and verify that FastAPI handles request validation correctly.

#### Requirements
Completed program should:

- Use the FastAPI interactive documentation to test every endpoint.
- Submit invalid request data and confirm that FastAPI returns a `422` validation response.
- Verify that create, read, update, and delete operations produce the expected status codes and response bodies.
