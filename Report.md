# Distributed Route Planning Project
## A subset of the CMPUT 402 Winter 2016 Project
### Functionality
The purpose of this project is to create a UI acting as a culmination of the other projects in the cmput402w2016 organization by allowing a user to specify a starting location and an ending location and view the least cost path (as defined by [this cost function.)](https://github.com/cmput402w2016/cmput402-group4/wiki/Cost-Function) This cost is calculated based on data streamed from Team 1's database.   
  
### Architecture and technology  
This project has been broken down into the following 3 major sections:  
  
1. Front end web application interface  
2. Back end Postgres database  
3. Spark streaming component + Kafka producer  
  
#### Web Application UI  
This application is implemented using Ruby on Rails and Javascript. It makes use of the Google maps directions API to find possible paths based on user specifications.  
  
#### Postgres database  
The database stores the most recently calculated costs for 
  
#### Spark streaming + Kafka producer  
This 