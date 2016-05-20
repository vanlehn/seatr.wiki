#Mandatory steps that need to be performed while installing a new analyzer
##Step 1: 
###Writing the API for the analyzer
Create CourseAPI_<Analyzer_name>, KCAPI_<Analyzer_name>, RecommenderAPI_<Analyzer_name>, StudentAPI_<Analyzer_name>, StudentTaskAPI_<Analyzer_name>, TaskAPI_<Analyzer_name> and any other file that may be specific to your analyzer.  
For each request that you add in you API, make a call to Utilities.writeToGraphite() to log the response time of this call on the grpahite console.   
In order to read the request from the client, generate readers that will go in com.asu.seatr.rest.models.analyzer.<analyzer_name>. Generate a separate reader for each API.
###Updating the Analyzer table.
Add your analyzer entry to the Analyzer table, both in 'seatr' and 'test' Database.
###Generating the models
Add all your analyzer specific table related information in com.asu.seatr.models.analyzers package.  
The format should be : for course, Course_<analyzer_name>.
If your model consist of a foreign key from some other table, do not forget to add the model as a list in the original entity.  
for eg. Student table has foreign key course in it. Then in the Course table you will add the following lines: 
    
	@OneToMany(mappedBy = "course", cascade=CascadeType.ALL)  
	private List<Student> Student;  

This enables cascading. So if you delete a course, all the students in the course will be deleted.

###Other changes
-> In com.asu.seatr.Utilities.java, add your analyzer in getTKClass() and clearDatabase(). While adding your table names in clearDatabase(), first add the tables which have foreign keys and then the original tables.
This allows for a smooth cascade while deleting the database.  
for eg. for analyzer A, I will first add Course_A and then Course to the list.   
-> Add your analyzer to the file, com.asu.seatr.factory.TaskKCFactory.
##Step 2: 
In the src/main/resources, add the models/tables that you have added to hibernate.cfg.xml and hibernatetest.cfg.xml.  
For table 'course' stored in file com.asu.seatr.models.Course.java, add the following line:  

'\<mapping class="com.asu.seatr.models.Course" /\>'
