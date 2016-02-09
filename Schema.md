###course
| Column      | Description |
| --------    | ---- |
| id          |      |
| analyzer_id |      |

###c_a1
Analyzer A1: This table is going to store the properties of the course for Analyzer A1. 
Naming convention: c_\<analyzer_id\>

| Column   | Description |
| -------- | ---- |
| course_id     | Foreign key to course table |
| prop_1   | static property   |
| prop_2   | static property   |
| state_1   | dynamic property   |
| state_2   | dynamic property   |
| state_3   | dynamic property   |

And similarly for the other analyzers - c_a2, c_a3 .... The prop_* rows are static properties whose values are set when the course is defined, and do not change while the course is running.  Examples would be the level of mastery required to move on to the next unit (e.g., 80% correct), the number of quiz attempts allowed, etc.  The state_* rows are dynamic properties whose values change as the course is running, but the value of the property does not depend on the student.   Examples are the unit of the course that the instructor is currently teaching, whether tasks on exam 3 can be done as review, etc. However, only the analyzer knows which rows are static and which are dynamic.  Seatr doesn't care about this distinction. 

###user
| Column   | Description |
| -------- | ---- |
| id       |      |
| course_id|      |
The user's id is unique only within a course.  That is, id=5 can be used in two different course and would denote two possibly different people. 
###u_a1
Analyzer A1: This table is going to store the properties of Users for Analyzer A1
Naming convention: u_\<analyzer_id\>

| Column   | Description |
| -------- | ---- |
| user_id     | Foreign key to user table |
| prop_1   | static property   |
| prop_2   | static property   |
| state_1   | dynamic property   |
| state_2   | dynamic property   |
| state_3   | dynamic property   |

And similarly for the other analyzers - u_a2, u_a3 .... The prop_* rows are static properties whose values are set when the user is defined, and do not change while the course is running.  Examples would be their score on a placement exam or their year (freshman, sophomore..).  The state_* rows are dynamic properties whose values change as the course is running.   Examples are the total duration on the system, number of sessions, number of tasks dones, etc.  However, only the analyzer knows which rows are static and which are dynamic.  Seatr doesn't care about this distinction. 

###task
Each task is going to be recorded on this table, from the user_id we can find the course_id and hence the analyzer, we join with that particular (t_analyzer) table to find the properties for that task.

| Column      | Description |
| --------    | ---- |
| id          |      |
| course_id|      |
Task ids are unique only within a course.  Thus, id=5 in one course denotes a different task than id=5 in a different course. 
 
###t_a1
Analyzer A1's task properties table. Naming convention - t_\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| task_id     |   Foreign key to task table   |
| prop_1      |      |
| prop_2      |      |
| state_1      |      |

And similarly for other analyzers - t_a1, t_a2 ... These properties represent static information about tasks which do not depend on the student.  Some properties might be static, such as: which unit of the course the task belongs to, the difficulty level of the task, whether the task is multiple-choice or open response, etc.  Other properties might be dynamic, such as:  whether the instructor has blocked access to this task because it is on a future exam.  Only the analyzer cares which properties are static and which are dynamic.

###student_task
In order to access the state of a task per student, we need a this index:

| Column      | Description |
| --------    | ---- |
| course_id |      |
| student_id|      |
| task_id |        |

###st_a1
Analyzer A1's student-task state table. Naming convention - st_\<analyzer_id\>

| Column      | Description |
| --------    | ---- |
| st_id     |   Foreign key to student_task table   |
| state_1      |      |
| state_2      |      |
| state_3      |      |

And similarly for other analyzers - st_a1, st_a2 ...  These properties represent of the state of the task for this student.  It is hard to think of static properties, but examples of dynamic properties are: whether or not the student has done this task, how long the student spent the last time this task was done, the recommendation priority of this task, whether this task is in the unit of the course that the student is currently working on.  




