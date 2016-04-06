# Distributed Route Planning Project  
## A subset of the CMPUT 402 Winter 2016 Project  
### Introduction  
Welcome to the wiki for cmput402-group4, which encompasses all of the documentation, user manual and report for the project. A high level report of this system, including its dependencies and its functionality is available [here](https://github.com/cmput402w2016/cmput402-group4/wiki/Report). A breakdown of the logic behind the cost function that the application uses is [here](https://github.com/cmput402w2016/cmput402-group4/wiki/Cost-Function).

Check out the [project specifications](https://github.com/cmput402w2016/cmput402-group4/wiki/Distributed-Route-Planning-Project-Specifications), [user stories & use cases](https://github.com/cmput402w2016/cmput402-group4/wiki/User-Stories-&-Use-Cases), and the [user interface mockups](https://github.com/cmput402w2016/cmput402-group4/wiki/User-Interface-Mockups-&-Storyboard) for a more in depth look at the functionalities of the system.

More technical documentation including a [Gantt chart](https://github.com/cmput402w2016/cmput402-group4/wiki/GANTT-Chart), [object oriented design diagram](https://github.com/cmput402w2016/cmput402-group4/wiki/Object-Oriented-Design), and [object oriented analysis diagram](https://github.com/cmput402w2016/cmput402-group4/wiki/Object-Oriented-Analysis) are provided as well.

Feel free to explore the [glossary](https://github.com/cmput402w2016/cmput402-group4/wiki/Glossary) for any technical terms you might be looking for, the [quality analysis and action reports](https://github.com/cmput402w2016/cmput402-group4/wiki/Quality-Analysis-and-Action-Reports) for information on our progress. [Test cases](https://github.com/cmput402w2016/cmput402-group4/wiki/Test-Cases) are also provided. Any bugs are documented in our [issue tracker](https://github.com/cmput402w2016/cmput402-group4/issues).  


### Functionality
The purpose of this project is to create a UI acting as a culmination of the other projects in the cmput402w2016 organization by allowing a user to specify a starting location and an ending location and view the least cost path (as defined by [this cost function.)](https://github.com/cmput402w2016/cmput402-group4/wiki/Cost-Function) This cost is calculated based on data streamed from Team 1's database.   
  
### Architecture and use of technology  
This project has been broken down into the following 3 major sections:  
  
#### 1. Web Application UI (Front end)  
This application is implemented using Ruby on Rails and Javascript. It makes use of the Google maps directions API to find possible paths based on user specifications.  
  
#### 2. Postgres database (Back end)  
The database stores the most recently calculated costs for ways using Open Street Maps (OSM) data for Edmonton. 
  
#### 3. Spark streaming + Kafka producer  
A Kafka producer that sits on team 1's server streams any updates to their database to our application. These updates are received by Pyspark (the python implementation of Apache Spark Streaming) and decoded from their JSON format. We encode the latitudes and longitudes we receive in the streamed data to geohashes (using the Geohash 1.0 package for python) and query our local database (using another python package, psycopg2, to allow us to query postgres) for the existing OSM data we have on the given nodes.  
