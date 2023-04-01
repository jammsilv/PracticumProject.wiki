# Test Plan
## Unit Tests
* Will likely use JUnit to test the following functionality of the MapData Object:
1. Initializing a Object with each of the various constructors
2. Setting Images
3. Getting Images
4. Adding a Note
5. Removing a Note
6. Editing a Note
7. Getting the list of Note titles
8. Getting the list of Note content
9. Getting the Note Title at a point
10. Getting the Note Content at a point
11. Getting the current list of Notes
## Component Tests
* Confirm that when the program goes from the new project screen to the main window, everything loads up and the user is not missing any functionality
* Confirm that when the method to upload an image finishes the map window updates, not displaying a white screen
* Confirm that deletion and edit are mutually exclusive, not being able to be both on, and overwriting the status of the other if enabled
* Confirm that the proper window with the correct information is displayed when running into an error
* Confirm that opening the project displays the correct information from file
* Confirm that saving the project saves to the location specified by the user
* Confirm that adding a note to the project adds a label at the correct location, and a label with the correct title in the side bar
## System Tests
* 
## User Tests
Several users will have to do the following to test the program to its fullest:
* Upload an image to the program
* Add a note to the created map
* Delete a note from the created map
* See if the related information appears in the list when clicking on the note title
* Click on the "Save Project" button and see if it successfully saves to file
* Open a new Map and see if "Open Project" allows for the user to load their file
* Determine if the program reacts to having dialogs or prompts closed prematurely in an appropriate manner (i.e. not crashing, giving an error, or freezing/hanging)
## Performance Tests
*
