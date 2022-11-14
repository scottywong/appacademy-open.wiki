#  User

### /users/login
_POST credentials for authentication_

### /users/signup
_POST create new user_

### /users/logout
_DELETE user session_

### /users/enrollments
_GET all of my enrollments_

```
{
"Enrollments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "userId": 1,
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12",
            "Progress" :
            {
                "id": 1,
                "enrollmentId": 1,
                "assignmentId": 2,
                "completion_status": 0,
                "created_on":  "2022-12-12", 
                "updated_on": "2022-12-12",

            }
        }
    ]
}

```

### /users/progress
_GET all of my progresses_

```
{
   "My Progress" :
   [
        {
            "id": 1,
            "enrollmentId": 1,
            "assignmentId": 1,
            "completion_status": 1
        },
        {
            "id": 2,
            "enrollmentId": 1,
            "assignmentId": 2,
            "completion_status": 0
        }
    ]
}
```


#  Courses

### /courses/
_GET all courses_

Require Authentication: TRUE
User Type: Admin

Response Code: 200

### /courses/courseId/getfull
_GET a specific course's related course assignments, related enrollments, and task progresses_

Require Authentication: TRUE
User Type: Admin

Request Body:
N/A

Response Body
Status Code: 200

```

{
    "id": 1,
    "userId": 1,
    "username": "demo",
    "title": "Sample Title",
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12",
    "Assignments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "taskId": 1,
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12",

        },
        {
            "id": 2,
            "courseId": 1,
            "taskId": 2,
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12",

        },
    ],
    "Enrollments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "userId": 1,
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12",
            "Progress" :
            {
                "id": 1,
                "enrollmentId": 1,
                "assignmentId": 2,
                "completion_status": 0,
                "created_on":  "2022-12-12", 
                "updated_on": "2022-12-12",

            }
        }
    ]
}

```


### /courses/courseId/admin
_GET a specific course, ALL assignments, tasks, and enrollments_

Require Authentication: TRUE

User Type: Admin

Request Body:
N/A

Response Body

Status Code: 200

```
{
    "id": 1,
    "userId": 1,
    "username": "demo",
    "title": "Sample Title",
    "body": "Sample Body",
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12",
    "Assignments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "taskId": 1,
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12"

        },
        {
            "id": 2,
            "courseId": 1,
            "taskId": 2,
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12"

        },
    ],
    "Tasks" :
    [
        {
            "id": 1,
            "userId": 1,
            "Task Detail": 'Blah',
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12"
        }
    ],
    "Enrollments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "userId": 1,
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12"
        }
    ]
}
```
### /courses/courseId/
_GET a specific course, tasks, enrollments and progress for current user_

Require Authentication: TRUE

User Type: Admin, Student

Request Body:
N/A

Response Body

Status Code: 200

```
{
    "id": 1,
    "userId": 1,
    "username": "demo",
    "title": "Sample Title",
    "body": "Sample Body",
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12",
    "Tasks" :
    [
        {
            "id": 1,
            "userId": 1,
            "Task Detail": 'Blah',
            "created_on":  "2022-12-12", 
            "updated_on": "2022-12-12"

        }
    ],
    "My Enrollments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "userId": 1,
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12",
            "Progress": 
            {
                "id": 1,
                "enrollmentId": 1,
                "assignmentId": 1,
                "completion_status": 0
            }
        }
    ]
}
```

_PUT to update a specific course_

Require Authentication: TRUE

User Type: Admin

Request Body

```
{
    "title": "Sample Title"
}
```

Response Body
Status Code: 200

```
{
    "id": 1,
    "userId": 1,
    "username": "demo",
    "title": "Sample Title",
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12",
}
```

_DELETE a specific course_

Require Authentication: TRUE

User Type: Admin

Request Body:
N/A

Response Body

Status Code: 200

```
{
    "message": "Successfully deleted",
    "Status Code": 200
    
}
```
#  Enrollments

### /enrollments

_GET all enrollments_

Require Authentication: TRUE

User Type: Admin

```
{
"Enrollments" :
    [
        {
            "id": 1,
            "courseId": 1,
            "userId": 1,
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12",
            "Progress" :
            {
                "id": 1,
                "enrollmentId": 1,
                "assignmentId": 2,
                "completion_status": 0,
                "created_on":  "2022-12-12", 
                "updated_on": "2022-12-12",

            }
        }
    ]
}

```

_POST a new enrollment_

Require Authentication: TRUE

User Type: Admin, User

Request Body:
```

{
    "id": 1,
    "userId": 1,
}
```

Response Body
Status Code: 201

```

{
    "id": 1,
    "courseId": 1,
    "userId": 1,
    "created_on":  "2022-12-12", 
    "last_update_on": "2022-12-12"

}
```

### /enrollments/enrollmentId/progress
_GET all progress for a specific enrollment

User Type: Admin

Request Body:
N/A

Response Body

Status Code: 200

```
{
   "Progress" :
   [
        {
            "id": 1,
            "enrollmentId": 1,
            "assignmentId": 1,
            "completion_status": 1
        },
        {
            "id": 2,
            "enrollmentId": 1,
            "assignmentId": 2,
            "completion_status": 0
        }
    ]
}
```
#  Tasks

### /tasks/taskId/
_GET a specific task
Require Authentication: TRUE

User Type: Admin, Student

Request Body:
N/A

Response Body:

```
{
    "id": 1,
    "userId": 1,
    "Task Detail": 'Blah',
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12"

}
```

_PUT to update a specific task

Require Authentication: TRUE

User Type: Admin

Request Body

```
{
    "id": 1,
    "userId": 1,
    "Task Detail": 'Blah',
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12"

}
```


Response Body
Status Code: 201

```
{
    "id": 1,
    "userId": 1,
    "Task Detail": 'Updated',
    "created_on":  "2022-12-12", 
    "updated_on": "2022-12-12"

}
```

### /progress/progressId/

_PUT to update a specific progress

Require Authentication: TRUE

User Type: Admin, Student

Request Body
```
{
    "completion_status": 1
}
```

Response Body
Status Code: 201
```
{
    "id": 1,
    "enrollmentId": 1,
    "assignmentId": 1,
    "completion_status": 1
}
```

POST a new progress

Require Authentication: TRUE

User Type: Admin, Student

Request Body

```
{
    "enrollmentId": 1,
    "assignmentId": 1
}
```

Response Body
Status Code: 201

```
{
    "id": 1,
    "enrollmentId": 1,
    "assignmentId": 1,
    "completion_status": 1
}
```