
#### Note: All APIs receive application/json in the body and also return application/json

# APIs
**[Authenication](#authentication)**
- [SuperAdmin UserCreate](#superadmin-usercreate)
- [Basic Auth](#basic-auth)

**[Student](#student)**
- [Student Create](#student-create)
- [Student Update](#student-update)
- [Student Get](#student-get)
- [Student Delete](#student-delete)
- [Student Delete All Analyzers](#student-delete-all-analyzers)

**[Course](#course)**
- [Course Create](#course-create)
- [Course Update](#course-update)
- [Course Get](#course-get)
- [Course Delete](#course-delete)
- [Course Delete All Analyzers](#course-delete-all-analyzers)

**[Task](#task)**
- [Task Create](#task-create)
- [Task Update](#task-update)
- [Task Get](#task-get)
- [Task Delete](#task-delete)
- [Task Delete All Analyzers](#task-delete-all-analyzers)

**[Submit Task Response](#submit-task-response)**

**[Initialization for recommended tasks](#initialization-for-recommended-tasks-2)**

**[Get Recommended Tasks-1](#get-recommended-tasks-1)**
**[Get Recommended Tasks-2](#get-recommended-tasks-2)**
**[Get Recommended Tasks-3](#get-recommended-tasks-3)**

**[Submit KC](#submit-kc)**

**[Submit KC Task](#submit-kc-task)**

**[Copy KC Mapping between analyzers](#copy-kc-mapping-between-analyzers)**

**[Response Codes](#response-codes)**

**[Error Messages](#error-messages)**

## Authentication

### SuperAdmin UserCreate
#### Request format and body - POST: 
Before doing this, a superadmin user has to be created manually by first generating the encrypted password using the Java console program found in seatr/src/main/java/com/asu/seatr/auth/AuthenticationService.java and insert using the following sql statement in seatr database on the server -  
insert into user(id, password, username) values(0, "\<encrypted password\>","superadmin");
Once this is done, use the username and unencrypted password to generate the Basic auth headers.

     {URL}/seatr/rest/superadmin/users

     {
         "username": <string>,
         "password": <string>
     }
     Use Basic Auth - add header fields with superadmin's username password

#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students

    {
        "username": "chemistry",
        "password": "chemistry001"
    }
#### Output sample
    {
      "message": "user created",
      "status": "success"
    }

### Basic Auth
    Rule: User can access only those courses that were created by the user.
    The username and password should be set as Basic Auth Authorization header for every request. If not an authorization error will be thrown

## Student 

### Student Create
#### Request format and body - POST: 
     {URL}/seatr/rest/analyzer/<Integer>/students
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.3421,
       "s_year":"sophomore"
    }
#### Output sample
    {
      "message": "student created",
      "status": "success"
    }

### Student Update
#### Request format and body - PUT: 
     {URL}/seatr/rest/analyzer/<Integer>/students
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.1421,
       "s_year":"sophomore"
    }

#### Output sample
    {
      "message": "student updated",
      "status": "success"
    }

### Student Get
#### Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/students?external_student_id=<string>&external_course_id=<string>

#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students?external_student_id=21&external_course_id=35

#### Output sample
      {
        "external_course_id": "36",
        "external_student_id": "20",
        "s_placement_score": 20.3421,
        "s_year": "sophomore"
      }

### Student Delete
#### Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/students?external_student_id=<string>&external_course_id=<string>

#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students?external_student_id=21&external_course_id=35

#### Output sample
      {
        "message": "student analyzer record deleted",
        "status": "success"
      }
#### Possible Response Codes
* Success - 200 OK
* Error - 404 Not Found
* Invalid Request - 400 Bad Request

### Student Delete All Analyzers
#### Request format - DELETE: 
    {URL}/seatr/rest/students?external_student_id=<string>&external_course_id=<string>

#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students?external_student_id=21&external_course_id=35

#### Output sample
      {
        "message": "student deleted",
        "status": "success"
      }

## Course 

### Course Create
#### Request format and body - POST: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }
#### Output sample
    {
      "message": "course created",
      "status": "success"
    }

### Course Update
#### Request format and body - PUT: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }
#### Output sample
    {
      "message": "course updated",
      "status": "success"
    }
### Course Get
#### Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/?external_course_id=<String>

#### Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/?external_course_id=36

#### Output sample
    {
      "description": "Physics 101",
      "external_course_id": "36",
      "teaching_unit": "kinetics",
      "threshold": 43
    }

### Course Delete
#### Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/?external_course_id=<String>

#### Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/?external_course_id=36

#### Output sample
      {
        "message": "course analyzer record deleted",
        "status": "success"
      }


### Course Delete All Analyzers
#### Request format - DELETE: 
    {URL}/seatr/rest/courses/?external_course_id=<string>

#### Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/?external_course_id=36

#### Output sample
      {
        "message": "course deleted",
        "status": "success"
      }

## Task 

### Task Create
#### Request format and body - POST: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks
    {
      "external_course_id": <string>,
      "external_task_id": <string>,
      "s_difficulty_level": <double>
    }
#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks
    {
      "external_course_id": 35,
      "external_task_id": "45",
      "s_difficulty_level": 10
    }
#### Output Sample
    {
      "message": "task created",
      "status": "success"
    }

### Task Update
#### Request format and body - PUT: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks
    {
      "external_course_id": <string>,
      "external_task_id": <string>,
      "s_difficulty_level": <double>
    }
#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks
    {
      "external_course_id": 35,
      "external_task_id": "45",
      "s_difficulty_level": 112
    }
#### Output Sample
    {
      "message": "task updated",
      "status": "success"
    }

### Task Get
#### Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks?external_task_id=<String>&external_course_id=<String>

#### Request Sample
       http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks?external_task_id=45&external_course_id=36

#### Output Sample
    {
      "external_course_id": "36",
      "external_task_id": "45",
      "s_difficulty_level": 112
    }

### Task Delete
#### Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks?external_course_id=<String>&external_task_id=<String>

#### Request Sample
        http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks?external_course_id=36&external_task_id=45

#### Output Sample
    {
      "message": "task analyzer record deleted",
      "status": "success"
    }

### Task Delete All Analyzers
#### Request format - DELETE: 
    {URL}/seatr/rest/tasks?external_task_id=<String>&external_course_id=<String>

#### Request Sample
       http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/tasks?external_task_id=45&external_course_id=35

#### Output Sample
    {
      "message": "task deleted",
      "status": "success"
    }

## Submit Task Response

### Student Task Create
#### Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/studenttasks
    {
      "external_student_id": <String>, 
      "external_course_id": <String>,
      "external_task_id": <String>,
      "d_status": <String>,
      "d_time_lastattempt": <Integer>
    }
#### Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/studenttasks
    {
      "external_student_id": 20, 
      "external_course_id": 35,
      "external_task_id": 43,
      "d_status": "done",
      "d_time_lastattempt": 1455410167
    }
#### Output Sample
    {
      "message":"student_task created",
      "status":"success"
    }

## Initialization for Recommended Tasks 2
### Initialization for Student-Knowledge Component
#### Request format - GET:
    {URL}/seatr/rest/analyzer/2/studenttasks/initstukc/
#### Request Sample
    localhost:8080/seatr/rest/analyzer/2/studenttasks/initstukc/

### Initialization for Task Utility
#### Request format - GET:
    {URL}/seatr/rest/analyzer/2/studenttasks/initutility/
#### Request Sample
    localhost:8080/seatr/rest/analyzer/2/studenttasks/initutility/

### Initialization for Recommended Tasks
#### Request format - GET:
    {URL}/seatr/rest/analyzer/2/studenttasks/inittasks?number_of_tasks=<Integer>/
#### Request Sample
    localhost:8080/seatr/rest/analyzer/2/studenttasks/inittasks?number_of_tasks=3/


## Get Recommended Tasks 1

#### Request format - GET: 
    {URL}/seatr/rest/analyzer/1/gettasks?external_student_id=<String>&external_course_id=<String>&number_of_tasks=<Integer>

#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/gettasks?external_student_id=20&external_course_id=36&number_of_tasks=10

#### Output Sample
    [
     "45"
    ]

## Get Recommended Tasks 2

#### Request format - GET: 
    {URL}/seatr/rest/analyzer/1/gettasks?external_student_id=<String>&external_course_id=<String>&number_of_tasks=<Integer>

#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/gettasks?external_student_id=20&external_course_id=36&number_of_tasks=10

#### Output Sample
    [
     "45"
    ]

## Get Recommended Tasks 3

#### Request format - GET: 
    {URL}/seatr/rest/analyzer/3/gettasks?external_student_id=<String>&external_course_id=<String>&number_of_tasks=<Integer>

#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/gettasks?external_student_id=20&external_course_id=36&number_of_tasks=10

#### Output Sample
    [
     "45"
    ]

## Submit KC
#### Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/kc/createkc/
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "s_unit": 10
    }
#### Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/kc/createkc/
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "s_unit": 10
    }
#### Output Sample
    {
      "message": "kc created",
      "status": "success"
    }

## Submit KC-Task
#### Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/kc/mapkctask
    {
      "replace" : <Boolean>,
      "tkaReader":[
        {
         "external_course_id": <Integer>,
         "external_kc_id": <Integer>,
         "external_task_id": <Integer>,
         "min_mastery_level": <Integer>
        }
      ]
    }
#### Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/kc/mapkctask
    {
      "replace" : "true",
      "tkaReader":[
        {
         "external_course_id": 37,
         "external_kc_id": "212",
         "external_task_id": "49",
         "min_mastery_level": 10
        },
        {
         "external_course_id": 37,
         "external_kc_id": "212",
         "external_task_id": "50",
         "min_mastery_level": 10
        }

        ]
      }
#### Output Sample
    {
      "message": "KC task map created",
      "status": "success"
    }

### Copy KC Mapping between analyzers
#### Request format - POST: 
    {URL}/seatr/rest/copykcmap
    {
        "replace": <Boolean>,
        "external_course_id": <Integer>,
        "from_analyzer_id": <Integer>,
        "to_analyzer_id": <Integer>
    }

#### Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/copykcmap
    {
        "replace": false,
        "external_course_id": 37,
        "from_analyzer_id": 1,
        "to_analyzer_id": 2
    }

#### Output Sample
    {
      "message": "knowledge component - task mapping copied",
      "status": "success"
    }

## Response Codes
### POST
       * Success - 201 Created 
       * Error - 200 OK
       * Invalid Request - 400 Bad Request
### PUT
       * Success - 200 OK 
       * Error - 404 Not Found
       * Invalid Request - 400 Bad Request

### GET
       * Success - 200 OK 
       * Error - 404 Not Found
       * Invalid Request - 400 Bad Request

### DELETE
       * Success - 200 OK 
       * Error - 404 Not Found
       * Invalid Request - 400 Bad Request


## Error messages
        STUDENT_NOT_FOUND("student not found"),
	STUDENT_CREATED("student created"),
	STUDENT_ANALYZER_DELETED("student analyzer record deleted"),
	STUDENT_DELETED("student deleted"),
	BAD_REQUEST("bad request"), 
	STUDENT_UPDATED("student updated"), 
	STUDENT_ALREADY_PRESENT("student already present"),
	COURSE_NOT_FOUND("course not found"),
	COURSE_ANALYZER_NOT_FOUND("course analyzer is not found"),
	COURSE_CREATED("course created"),
	COURSE_ANALYZER_DELETED("course analyzer record deleted"),
	COURSE_DELETED("courese deleted"),
	COURSE_UPDATED("course updated"),
	COURSE_ALREADY_PRESENT("course already present"),
	TASK_NOT_FOUND("task not found"),
	TASK_CREATED("task created"),
	TASK_ANALYZER_DELETED("task analyzer record deleted"),
	TASK_DELETED("task deleted"),
	TASK_UPDATED("task updated"),
	TASK_ALREADY_PRESENT("task already present"),
	STUDENT_TASK_NOT_FOUND("student_task not found"),
	STUDENT_TASK_CREATED("student_task created"),
	STUDENT_TASK_ANALYZER_DELETED("student_task analyzer record deleted"),
	STUDENT_TASK_DELETED("student_task deleted"),
	STUDENT_TASK_UPDATED("student_task updated"),
	STUDENT_TASK_ALREADY_PRESENT("student_task already present"),
	NO_TASK_PRESENT_FOR_COURSE("no tasks present for given course"),
	KC_NOT_FOUND("knowledge component not found"),
	NO_TASK_PRESENT("no tasks present for given course"), 
	STUDENT_ANALYZER_NOT_FOUND("student analyzer not found for the given data"), 
	STUDENT_PROPERTY_NULL("student property is null"), 
	COURSE_PROPERTY_NULL("course property is null"),
	NO_ANALYZER_FOR_KC("no analyzer record found for given kc"),
	KC_NOT_FOUND_FOR_TASK("no knowledge componenent found for given task"),
	KC_PROPERTY_NULL("kc property is null"),
	KC_CREATED("kc created"),
	TASK_PROPERTY_NULL("Task property is null"),
	STUDENT_TASK_PROPERTY_NULL("Student Task property is null"),
	KC_ALREADY_PRESENT("Knowledge Component already present"),
	KC_TASK_MAP_ALREADY_PRESENT("kc task map already present"),
	KC_TASK_CREATED("KC task map created"), 
	COURSE_ANALYZER_ALREADY_PRESENT("course analyzer already present"),
	STUDENT_ANALYZER_ALREADY_PRESENT("student analyzer already present"),
	COURSE_ANALYZER_UPDATED("course analyzer mapping is updated."),
	TASK_ANALYZER_NOT_FOUND("task analyzer not found"),
	TASK_ANALYZER_ALREADY_PRESENT("task analyzer already present"),
	ANALYZER_NOT_FOUND("The specified analyzer is not found."), 
	COURSE_ANALYZER_MAP_NOT_FOUND("course analyzer mapping not found"), 
	KC_NOT_FOUND_FOR_COURSE("no knowledge component found for the given course"), 
	KC_TASK_MAP_COPIED("knowledge component - task mapping copied"); 
