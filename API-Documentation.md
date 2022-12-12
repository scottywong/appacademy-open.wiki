#  User

### /auth/login
_POST credentials for authentication_

### /auth/signup
_POST create new user_

### /auth/logout
_DELETE user session_

### /users/'userId'
_Get User by Id session_

Require Authentication: TRUE

{
  "email": "demo@aa.io", 
  "id": 1, 
  "profile": "Admin", 
  "username": "Demo"
}

### /users/enrollments
_GET all of my enrollments_
Require Authentication: TRUE

### /users/progresses
_GET all of my progresses_

#  Courses

### /courses/
_GET all courses_

Require Authentication: TRUE
Response Code: 200


### /courses/courseId/
_GET a specific course, tasks, enrollments and progress for current user_
Require Authentication: TRUE

_POST to create a specific course_
Require Authentication: TRUE
User Type: Admin

_POST to update a specific course_
Require Authentication: TRUE
User Type: Admin


_DELETE a specific course_
Require Authentication: TRUE
User Type: Admin


### /courses/courseId/enrollments
_GET all enrollments for a specific course_
Require Authentication: TRUE

### /courses/courseId/assignements
_GET all assignments for a specific course_
Require Authentication: TRUE



#  Tasks
### /tasks/
_GET all tasks
Require Authentication: TRUE

_POST to create a task


### /tasks/taskId/
_GET a specific task
Require Authentication: TRUE

_POST to update a specific task
Require Authentication: TRUE
User Type: Admin

_DELETE to create a task
Require Authentication: TRUE
User Type: Admin

### /tasks/taskId/assignments
_GET all assignments associated to specific task
Require Authentication: TRUE

# Progresses

### /progresses/progressId/
_POST to update a specific progress
Require Authentication: TRUE
User Type: Admin

_DELETE to update a specific progress
Require Authentication: TRUE
User Type: Admin

#  Enrollments

### /enrollments

_GET all enrollments_
Require Authentication: TRUE
User Type: Admin


_GET enrollments by id_
Require Authentication: TRUE
User Type: Admin

_DELETE enrollment by id_
Require Authentication: TRUE
User Type: Admin

### /enrollments/list
_POST new enrollments_
Require Authentication: TRUE
