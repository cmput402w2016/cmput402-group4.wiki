## User Stories  
1. As a user, I would like to specify a start location and an end location.  
2. As a user, I would like the view the shortest cost path between the start location and end location.
3. As a developer, I would like to find a set of possible routes between two points that are given to me.
4. As a developer, I would like to find the cost of each route.
5. As a developer, I would like to display the least cost route to the user via a simple UI.

## Use Cases  
## UC5
|Name:       | Add Custom Text    |
| ------------- |:-------------|
| Status:      | Feedback form is being filled out by actor. |
| Triggering Event:      | Actor wants to write free-text feedback for each level hierarchical category.      |
| Brief Description: | Allows actor to write free-text feedback for each level hierarchical category.      | 
| Actors: | User      |
| Preconditions: | Actor is populating a feedback form and clicks the text box field for the corresponding category.      | 
| Postconditions: | System must add the custom text to the email template.      |
| Input: | Actor types text in the provided text box for the corresponding category.      | 
| Output: | System inserts the text into the feedback email template.     | 
| Normal Execution Path: | 1. Actor opens plugin to fill out feedback form. | 
|                        | 2. Actor types text into a the corresponding text box of the category they are providing feedback for. |
|                        | 3. Actor completes all other fields of the feedback form, and clicks on the submit button.|
|                        | 4. System pulls text written in the field and populates the corresponding section of the email template with the custom text.|
| Exception Path: |   EP1    | 
| Corresponding Test Case: | TC5      | 