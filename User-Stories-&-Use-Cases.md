## User Stories   
1. [As a user, I would like to specify a start location and an end location.](#uc1)  
2. [As a user, I would like the view the shortest cost path between the start location and end location.](#uc2)
3. [As a developer, I would like to find a set of possible routes between two points that are given to me.](#uc3)
4. [As a developer, I would like to find the cost of each route.](#uc4)
5. [As a developer, I would like to display the least cost route to the user via a simple UI.](#uc5)
6. [System, System should be able to pull new query locations with incident every 5 minutes(tentative to change) from Team 2.](#uc6)

## Use Cases  
### UC1
|Name:       | Specify Location    |
| ------------- |:-------------|
| Status:      | User has accessed web application through browser. |
| Triggering Event:      | User wants to fill out start and end locations in a text box.      |
| Brief Description: | Allows user to input the locations they want to calculate the least cost route to drive between.      | 
| Preconditions: | User enters text into the start location and end location fields.  | 
| Postconditions: | System must take the text input and return location points to calculate the least cost route between the points which is then displayed back to the user in UC2.      |
| Input: | User enters locations into the fields provided on the web application, and presses the "Find Route" button.    | 
| Output: | System displays the least cost route on the screen.     | 
| Execution Path: | 1. User accesses web application through browser. | 
|                        | 2. User types start and end locations into the provided fields on the screen. |
|                        | 3. User presses "Find route".|
|                        | 4. System takes location text, associates it with location points using the Google Maps API.|
|                        | 5. Using the Google Maps API, the system accesses the paths in between the two points and streams the data from team 1's database.|
|                        | 6. System takes these paths, performing a cost calculation on each and building the least cost path from these results.|
|                        | 7. Paths are displayed on screen for the user.|

### UC2
|Name:       | Highlight Least Cost Path    |
| ------------- |:-------------|
| Status:      | User has accessed web application through browser and entered the start and end locations as described in UC1. |
| Triggering Event:      | User hits "Find route" button.      |
| Brief Description: | Allows user to view the set of paths and their costs, with the least cost path highlighted.      | 
| Preconditions: | User has entered text into the start location and end location fields and clicked the "Find Route" button.  | 
| Postconditions: | System display the different possible routes, their costs and highlight the least cost route on the screen for the user to view.      |
| Input: | User enters locations into the fields provided on the web application, and presses the "Find Route" button.    | 
| Output: | System displays the highlighted least cost route on the screen.     | 
| Execution Path: | 1. User accesses web application through browser. | 
|                        | 2. User types start and end locations into the provided fields on the screen. |
|                        | 3. User presses "Find route".|
|                        | 4. System takes location text, associates it with location points using the Google Maps API.|
|                        | 5. Using the Google Maps API, the system accesses the paths in between the two points and streams the data from team 1's database.|
|                        | 6. System takes these paths, performing a cost calculation on each and building the least cost path from these results.|
|                        | 7. The set of paths and their costs with the least cost path highlighted is displayed to the user on the screen.|


###UC3
|Name:       | Return The Set of Possible Routes   |
| ------------- |:-------------|
| Status:      | User has accessed web application through browser and entered the start and end locations as described in UC1. |
| Triggering Event:      | User hits "Find route" button after filling out start and end locations.      |
| Brief Description: | Allows user to view the set of paths and their costs, with the least cost path highlighted.      | 
| Preconditions: | User has entered text into the start location and end location fields and clicked the "Find Route" button.  | 
| Postconditions: | System display the different possible routes, their costs and highlight the least cost route on the screen for the user to view.      |
| Input: | User enters locations into the fields provided on the web application, and presses the "Find Route" button.    | 
| Output: | System displays the highlighted least cost route on the screen.     | 
| Execution Path: | 1. Get start and end location from Google Directions. | 
|                        | 2. Pass these longitudes and latitudes to the Google Directions API using an HTTP request. |
|                        | 3. The API returns an array of routes for our application to process.|

###UC4
|Name:       | Find the Cost of Each Route  |
| ------------- |:-------------|
| Status:      | Application has acquired the array of routes through the process defined in UC3. |
| Triggering Event:      | User hits "Find route" button after filling out start and end locations, and an array of routes has been received from the Google API.      |
| Brief Description: | Streams and processes these routes, calculated the costs of each possible route which will be displayed to the user.     | 
| Preconditions: | Application has acquired an array of routes from the Google API.  | 
| Postconditions: | System has calculated the costs of each segment of the different routes.      |
| Input: | The array of routes from the Google API.    | 
| Output: | The segments for all of the routes with their costs calculated.     | 
| Execution Path: | 1. Handle each route at a time, breaking them down into segments referred to in the Google API as "Steps". | 
|                        | 2. For each step, we apply our cost calculation. |
|                        | 3. Each of these steps and their costs are saved to the database (NoSQL) for potential reuse.|

###UC5
|Name:       | Display the Routes  |
| ------------- |:-------------|
| Status:      | Application has acquired the array of routes, and calculated their total costs through the processes defined in UC3 and UC4. |
| Triggering Event:      | User hits "Find route" button after filling out start and end locations, and an array of routes has been received from the Google API, processed to find their cost and then returned to be displayed on the map.      |
| Brief Description: | Displays the routes on the map for the user.     | 
| Preconditions: | Application has calculated the cost of each step for all the potential routes.  | 
| Postconditions: | System has displayed the routes with their costs, highlighting the least cost route.      |
| Input: | Steps of each of the routes with their calculated costs.    | 
| Output: | The routes and their costs on the map for the user to view.     | 
| Execution Path: | 1. For each route, retrieve the data for the steps within the route. | 
|                        | 2. For each route, sum up the costs of all the steps for that route.|
|                        | 3. Display the data for the route to the map view. |
|                        | 4. Display the cost for each route alongside their respective route. |
|                        | 5. Highlight the route that has the lowest cost value, taking into consideration all possible incidents. |

###UC6
|Name:       | Grab new incident locations |
| ------------- |:-------------|
| Status:      | New incidents locations have been grabbed from Team 2 database and a cost function is implemented in Spark, and this implementation put in mySQL DB. |
| Triggering Event:      | After a 5 minutes interval (tentative to change) new incident report is pulled from Team 2 DB.      |
| Brief Description: | Spark Stream receives this incident reports and the cost function is implemented to it, before this values are stored in our mySQL DB. | 
| Preconditions: | Every 5 minutes interval (tentative to change)  | 
| Postconditions: | System has calculated the costs function for each incident and these values are stored in our mySQL DB.|
| Input: | Incident locations from Team 2    | 
| Output: | When user queries map for routes, it shows the new routes with new incidents in those routes    | 
| Execution Path: | 1. Handle each route at a time, breaking them down into segments referred to in the Google API as "Steps". | 
|                        | 2. For each step, we apply our cost calculation. |
|                        | 3. Each of these steps and their costs are saved to the database (NoSQL) for potential reuse.|
