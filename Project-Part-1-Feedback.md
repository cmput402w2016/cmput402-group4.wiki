## Team 4
## Total mark: 21.5/30 (72%)
## Requirements specification (3.5)

* The requirements are well explained and the normal workflow is clear **(done)**
* In UC4 it says: “saved to the spark database”.  Spark does not provide a database.  Probably you meant a different database, which in the case of your group can be NoSQL or relational. **(fixed)**
* It would be nice if you had a potential cost function.  Now you are saying you will use the route with “lowest cost value” (seems like you are adding the cost of the segments), but what happens if the route with lowest cost has a      road block, but the other routes with higher cost don't have blocks? **(fixed)**
* The use case that is triggered by time and execute the Spark job is missing **(fixed)**

### User Interface (2.5)
The input parameters are not shown
The colors in the route are not explained
It says: “highlight the shortest path”, which is inconsistent with the requirements (lowest cost value). **(redone)**
## OOA (3)
·       Associations are not shown in the UML diagram
·       Step 4 of the workflow implies that the Spark job is executed each time a user makes a request.  So, if the system has 100 requests in the same minute, then 100 Spark jobs are executed, which is not desirable.  What you want to do with Spark is to execute the job every n seconds/minutes for all the data (or the data in that time window) and store/update the representation of the world in a database.  Then in Step 4, you would submit queries to that database that already has the cost (or something similar) of every segment.  This will also change Step 6.  The rest of the workflow seems fine.
·       I would have liked to know if you are going to use Java, Python,... **(DONE)**
## Release Planning (3)
Good plan with specification of tasks divided into phases according to project parts.
The % of completion for the tasks that are listed and expected to be finished is not provided (e.g. tasks ending Feb12).
It is not evident who tasks are assigned … you need to know who does what with respect to each task. If there are more people assigned to a task you might want to break it up into smaller tasks so that everyone has a clear idea of what their contribution to that task is supposed to be (e.g. Task “coding/documenting code). Assign an id to each task other than the description because as it is now you have same tasks identifiers eg. Review Project Specification, which is actually referred to two different Project parts and therefore actually consists of different activities. **(DONE)**
### Tool use of Git/Wiki/Issues (5)
·       ## Good use of tools
Glossary (4.5)
·       Good explanation of the terms.
·       In the glossary you have terms that are never used in your requirements or design.  For example: Apache Kafka Producer.