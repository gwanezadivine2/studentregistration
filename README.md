# studentregistration
A simple backend API built with Node.js, Express, and MySQL for managing courses.
# FUNCTIONAL REQUIREMENTS.
-The system shall allow registration of students.
-The system shall allow administrators to add and manage courses.
-The system shall allow enrolling students into courses.
-The system shall allow viewing all registered students.
-The system shall allow viewing all available courses.
-The system shall allow viewing enrollments.
# ERD DIAGRAM.
+------------------+          +------------------+          +------------------+
|     Students     |          |     Enrollments  |          |      Courses     |
+------------------+          +------------------+          +------------------+
| id (PK)          |<-------> | id (PK)          | <------> | id (PK)          |
| name             |          | student_id (FK)  |          | course_name      |
| email            |          | course_id (FK)   |          | description      |
| department       |          | enrollment_date  |          +------------------+
+------------------+          +------------------+

# NON-FUNCTIONAL REQUIREMENTS.
Security:Data must be stored securely in the database.
Performance: The system should respond to API requests quickly.
Scalability:The system should support an increasing number of students and courses.


# Project Description
This project is a simple backend API built using Node.js, Express, and MySQL.
It allows users to add and manage courses using HTTP requests.

 # System Architecture
Client (Postman / Browser)
        ↓
Backend Server (Node.js + Express)
        ↓
Database (MySQL)

 # Technologies Used
- Node.js
- Express.js
- MySQL
- Postman
- GitHub

 # Database Design
 Entity: Course
Attributes:
- id (Primary Key)
- course_name
- description
  Entity:students
  Attributes:
  -id(primary key)
  -full-name
  -email
  Entity:Enrollemts
  Attributes:
  -enrollemt_id
  -student_id(foreign key)
  -course_id(foreign key)

 # API Endpoints

# POST /courses
 Description: Adds a new course to the database

*Request Body:*
{
  "course_name": "Web Development",
  "description": "Learn HTML, CSS, and JavaScript"
}

  Response:
{
  "message": "Course added successfully"
}
 GET /courses
Description: Retrieves all courses from the database

Response:
json
[
  {
    "id": 1,
    "course_name": "Web Development",
    "description": "Learn HTML, CSS and JavaScript"
  }
]
 Installation & Setup
1. Clone the repository
git clone https://github.com/your-username/course-management-api.git

2.install dependencies:
npm install

3.CREATE A MYSQL DATABASE:
CREATE DATABASE studentregistration;

4.CREATE THE COURSE TABLE:
CREATE TABLE courses(
id INT AUTO_INCREMENT PRIMARY KEY,
  course_name VARCHAR(100),
  description TEXT);
  
node server.js
Testing the API:

The API was tested using Postman.
1. Open Postman
2. Select POST method
3. Use URL:
4. Set Body → raw → JSON
5. Send course data

 Project Structure:
 student-registration-api/
│── server.js
│── db.js
│── package.json
│── package-lock.json


 Author:

- Name: GWANEZA DIVINE
- Course: TVET Backend System Design









}

