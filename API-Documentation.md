####Note: All APIs receive application/json in the body and also return application/json
## Student 

### Student Create
####Request format - POST: 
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
####Request format - PUT: 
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