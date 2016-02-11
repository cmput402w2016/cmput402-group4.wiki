## User Stories  
1. As a user, I would like to specify a start location and an end location.  
2. As a user, I would like the view the shortest cost path between the start location and end location.
3. As a developer, I would like to find a set of possible routes between two points that are given to me.
4. As a developer, I would like to find the cost of each route.
5. As a developer, I would like to display the least cost route to the user via a simple UI.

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
| Normal Execution Path: | 1. User accesses web application through browser. | 
|                        | 2. User types start and end locations into the provided fields on the screen. |
|                        | 3. User presses "Find route".|
|                        | 4. System takes location text, associates it with location points using the Google Maps API.|
|                        | 5. Using the Google Maps API, the system accesses the paths in between the two points and streams the data from team 1's database.|
|                        | 6. System takes these paths, performing a cost calculation on each and building the least cost path from these results.|
|                        | 7. The least cost path is displayed to the user on the screen.|
| User Stories Covered: |   UC1, UC2    |
| Related Use Cases: |   UC2    |  
