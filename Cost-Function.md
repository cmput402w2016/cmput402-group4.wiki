# Cost Function
An ideal cost function should be able to use all these following points to be able to calculate a bulletproof cost function.
- Cars/Time (Amount of cars able to move during an interval of time)
- Speed Limit
- Road Capacity
- Blockages/Hindrances (constructions etc.)
- Real time traffic information (accidents, road maintenance etc.)
- Based on previous users experience with situation (Speed limit being 60km/hr but on average cars move at 65km/hr)

# Algorithm Logic
> This has proved to be more complicated from the beginning, so I'll take on the approach of starting from the simplest way possible to compute cost and build on this.

### Current Implementation  
The current implementation calculates a new cost each time team 1's database is updated. The flow of this algorithm flows as follows:  
1. Checks the key of value we're being streamed; if the key is a traffic incident, we multiply the value by 10 and set that as our starting cost. Or if the key is cars per hour, we simply set that value as the cost.  
2. The next section loops through the Open Street map data tags which we have queried from our local database and handles them accordingly. If the number of lanes is low (oneway == yes and lanes == 2 is the most restricted example of this) and there is an incident, then the value is multiplied based on the severity of the accident and added to the cost. Otherwise, a weight is added based on the number of lanes and assuming fewer lanes each way would result in increased congestion.  
3. The algorithm takes into account the road type by adding in a weighted value based on the road type tag.  
4. Finally, if maxspeed is provided in the data then the algorithm adjusts the cost on account for that too; it subtracts based on faster speeds and adds on to the cost if the maxspeed is slower.  
  
### Extending the Algorithm in the Future 
In the future it would be ideal for the cost function to better take into account the "Cars per hour" key in combination with the road type and number of lanes. In addition, the information outlined below explores additional OSM information that could be broken down and taken into account as well as possible strategies. 

### Information Openstreetmap Provides
We are using the informations provided to us by openstreetmap to be able to compute an appropriate function. All these information should be taken with a grain of salt.

**Oneway** - provides yes/no. Default is resolved to no if no oneway information is provided for particular road.

**Lanes** - 2. Default is 2 if no lanes information is provided for particular road.

**Maxspeed** - 50mph (80 km/h). Mandatory information required, if not provided odds are this road section might be skipped unless its only option provided.

**Highway** - Primary, Secondary, Trunk, Trunk_link. Openstreetmap dictionary will be closely used to be able to tell apart what each means. Default will be primary.

![Highway Descriptions](https://raw.githubusercontent.com/cmput402w2016/cmput402-group4/master/Documentation/Screen%20Shot%202016-04-05%20at%202.49.56%20PM.png)

**Traffic per time** - Rely on team two to provide this information to team one. We communicate effectively with team one to grab this information.

**Incidents** - Rely on team three for this information. They provide this to team one and we'll be grabing this information from them. We will be given an incident scale from 1 to 5.

> if we have a **one way == yes && lanes == 2**
then we have 1 lane going in one direction and the other in the opposite direction.

> if we have a **one way == yes && lanes == 4** then we have 2 lanes going in one direction and the other two going in opposite direction.

> if we have **one way == no && lanes == 2** then we have 2 lanes going in the same direction

> if we have **one way == no && lanes == 4** then we have 4 lanes going in the same direction

```sh
If (oneway == Yes && Lanes > 1)
	\\Make the argument that if we have two lanes going in the opposite directions
	Lanes = lanes/2
End if 
```

![INFO from Openstreetmap](https://github.com/cmput402w2016/cmput402-group4/blob/master/Documentation/Screen%20Shot%202016-04-05%20at%202.50.18%20PM.png)

Our cost function takes into account a combination of different aspects in being able to determine how you’ll get from the start location to ending location. 

Since OSM uses an open tagging system, not all possible information is available. As a result our function checks what information is available and assigns a value based on that information. These values are summed up to calculate a numerical cost for that particular node. 

At every bend on the road (at every node) the database will be queried to check location for all possible nodes located in front.
Every time it is queried we check to see if we are on a one way or not, then how many lanes we are working with, then we go on to check the type of highway and also maxspeed to see how smoothly we get to move. 
The database also informs us of any possible incidents around any of the nodes ahead of us. 

### Two possible Scenarios
If we get a road with only one possible path, then we take it.

If we get to a road with two possible paths, we prioritize:
- Road with less incidents on it
- Road that deals with less bends and turns (likely to have less nodes)
    - Meaning we wouldn’t have to change our course
- Road with less distance between this node and the node that merge the two roads back together   
