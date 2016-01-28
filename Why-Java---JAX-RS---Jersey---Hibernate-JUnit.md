
### Jersey
We compared a few frameworks in Java and Python and thought the Java-Jersey (an implementation of the popular JAX-RS standard) was the most suitable for us. Although we liked Python, we found popular frameworks like Django which is widely supported is a complete web framework and not something that is specific to build just web services. On the other hand we found JAX-RS very neatly written and its implementation Jersey which had a pretty good support from the community a good one to use. One more thing is that all of us in the team are familiar with Java and thus reducing the learning curve.

### Hibernate
We compared hibernate with some other ORM's like EJB3 and Cayenne, and we chose hibernate over these because it's basically the defacto standard in Java. Almost every other Java Framework supports it and it has got excellent support.

### JUnit - Jersey Test Framework
JUnit is a standard Java test suite and there is a specific customised library which was released by Jersey which is the Jersey Test Framework where we can test each of the API-routes by giving all sorts of parameters. Basically it fires up a local server (grizzly) and listens over it.

### JMeter
Basically we needed a load testing script which would create multiple threads in parallel and test the load on the server by observing latency, average latency and so on. JMeter - a java application (can also run from commandline which makes it usable on the server) gives a simplistic solution which takes input as an XML file having all the details including the URL to hit, ramp up period, number of threads etc. It gives statistics in the form of another XML file, or if we use a GUI it also gives Graphs which compares the latency over number of threads.

### Maven
Maven offers excellent dependency management along with providing the ability to download dependencies over the network.

### Tomcat
We were looking into JBoss and Tomcat. Tomcat is significantly light weight. JBoss will be preferred for complex applications wherein we will be needing the full JEE stack. However, in lesser complex applications tomcat proves to be significantly less complex and uses less resources.

### Deployment Script
We looked at Ansible and Puppet and what we realised was that most of these IT/deployment automation tools are pretty heavyweight and they don't suit us really well - an overkill!. So after discussion, we thought we could write a simple deployscript (with a config file) in bash which would pull the latest from git, build the project, create the war, put the war in the deployment folder of tomcat.

### MySQL
We were considering MYSql and Oracle Databases, and we found MySQL to be a fast, robust database with a good feature set, athough may lack some features provided by Oracle. Overall we found that MySQL is better off for small to medium scale applications while Oracle for large scale applications and so we picked MySQL.
