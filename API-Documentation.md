#  User

### /auth/login
_POST credentials for authentication_

### /auth/signup
_POST create new user_

### /auth/logout
_DELETE user session_

### /users/'<int:id>'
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
{
  "2": {
    "Assignments": [
      {
        "Task": {
          "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
          "detail": " Learning Boost\n        Welcome to your warm-up. Please take no more than 5 minutes to answer the following questions. You may use any resource you like, including notes, documentation, and MDN.\n        For questions that ask you to guess what certain code will evaluate to, do not use a repl before guessing what the answer should be.\n        ", 
          "id": 2, 
          "title": "Week 2 - Learning Boost", 
          "updated_on": null, 
          "userId": 2, 
          "username": "marnie"
        }, 
        "courseId": 2, 
        "course_title": "Week 2 - Intermediate Functions", 
        "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
        "id": 2, 
        "taskId": 2, 
        "updated_on": null
      }, 
      {
        "Task": {
          "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
          "detail": "<p>Test Welcome!</p>", 
          "id": 1, 
          "title": "Week 1 - First Day Welcome", 
          "updated_on": "Sun, 11 Dec 2022 07:57:08 GMT", 
          "userId": 1, 
          "username": "Demo"
        }, 
        "courseId": 2, 
        "course_title": "Week 2 - Intermediate Functions", 
        "created_on": "Thu, 08 Dec 2022 15:42:33 GMT", 
        "id": 16, 
        "taskId": 1, 
        "updated_on": null
      }
    ], 
    "courseId": 2, 
    "course_title": "Week 2 - Intermediate Functions", 
    "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
    "id": 2, 
    "notes": "Intermediate Functions", 
    "updated_on": null, 
    "userId": 1, 
    "username": "Demo"
  }
}

### /users/progresses
_GET all of my progresses_

{
  "2": {
    "assignmentId": 2, 
    "completion_status": 1, 
    "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
    "enrollmentId": 2, 
    "id": 2, 
    "updated_on": "Mon, 12 Dec 2022 21:13:22 GMT", 
    "userId": 1, 
    "username": "Demo"
  }, 
  "3": {
    "assignmentId": 3, 
    "completion_status": 0, 
    "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
    "enrollmentId": 3, 
    "id": 3, 
    "updated_on": "Mon, 12 Dec 2022 21:13:25 GMT", 
    "userId": 1, 
    "username": "Demo"
  }
}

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

#  Courses

### /courses/
_GET all courses_

Require Authentication: TRUE
Response Code: 200

{
  "1": {
    "Assignments": [
       {
        "Task": {
          ...
        }, 
        ...
       }
    ],
    "Enrollments": [
        {
        "Assignments": [
          { "Task": {
              ...
            },
           ...
     ],
    "body": "test", 
    "created_on": "Mon, 28 Nov 2022 01:39:57 GMT", 
    "id": 1, 
    "title": "Week 1 - Intro to Javascripts", 
    "updated_on": "Sun, 11 Dec 2022 19:27:48 GMT", 
    "userId": 1, 
    "username": "Demo"
  }
}

```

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

_POST to update a specific course_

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
    "created_on":  "2022-12-12", ``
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