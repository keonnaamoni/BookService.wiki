Classroom Assignment

**1.  Describe how you display SQL queries in the debug console.**<br> The log property

**2.  What method controls if related entities are loaded?** <br> Explicit loading

**3.  What Columns are used to create relationships between tables?**<br> ID Field

**4.  How does Entity Framework map key relationships?** By creating a foreign key method that ties to fields in a separate tables together.  What are the Model object properties?

**5.  **What problems are caused by Circular References?**  <br>If you defined navigation properties on the Book class for the Book-Author relationship in both directions you will create a problem when you serialize the models. If you load the related data, it creates a circular object graph. When the JSON tries to serialize the graph, it will throw an exception.