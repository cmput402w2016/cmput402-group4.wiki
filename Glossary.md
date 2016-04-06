**The most up to date representation of how these terms all interact in our project can be found [here](https://github.com/cmput402w2016/cmput402-group4/wiki/Object-Oriented-Design).**

[**Apache Hbase**](https://hbase.apache.org/): an open source NoSQL database that provides real-time read/write access to those large datasets. HBase scales linearly to handle huge data sets with billions of rows and millions of columns, and it easily combines data sources that use a wide variety of different structures and schemas.

[**Apache Kafka Producer**](https://cwiki.apache.org/confluence/display/KAFKA/0.8.0+Producer+Example): A class used to create new messages for a specific topic and optional partition in the kafka cluster. We use this to create a new stream of data, which is streamed to and handled by Spark Streaming.

[**Google Maps Directions API**](https://developers.google.com/maps/documentation/directions/intro#Steps): A service that calculates directions between locations using an HTTP request.

[**MySQL**](http://www.thesitewizard.com/faqs/what-is-mysql-database.shtml): the type of database which Spark stored the streamed data it has processed to, and in turn this database is accessed by the front end Rails application to display this data through the UI.

[**OOA**](https://en.wikipedia.org/wiki/Object-oriented_analysis_and_design#Object-oriented_analysis): Object Oriented Analysis.

[**OOD**](https://en.wikipedia.org/wiki/Object-oriented_analysis_and_design#Object-oriented_design): Object Oriented Design. For our purposes this is illustrated in a diagram that breaks down all of the entities in our system.

[**Ruby on Rails**](https://en.wikipedia.org/wiki/Ruby_on_Rails): The web application framework which, in conjunction with the [Google Maps Directions API](https://developers.google.com/maps/documentation/directions/intro#Steps) makes up the front end of this project. This application accesses the data stored in the MySQL database.

[**Spark Streaming**](http://spark.apache.org/streaming/): a fast and general engine for large-scale data processing which we use to process the data and calculate cost. This data is then pushed to a MySQL database, which is then accessed by the Rails application which handles the Google Directions API and our UI.   

[**Ngrok**](https://ngrok.com/): Secure tunnels to localhost. A way to access local host of a server through the internet.