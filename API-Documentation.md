#  User

### /user/login
POST credentials for authentication

### /user/signup
POST create new user

### /user/logout
DELETE user session

### /user/enrollments
GET all of my enrollments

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

### /user/progress
GET all of my progresses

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
GET all courses

Require Authentication: TRUE
User Type: Admin

Response Code: 200

### /courses/courseId/getfull
GET a specific course's related course assignments, related enrollments, and task progresses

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
GET a specific course, ALL assignments, tasks, and enrollments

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
GET a specific course, tasks, enrollments and progress for current user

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

PUT to update a specific course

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


### DELETE a specific course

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

GET all enrollments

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

POST a new enrollment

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
* GET all progress for a specific enrollment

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
GET a specific task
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

PUT to update a specific task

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

PUT to update a specific progress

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