### analyzer

| Column | Description |
| -------| ----------- |
| id     |             |
| name   |             |
| description   |      |

### course

| Column      | Description |
| --------    | ---- |
| id          |      |
| external_id |      |
| description |      |

### course_analyzer_map

| Column      | Description |
| --------    | ---- |
| id          |      |
| course_id   |      |
| analyzer_id |      |
| active      |      |

### c_a1
Analyzer A1: This table is going to store the properties of the course for Analyzer A1. 
Naming convention: c_a\<analyzer_id\>

| Column   | Description |
| -------- | ---- |
| id       |      |
| course_id     | Foreign key to course table |
| prop_1   | static property   |
| prop_2   | static property   |
| state_1   | dynamic property   |
| state_2   | dynamic property   |
| state_3   | dynamic property   |

And similarly for the other analyzers - c_a2, c_a3 .... The prop_* rows are static properties whose values are set when the course is defined, and do not change while the course is running.  Examples would be the level of mastery required to move on to the next unit (e.g., 80% correct), the number of quiz attempts allowed, etc.  The state_* rows are dynamic properties whose values change as the course is running, but the value of the property does not depend on the student.   Examples are the unit of the course that the instructor is currently teaching, whether tasks on exam 3 can be done as review, etc. However, only the analyzer knows which rows are static and which are dynamic.  Seatr doesn't care about this distinction. 

### student

| Column   | Description |
| -------- | ---- |
| id       |      |
| external_id |   |
| course_id|      |

The user's id is unique only within a course.  That is, id=5 can be used in two different course and would denote two possibly different people. 

### s_a1
Analyzer A1: This table is going to store the properties of Users for Analyzer A1.  
Naming convention: s_a\<analyzer_id\>

| Column   | Description |
| -------- | ---- |
| id       |      |
| student_id     | Foreign key to user table |
|course_id | Foreign key to course table |
| prop_1   | static property   |
| prop_2   | static property   |
| state_1   | dynamic property   |
| state_2   | dynamic property   |
| state_3   | dynamic property   |

And similarly for the other analyzers - s_a2, s_a3 .... The prop_* rows are static properties whose values are set when the student is defined, and do not change while the course is running.  Examples would be their score on a placement exam or their year (freshman, sophomore..).  The state_* rows are dynamic properties whose values change as the course is running.   Examples are the total duration on the system, number of sessions, number of tasks done, etc.  However, only the analyzer knows which rows are static and which are dynamic.  Seatr doesn't care about this distinction. 

### task
Each task is going to be recorded on this table, from course_id we can find the analyzer, we join with that particular (t_analyzer) table to find the properties for that task.

| Column      | Description |
| --------    | ---- |
| id          |      |
| external_id |      |
| course_id|      |
Task ids are unique only within a course.  Thus, id=5 in one course denotes a different task than id=5 in a different course. 
 
### t_a1
Analyzer A1's task properties table. Naming convention - t_a\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| id          |      |
| task_id     |   Foreign key to task table   |
| course_id   | Foreign key to course table   |
| prop_1      |      |
| prop_2      |      |
| state_1      |      |

And similarly for other analyzers - t_a1, t_a2 ... These properties represent information about tasks which does not depend on the student.  Some properties might be static, such as: which unit of the course the task belongs to, the difficulty level of the task, whether the task is multiple-choice or open response, etc.  Other properties might be dynamic, such as:  whether the instructor has blocked access to this task because it is on a future exam.  Only the analyzer cares which properties are static and which are dynamic.

### student_task
In order to access the state of a task per student, we need this index:

| Column      | Description |
| --------    | ---- |
| id        |      |
| student_id| foreign key to student table, internal student id |
| task_id |        |

There is no need to add course_id here since we can uniquely identify the student/course using the internal student_id

### st_a1
Analyzer A1's student-task state table. Naming convention - st_a\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| id          |      |
| st_id     |   Foreign key to student_task table   |
| state_1      |      |
| state_2      |      |
| state_3      |      |

And similarly for other analyzers - st_a1, st_a2 ...  These properties represent of the state of the task for this student.  It is hard to think of static examples, but examples of dynamic properties are: whether or not the student has done this task, how long the student spent the last time this task was done, the recommendation priority of this task, whether this task is in the unit of the course that the student is currently working on.  


### KC
Each knowledge component (KC) is going to be recorded on this table, from the course_id we can find the analyzer.

| Column      | Description |
| --------    | ---- |
| id          |      |
| course_id|      |

KC ids are unique only within a course.  Thus, id=5 in one course denotes a different KC than id=5 in a different course. 

### tk_a1
Analyzer A1's task_KC properties table. Naming convention - tk_a\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| task_id     |   Foreign key to task table   |
| kc_id     |   Foreign key to kc table   |
| prop_1      |      |
| prop_2      |      |
| state_1      |      |

And similarly for other analyzers - tk_a1, tk_a2 ... These properties represent information about the relationship between a KC and a task.  This table is usually used simply to indicate whether a task involves a KC.  If so, there is a row in the table.  If not, then there is no row in the table.  Thus, no properties are needed, and that table only has two columns, task_id and kc_id.  Such a table is called a Q-matrix in the literature.  However, we can allow analyzers to include static and dynamic properties in the table.

### k_a1
Analyzer A1's task properties table. Naming convention - k_a\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| kc_id     |   Foreign key to kc table   |
| prop_1      |      |
| prop_2      |      |
| state_1      |      |

And similarly for other analyzers - t_a1, t_a2 ... These properties represent information about KC which does not depend on the student nor on the task.  Some properties might be static, such as: which unit of the course the KC belongs to, the difficulty level of the KC, the learning transition rate parameter of the KC, the threshold for mastery of this KC, etc.  Other properties might be dynamic, such as:  whether the instructor has blocked access to this KC because it has not yet been explained in lecture.  Only the analyzer cares which properties are static and which are dynamic.

### student_kc
In order to access the state of a kc per student, we need this index:

| Column      | Description |
| --------    | ---- |
| course_id |      |
| student_id|      |
| kc_id |        |

### sk_a1
Analyzer A1's student-kc state table. Naming convention - sk_a\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| sk_id     |   Foreign key to student_kc table   |
| state_1      |      |
| state_2      |      |
| state_3      |      |

And similarly for other analyzers - sk_a1, sk_a2 ...  These properties represent of the state of the KC for this student.  It is hard to think of static examples, but examples of dynamic properties are: the student's competence on this KC, how many tasks the student has done that include this KC,  how many tasks the student has done CORRECTLY that include this KC, etc.  As usual, only the analyzer cares about which rows are static and which are dynamic.

### events_courseA
Record all the instructional events of all the students in one course

| timestamp | event_content|
| --------    | ---- |
| 201602120901234  |   student A got task A correctly   |
| 201602120903234  |   student A started to work on task B   |

The table is like a log file without any bookkeeping information. Playing back these instructional events can recover a student's state at a given time point in the history. 

