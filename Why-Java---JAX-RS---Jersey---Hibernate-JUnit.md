
### Jersey
We compared a few frameworks in Java and Python and thought the Java-Jersey (an implementation of the popular JAX-RS standard) was the most suitable for us. Although we liked Python, we found popular frameworks like Django which is widely supported is a complete web framework and not something that is specific to build just web services. On the other hand we found JAX-RS very neatly written and its implementation Jersey which had a pretty good support from the community a good one to use. One more thing is that all of us in the team are familiar with Java and thus reducing the learning curve.

### Hibernate
Again, this is one of the standard Java ORM libraries and we thought we should go ahead with this given its prevalence among the community.  ..

### JUnit - Jersey Test Framework
JUnit is a standard Java test suite and there is a specific customised library which was released by Jersey which is the Jersey Test Framework where we can test each of the API-routes by giving all sorts of parameters. Basically it fires up a local server (grizzly) and listens over it.

### JMeter
Basically we needed a load testing script which would create multiple threads in parallel and test the load on the server by observing latency, average latency and so on. JMeter - a java application (can also run from commandline which makes it usable on the server) gives a simplistic solution which takes input as an XML file having all the details including the URL to hit, ramp up period, number of threads etc. It gives statistics in the form of another XML file, or if we use a GUI it also gives Graphs which compares the latency over number of threads.

### Maven

### Tomcat

### Deployment Script
We looked at Ansible and Puppet and what we realised was that most of these IT/deployment automation tools are pretty heavyweight and they don't suit us really well - an overkill!. So after discussion, we thought we could write a simple deployscript (with a config file) in bash which would pull the latest from git, build the project, create the war, put the war in the deployment folder of tomcat.

### MySQL

