### /user/login
* POST credentials for authentication

### /user/signup
* POST create new user

### /user/logout
* DELETE user session

### /user/enrollments
* GET my enrollments

### /user/task_progress
* GET my task progresses

Response Code: 200


```
{
    "Questions" :
    [
        {
            "id": 1,
            "userId": 1,
            "username": "demo",
            "title": "Sample Title",
            "body": "Sample Body",
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12"
        },
        {
            "id": 2,
            "userId": 1,
            "username": "demo",
            "title": "Sample Title",
            "body": "Sample Body",
            "created_on":  "2022-12-12", 
            "last_update_on": "2022-12-12"
        }
    ]
}  
```



### /user/answers
* GET my answers

### /courses/courseId/getfull
* GET a specific course's related course tasks, related enrollments, and task progresses

### /courses/courseId/
* GET a specific course, it's course assignments and enrollments
* PUT to update a specific course
* DELETE a specific course

### /enrollments/enrollmentId/progress
* GET all progress for a specific enrollment

### /task/taskId/
* GET a specific task
* PUT to update a specific task
* DELETE a specific course

### /progress/progressId/
* PUT to update a specific progress
* POST a new progress

