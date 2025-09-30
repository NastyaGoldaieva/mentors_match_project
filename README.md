# MentorMatch

## Description
MentorMatch is a web application designed to connect mentors and students.  
Users can register and choose their role: **Mentor** or **Student**.  

- **Mentors** can create a profile, list their skills (tags such as Python, Docker, React), manage their students, and provide mentorship services.  
- **Students** can search mentors by username or keywords/tags, view mentor profiles, and connect with them.  
- The platform also supports a simple **chat system**, **task assignment**, **reviews & ratings**, and **session booking**.  

This project aims to provide a simple and effective way for learners to find guidance and for mentors to share their knowledge.

---

## API Endpoints

All data is exchanged in **JSON** format.

### Authentication
- **POST /auth/register**  
  Register a new user.  
  - Request body:
    ```json
    {
      "username": "john_doe",
      "password": "securePassword123",
      "role": "mentor"
    }
    ```
  - Response:
    - `201 Created` with user details (without password)
    - `400 Bad Request` if username is taken

- **POST /auth/login**  
  Log in and receive a JWT token.  
  - Request body:
    ```json
    {
      "username": "john_doe",
      "password": "securePassword123"
    }
    ```
  - Response:
    - `200 OK` with token
    - `401 Unauthorized` if invalid credentials

---

### Users
- **GET /users/{id}**  
  Get user profile (public info).  
  - Response:  
    ```json
    {
      "id": 1,
      "username": "john_doe",
      "role": "mentor",
      "skills": ["Python", "Docker"]
    }
    ```

- **PATCH /users/{id}** *(auth required)*  
  Update user profile (own data).  

---

### Mentors
- **GET /mentors**  
  List all mentors with optional filters.  
  - Query params:
    - `username` (string, optional)
    - `skill` (string, optional)  
  - Example: `/mentors?skill=Python`  

  - Response:
    ```json
    [
      {
        "id": 1,
        "username": "mentor_jane",
        "skills": ["Python", "React"],
        "students_count": 3,
        "rating": 4.8
      }
    ]
    ```

- **GET /mentors/{id}**  
  Get detailed mentor profile.

---

### Students
- **GET /mentors/{id}/students** *(auth: mentor only)*  
  Get the list of students assigned to this mentor.  

- **POST /mentors/{id}/students** *(auth: student only)*  
  Student requests mentorship from a mentor.  

---

### Chat
- **GET /chats/{mentor_id}/{student_id}**  
  Get messages between a mentor and a student.  

- **POST /chats/{mentor_id}/{student_id}**  
  Send a new message.  
  - Request body:
    ```json
    {
      "message": "Hello, I want to start learning Python!"
    }
    ```
  - Response:
    - `201 Created`

---

### Tasks
- **GET /mentors/{id}/tasks** *(auth: mentor only)*  
  Get tasks created for a student.  

- **POST /mentors/{id}/tasks** *(auth: mentor only)*  
  Create a new task for a student.  
  - Request body:
    ```json
    {
      "student_id": 5,
      "title": "Python Homework 1",
      "description": "Solve 10 exercises on loops."
    }
    ```
  - Response:
    - `201 Created`

---

### Reviews & Ratings
- **POST /mentors/{id}/reviews** *(auth: student only)*  
  Add a review and rating for a mentor.  
  - Request body:
    ```json
    {
      "rating": 5,
      "comment": "Great mentor, very helpful!"
    }
    ```
  - Response:
    - `201 Created`

- **GET /mentors/{id}/reviews**  
  Get all reviews for a mentor.  

---

### Recommendations
- **GET /recommendations** *(auth: student only)*  
  Get recommended mentors for a student based on skills, tags, and reviews.  
  - Response:
    ```json
    [
      {
        "id": 2,
        "username": "mentor_alex",
        "skills": ["Data Science", "Python"],
        "rating": 4.9
      }
    ]
    ```

---

### Booking / Calendar
- **POST /mentors/{id}/bookings** *(auth: student only)*  
  Request a time slot with a mentor.  
  - Request body:
    ```json
    {
      "date": "2025-10-01",
      "time": "15:00"
    }
    ```
  - Response:
    - `201 Created`

- **GET /mentors/{id}/bookings** *(auth required)*  
  View mentor’s available and booked sessions.  

---

## Database Schema

Below is the proposed schema (ER diagram):

![Database Schema](db_schema.png)

### Entities
- **Users**: `id`, `username`, `password_hash`, `role`, `skills[]`
- **Mentor_Student**: `id`, `mentor_id`, `student_id`
- **Chats**: `id`, `mentor_id`, `student_id`, `message`, `timestamp`
- **Tasks**: `id`, `mentor_id`, `student_id`, `title`, `description`, `status`
- **Reviews**: `id`, `mentor_id`, `student_id`, `rating`, `comment`, `created_at`
- **Bookings**: `id`, `mentor_id`, `student_id`, `date`, `time`, `status`

---
