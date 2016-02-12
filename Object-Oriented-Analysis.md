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

## Basic Workflow

1. Get start and end location from Google Map

2. Get possible paths from start and end location in the form of directions from the API

3. For each set of directions, convert it into a set of segments which will form a path

4. Send this path to the Spark streaming setup for analysis

5. For each segment in the path, compute the cost of the segment.

6. Update segment values based on computation from Spark in the local database

7. Display total cost of all segments added together for each path on the Google map

8. Highlight cheapest path