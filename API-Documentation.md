
####Note: All APIs receive application/json in the body and also return application/json

# APIs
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

**[Get Recommended Tasks](#get-recommended-tasks)**

**[Submit KC](#submit-kc)**

**[Submit KC Task](#submit-kc-task)**

**[Copy KC Mapping between analyzers](#copy-kc-mapping-between-analyzers)**



## Student 

### Student Create
####Request format and body - POST: 
     {URL}/seatr/rest/analyzer/<Integer>/students
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.3421,
       "s_year":"sophomore"
    }
####Output sample
    {
      "message": "student created",
      "status": "success"
    }


### Student Update
####Request format and body - PUT: 
     {URL}/seatr/rest/analyzer/<Integer>/students
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.1421,
       "s_year":"sophomore"
    }

####Output sample
    {
      "message": "student updated",
      "status": "success"
    }


### Student Get
####Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/students?external_student_id=<string>&external_course_id=<string>

####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students?external_student_id=21&external_course_id=35

####Output sample
      {
        "external_course_id": "36",
        "external_student_id": "20",
        "s_placement_score": 20.3421,
        "s_year": "sophomore"
      }

### Student Delete
####Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/students?external_student_id=<string>&external_course_id=<string>

####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/students?external_student_id=21&external_course_id=35

####Output sample
      {
        "message": "student analyzer record deleted",
        "status": "success"
      }

### Student Delete All Analyzers
####Request format - DELETE: 
    {URL}/seatr/rest/students?external_student_id=<string>&external_course_id=<string>

####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students?external_student_id=21&external_course_id=35

####Output sample
      {
        "message": "student deleted",
        "status": "success"
      }

## Course 

### Course Create
####Request format and body - POST: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }
####Output sample
    {
      "message": "course created",
      "status": "success"
    }

### Course Update
####Request format and body - PUT: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }
####Output sample
    {
      "message": "course updated",
      "status": "success"
    }
### Course Get
####Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/?external_course_id=<String>

####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/?external_course_id=36

####Output sample
    {
      "description": "Physics 101",
      "external_course_id": "36",
      "teaching_unit": "kinetics",
      "threshold": 43
    }

### Course Delete
####Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/courses/?external_course_id=<String>

####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/courses/?external_course_id=36

####Output sample
      {
        "message": "course analyzer record deleted",
        "status": "success"
      }


### Course Delete All Analyzers
####Request format - DELETE: 
    {URL}/seatr/rest/courses/?external_course_id=<string>

####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/?external_course_id=36

####Output sample
      {
        "message": "course deleted",
        "status": "success"
      }

## Task 

### Task Create
####Request format and body - POST: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks
    {
      "external_course_id": <string>,
      "external_task_id": <string>,
      "s_difficulty_level": <double>
    }
####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks
    {
      "external_course_id": 35,
      "external_task_id": "45",
      "s_difficulty_level": 10
    }
####Output Sample
    {
      "message": "task created",
      "status": "success"
    }

### Task Update
####Request format and body - PUT: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks
    {
      "external_course_id": <string>,
      "external_task_id": <string>,
      "s_difficulty_level": <double>
    }
####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks
    {
      "external_course_id": 35,
      "external_task_id": "45",
      "s_difficulty_level": 112
    }
####Output Sample
    {
      "message": "task updated",
      "status": "success"
    }

### Task Get
####Request format - GET: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks?external_task_id=<String>&external_course_id=<String>

####Request Sample
       http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks?external_task_id=45&external_course_id=36

####Output Sample
    {
      "external_course_id": "36",
      "external_task_id": "45",
      "s_difficulty_level": 112
    }

### Task Delete
####Request format - DELETE: 
    {URL}/seatr/rest/analyzer/<Integer>/tasks?external_course_id=<String>&external_task_id=<String>

####Request Sample
        http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/tasks?external_course_id=36&external_task_id=45

####Output Sample
    {
      "message": "task analyzer record deleted",
      "status": "success"
    }

### Task Delete All Analyzers
####Request format - DELETE: 
    {URL}/seatr/rest/tasks?external_task_id=<String>&external_course_id=<String>

####Request Sample
       http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/tasks?external_task_id=45&external_course_id=35

####Output Sample
    {
      "message": "task deleted",
      "status": "success"
    }

## Submit Task Response

### Student Task Create
####Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/studenttasks
    {
      "external_student_id": <String>, 
      "external_course_id": <String>,
      "external_task_id": <String>,
      "d_status": <String>,
      "d_time_lastattempt": <Integer>
    }
####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/studenttasks
    {
      "external_student_id": 20, 
      "external_course_id": 35,
      "external_task_id": 43,
      "d_status": "done",
      "d_time_lastattempt": 1455410167
    }
####Output Sample
    {
      "message":"student_task created",
      "status":"success"
    }

##Get Recommended Tasks

####Request format - GET: 
    {URL}/seatr/rest/gettasks?external_student_id=<String>&external_course_id=<String>&number_of_tasks=<String>

####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/gettasks?external_student_id=20&external_course_id=36&number_of_tasks=10

####Output Sample
    [
     "45"
    ]

## Submit KC
####Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/kc/createkc/
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "s_unit": 10
    }
####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/kc/createkc/
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "s_unit": 10
    }
####Output Sample
    {
      "message": "kc created",
      "status": "success"
    }

## Submit KC-Task
####Request format and body - POST: 
    {URL}/seatr/rest/analyzer/1/kc/mapkctask
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "external_task_id": "43",
      "min_mastery_level": 10
    }
####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/analyzer/1/kc/mapkctask
    {
      "external_course_id": 35,
      "external_kc_id": "210",
      "external_task_id": "43",
      "min_mastery_level": 10
    }
####Output Sample
    {
      "message": "KC task map created",
      "status": "success"
    }

### Copy KC Mapping between analyzers
####Request format - POST: 
    {URL}/seatr/rest/copykcmap
    {
        "replace": <Boolean>,
        "external_course_id": <Integer>,
        "from_analyzer_id": <Integer>,
        "to_analyzer_id": <Integer>
    }

####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/copykcmap
    {
        "replace": false,
        "external_course_id": 37,
        "from_analyzer_id": 1,
        "to_analyzer_id": 2
    }

####Output Sample
    {
      "message": "knowledge component - task mapping copied",
      "status": "success"
    }