###course
| Column      | Type |
| --------    | ---- |
| id          |      |
| analyzer_id |      |


###user
| Column   | Type |
| -------- | ---- |
| id       |      |
| course_id|      |

###u_a1
Analyzer A1: This table is going to store the properties of Users for Analyzer A1
Naming convention: u_\<analyzer_id\>

| Column   | Type |
| -------- | ---- |
| u_id     |      |
| prop_1   |      |
| prop_2   |      |

And similarly for the other analyzers 

Each task is going to be recorded on this table, from the user_id we can find the course_id and hence the analyzer, we join with that particular (t_analyzer) table to find the properties for that task.
###task
| Column      | Type |
| --------    | ---- |
| id          |      |
| user_id     |      |

Analyzer A1's task properties table. Naming convention - t_\<analyzer_id\>
###t_a1
| Column      | Type |
| --------    | ---- |
| task_id     |      |
| prop_1      |      |
| prop_2      |      |
| prop_3      |      |

And similarly for each analyzer.





