####Note: All APIs receive application/json in the body and also return application/json
## Student 

### Student Create
####Request format and body - POST: 
     {URL}/seatr/rest/students/1
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students/1
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.3421,
       "s_year":"sophomore"
    }

### Student Update
####Request format and body - PUT: 
     {URL}/seatr/rest/students/1
     {
       "external_student_id": <string>, 
       "external_course_id": <string>,
       "s_placement_score": <double>,
       "s_year":<string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students/1
    {
       "external_student_id": 21, 
       "external_course_id": 35,
       "s_placement_score": 20.1421,
       "s_year":"sophomore"
    }

### Student Get
####Request format - GET: 
    {URL}/seatr/rest/students/1?external_student_id=<string>&external_course_id=<string>

####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students/1?external_student_id=21&external_course_id=35


### Student Delete
####Request format - DELETE: 
    {URL}/seatr/rest/students/1?external_student_id=<string>&external_course_id=<string>

####Request Sample
     http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/students/1?external_student_id=21&external_course_id=35

## Course 

### Course Create
####Request format and body - POST: 
    {URL}/seatr/rest/courses/1
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/1
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }

### Course Update
####Request format and body - PUT: 
    {URL}/seatr/rest/courses/1
    {
      "external_course_id": <string>,
      "description": <string>,
      "threshold": <double>,
      "teaching_unit": <string>
    }
####Request Sample
    http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/1
    {
      "external_course_id": 36,
      "description": "Physics 101",
      "threshold": 43.0,
      "teaching_unit": "kinetics"
    }

### Course Get
####Request format - GET: 
    {URL}/seatr/rest/courses/1?external_course_id=<string>

####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/1?external_course_id=36

### Course Get
####Request format - DELETE: 
    {URL}/seatr/rest/courses/1?external_course_id=<string>

####Request Sample
      http://ec2-52-35-118-9.us-west-2.compute.amazonaws.com:8080/seatr/rest/courses/1?external_course_id=36

