## Objects

![](http://i.imgur.com/d5u5ngC.jpg)

## Controllers

![](http://i.imgur.com/Zm5RFbi.jpg)

## Object Behavior and Interactions

Map Controller - Deals with getting data from and putting data onto the google map. It will be used extensively to get paths and locations and then highlight the optimal path.

Data Controller - Will be in charge of sending paths to the distributed computing setup to calculate costs. It will update the values of the segments once they are computed.

Location - A set of lat and long points. The double values in these objects will have to probably be limited to 5 significant digits because we'll want these locations to be a little more vague than google maps provides. 53.519496, -113.528226 is an example of lat/long that google gives you.

Segment - A segment is a road which will represent the strip of road between two adjacent intersections. The idea is that a path is made up of several segments + 2 partial segments (since destinations usually arent intersections). 

Path - Represents a set of segments that are traversed to reach a destination. Path also contains a start and end location as well as a total cost.

Java - Programming Language of choice.

Python - Little programming used in terms of creating the producer
## Basic Workflow

1. Get start and end location from Google Map

2. Get possible paths from start and end location in the form of directions from the API

3. For each set of directions, convert it into a set of segments which will form a path

4. This path is double-checked with our Postgres database to check if any incidents take place along this route

5. If so, the possible routes are displayed with the route with the lowest cost value highlighted

6. Spark streaming pulls incidents locations from different Team (Team 1) in a timely fashion (5 mins interval -- tentative to change)