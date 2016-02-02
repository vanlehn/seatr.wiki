## The Problem

One of the important fields that we need to store is the Properties. There can be many properties and the total number of property fields cannot be stated in advance.

## Approaches

### Multiple columns in the same table
**How do we do it:** We can estimate the maximum number of columns that would be required and create the table with that many columns. The columns which are not used currently will hold a null value. Initially we can store the columns as Property_1,Property_2.... Property_n  and have a separate table which describes each Property name.  
**Pros:** Simple to implement. Searching will be easier.  
**Cons:**Poor performance since there will be lots of unused columns(space).

### Separate Key-Value table to JOIN with
**How do we do it:** We can store a separate property key-value table for the entity with properties, and when we need properties we will do a join with the table and get it. Due to this we can add as many properties as we want without wasting extra space.   
**Pros:** No bound on the properties that we can add.  
**Cons:** Can be slow as join operations are expensive.  

### Use NoSQL: MongoDB
**How do we do it:** Using a non relational databases like NoSQL. eg.MongoDB, CouchDB   
**Pros:** NoSQL are built exactly to handle such cases wherein the table specification is not known in advance, that is, 
we do not know how many columns we are going to store.  
**Cons:** Since it is relative new, less support will be available online. Java-MongoDB is not much of a popular combination.  
