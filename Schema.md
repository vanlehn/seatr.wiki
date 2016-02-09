###course
| Column      | Description |
| --------    | ---- |
| id          |      |
| analyzer_id |      |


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
| prop_1   |      |
| prop_2   |      |

And similarly for the other analyzers - u_a2, u_a3 .... 

Each task is going to be recorded on this table, from the user_id we can find the course_id and hence the analyzer, we join with that particular (t_analyzer) table to find the properties for that task.
###task
| Column      | Description |
| --------    | ---- |
| id          |      |
| course_id|      |
Task ids are unique only within a course.  Thus, id=5 in one course denotes a different task than id=5 in a different course.  

Analyzer A1's task properties table. Naming convention - t_\<analyzer_id\>
###t_a1
| Column      | Description |
| --------    | ---- |
| task_id     |   Foreign key to task table   |
| prop_1      |      |
| prop_2      |      |
| prop_3      |      |

And similarly for other analyzers - t_a1, t_a2 ...





