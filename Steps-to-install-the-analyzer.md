#Mandatory steps that need to be performed while installing a new analyzer
##Step 1: 
Generate the corresponding Java file under com.asu.seatr.common package under src/main/java folder. The name of the java file should be acoording to the table that needs to be created. So to generate a table Demo, the respective java file should be Demo.java.
##Step 2: 
Genererate the xml file mapping for the java file created. This file will go in the com.asu.seatr.common package under src/main/resources folder. For the above table, the name of the xml file should be : Demo.hbm.xml  
##Step 3: 
Modify the hibernate.cfg.xml file under src/main/resources folder and add the mapping for the xml file just created.   
eg. ``<mapping resource="com/asu/seatr/common/Demo.hbm.xml"/>``