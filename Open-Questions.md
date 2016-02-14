* How does an update API request look? what are the things that need to be updated in each update query - eg: in updateStudent, do we update only its properties?

* Does a delete request delete only the records in the analyzer table or deletes the entire entity itself, 
for eg. How will we differentiate whether the course needs to be deleted or just a particular analyzer mapped to a course? 

* Will there be multiple analyzers linked to a single student and a single task, like it is for a course 

* What are the exact response codes and messages, we need to create a separate document for all of that.

* Do we need a GET request to return a student and all related analyzers?

