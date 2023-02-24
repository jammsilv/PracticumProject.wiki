# Introduction 
### System Overview
The purpose of this project would be to make a system that would allow for individuals to upload an image and then be able to add notes to it, either using symbols as placeholders that, when clicked upon, could be either interacted with or expand out what is contained within the note. The main audience for this project, at least, what I am intending this to be used for, would be for Pokemon Entrance Randomizer<sup>1</sup> mods, which are for older pokemon games and shuffle around where doors take you, allowing for a new experience playing the game while also acting as a maze of sorts. The reason why this project needs to be made is to solve the issue of being able to keep track of all these random entrances, as being able to remember what sequence of doors to take to get to a particular area can be quite challenging when there are multiple like it. By using a program like this, it would make the process for beating the game much easier while still forcing the player to go around and discover the paths on their own, keeping the mystery the mod seeks to create. However, I could also see this project (if done in this more general scope) being possibly useful in classrooms or assignments, as one could try to use the program to take different images and then put icons that link to other images within on it, or contain data about it. One such example would be an assignment that requires someone to label different parts of the brain, which one could type out each part and then assign it to a different piece of the image. Currently, there are no stakeholders for the project, as it was something that I came up with on my own after doing more thinking on the general idea. In terms of whether the intention of this project would be to make a fully functional application or just to construct a prototype, I would hope to make the program fully functional, but if I end up reaching a time crunch then I may resort to making a prototype project that I would be able to use as a basis to work off of later down the line.  
### Human Resources 
The potential users that may be consulted for the making of this program would be people who use the map randomizer for Pokemon Emerald, as they would have a decent idea as to what should be included/would be helpful when trying to navigate something as difficult as this.
# User Requirements
### User Objectives
#### Must Haves  
• Image adding functionality  
• Ability to save/load locally, so data can be saved and then accessed again at a later time  
• Ability to add notes, so that info can be stored alongside the image currently being selected  
• Be able to append notes along the side of the window, would likely be used if doors weren't enough or were unable to be added to the program  
#### Would Like to Haves  
• Ability to add multiple images into one active map (map would be a container, with the images being displayed)  
• Ability to link images together through “doors”, allowing for easy switching of images  
• Ability to switch between text and the button like “doors”, so labels could be added to the images  
• The ability to use the rom of pokemon emerald to automatically grab the map (This I'm on the fence about, as the other programs that I saw do a similar function to this had the images added themselves, rather than directly grabbing the map from the files. I will look into it more, but I may abandon this function as it could prove too expansive for the scope of the project)  
#### If Time Allows  
• Make sure files allow for work to be usable across computers, so if the file were to be taken from one computer to another the program would work without fault  
• Any customization options (This would include stuff like changing the font, adding a background, light/dark mode, increasing font size, stuff that helps the user shape the experience to their will)  
• The ability to use the rom of all compatible wrap randomizer games to automatically grab the map to be used in the program (See above about Pokemon Emerald map grabbing for more info)  
• Allow the program to be fully functional (Hopefully a demo program will be done by the end of next semester which should be doable)  
• Making the project mobile friendly (May not be feasible depending on time span)  
### Similar System Information
Based on the wording of this section, there is no other system that this should be interacting with to function, as it should be a standalone program. Now, if functionality for reading the rom and creating a map from it were to be added, then some outside program may be needed to interface with the program as I am not sure how feasible it is to make a map from the rom data over just uploading a picture to use for it instead. Other than that situation, I cannot foresee many scenarios where this would need to interface using another program or being a part of another program.  
### User Characteristics 
The user characteristics are fairly minimal, as the program is being made with a focus on people who are able to operate programs of a similar nature while also avoiding having a confusing and complex functionality. The program should be easy for people to use, leave the actual game this is being used with to be the true challenge.
# Functional Requirements
### Adding Images
• Description  
The user should be able to upload an image to the program and the program should be able to use it for the map creation.  
• Inputs  
An image type file from the user's device.  
• Outputs  
No output needed, as it will only be used by the program.  
• Criticality  
Given this is the main idea of the program, it is extremely critical.  
• Risks  
As far as I can see, there would not be any major risks.  
• Dependencies  
This functionality will likely depend on the ability to save/load data.  
### Adding Multiple Images to the Same Map
• Description  
The user should be able to add multiple images to a single map, allowing for multiple areas to be kept track of and linked to.  
• Inputs  
The addition of another image to a map containing an image already.  
Any "doors" or labels.  
• Outputs  
A map with multiple images in it, linked in the proper ways if done so.  
• Criticality  
Since the program would need to function with multiple areas of the game, having multiple images would also be a critical requirement.  
• Risks  
Not too many risks that I can think of, but there could be mix-ups in information if something were to get corrupted or an invalid response/file is given.  
• Dependencies  
Depends on the previous function of being able to add images.  
### Adding Doors
• Description  
The user should be able to add a door to the map that can be interacted with, and lead to other parts of the map for the purpose of recording where it goes. The door should also be able to be given a label displaying where it goes either constantly, or when hovered over.
• Inputs
Text Input from the user  
The output location of the door on the second map  
• Outputs  
Two doors on separate maps that are linked to one another, have labels, and are able to be moved if needed  
• Criticality  
This is critical as it is one of the core features of this program
• Risks  
Not taking proper precaution with the linking process or with the saving of this data could lead to major issues  
• Dependencies  
Depends on the existence of a main map and two separate images representing different areas  
### Being Able to Save/Load Progress
• Description  
The user should be able to save the current progress of the map (images, notes, doors, labels, etc.) and output to a file, which can then be loaded back up and started back from where progress was left off.  
• Inputs  
Input file for loading (not required for output)
Access to notes, doors, labels, and images so they can be output.  
• Outputs  
A file that contains all the required data to continue progress on a map after loading the file back into the program.  
• Criticality  
Critical to the program's success as the main point of the program is to be able to be used even if time is limited, so that people can stop and come back later.  
• Risks  
Saving/Loading can cause issues such as a corruption to a save file if something were to go wrong in the saving progress, which could cause a problem.  
• Dependencies  
Depends on the addition of images, notes, labels, doors, and the addition of multiple images.  
### Adding Notes
• Description  
The user should be able to add notes to the current map, describing any current things of note that they want to record for the next session, or just to keep track of things in words  
• Inputs  
User text  
• Outputs  
No output needed  
• Criticality  
Not super critical, but it would be nice as remembering stuff can be difficult in randomizers of this nature  
• Risks  
No major risks I can think of currently  
• Dependencies  
Dependent on the ability to save/load, as it would need to be compatible with that. Also depends on the existence of a map  
### Adding Labels
• Description  
The user should be able to create labels that go on the map so that different things can be described with text if it is necessary
• Inputs  
Text from the user  
• Outputs  
A label on the map that displays the text entered  
• Criticality  
Not incredibly critical, mainly just used as a cosmetic look if the user wanted labels to put on the map for clarity
• Risks  
Could be errors with placement if something were to corrupt when saving or loading
• Dependencies  
Depends on saving/loading as it would need to be reloaded every time a save is loaded, as well as being saved in the correct way. Also depends on the existence of a map  
# Interface Requirements
### User Interfaces  
A GUI would be necessary for the main screen of the application, and possibly a text based interface for the purpose of entering in notes.  
### Hardware Interfaces  
As far as I am aware, no hardware interfaces should be needed for this program to function.  
### Communications Interfaces  
The program should not need to interface with anything outside of the user's system, relying on Java or any other dependencies to run the program.  
### Software Interfaces  
Depending on how I want to approach this project, there should not be any major servers or databases that need to be interacted with, other than possibly storing default images in the program itself to be used with the program if the user does not have/does not want to submit their own.  
# Non-Functional Requirements
### Hardware Constraints  
The hardware this program is expected to run on is Windows computers, with MacOS and Linux machines being a possibility later on if the main Windows version makes good progress.   
### Performance Requirements  
The program should be able to load up within a few seconds and not take super long to go between adding things and loading things, with adding things taking 3 seconds at the longest. Loading should not take an incredibly long time and neither should saving, but saving/loading taking longer is more acceptable due to the amount of information that may need to be processed.  
### System Environment Constraints   
The format for the images should be any of the main image formats, such as JPG, JPEG, PNG. The format for the maps I am unsure of at this current moment, but I am wondering if a binary file format would work to be saved to, or if a directory would need to be saved to keep the necessary information.  
### Security Requirements  
Minimal security requirements as no personal data of any kind should need to be stored in the program.  
### Reliability  
The program should be reliable enough to track a randomizer run, save the information, and be able to be loaded later with the possibility of slight bugs and issues. I say this because of the improbability that everything will be made perfectly.  
### Maintenance  
The software will likely be written so that sections of code are clear in their function and avoid massive repeats in code. The way this would be accomplished would be through the use of a main file that contains commonly used methods, which would allow for changes to be made once rather than multiple times. This would lead to less conflicts between files and result in a generally more efficient coding structure.  
### Portability  
The program should at the minimum support Windows, with further support for MacOS and Linux being possible depending on the state of the Windows build.     
### Extensibility  
I believe the main constraint when it comes to the forward or backwards compatibility with other systems would be dependent on whether the functionality included within the software's construction is still intact in the newer (or older) version. If later versions changed a method or removed a method, some sort of fix would need to be added to address for it. The same can be said for older versions, which may need adjustment if a newer method is used that does not exist in the previous versions.  
### Development Process Constraints  
The software development environment will likely be Visual Studio, IntelliJ, or some equivalent IDE, primarily focusing on the development of a Windows application. The IDE does not have to be Visual Studio, so if a better alternative is found or is suggested, then that may be used instead.  
# System Models  
### Data Flow Model  
![image](https://user-images.githubusercontent.com/78099617/199146740-8ae61514-200f-45b8-9afe-b3a6e6101a46.png)
### State Machine Diagram  
![image](https://github.com/jammsilv/PracticumProject/blob/main/wiki/images/updated_state_machine_diagram.png)
### UML Class Diagram  
![](https://github.com/jammsilv/PracticumProject/blob/main/wiki/images/UML_class_diagram.png)
### System Architecture Design
![](https://github.com/jammsilv/PracticumProject/blob/main/wiki/images/system_architecture_diagram.png)
### UI Design  
![](https://github.com/jammsilv/PracticumProject/blob/main/wiki/images/UI_design.png)
![](https://github.com/jammsilv/PracticumProject/blob/main/wiki/images/UI_design_main_page.png)
# Operational Scenarios  
### Scenario One  
A user opens the webpage and clicks on the "Create New" option on the main screen. They then type in the name of the map that they want to have it saved as, as well as choosing to upload there own images for the map creation process. Once the creation process finishes, they are sitting on the main screen with the map with the options to add a door, a label, and to open up the side panel for notes to be added. After adding a couple doors, labels, and some notes, the user saves the file and closes the webpage.  
### Scenario Two  
A user opens the webpage and clicks on the "Load File" option on the main screen. They then select the file that they want to use for the loading process, and then the webpage pulls up the progress they had filled out from saving the file. The user adds some new doors, some more notes, and a couple labels to different parts to the map, and then save to a file for later use. They then close the webpage.  
*I do not know if these will suffice for scenarios, but they were what I could think of at the time of writing. They can be revised later and fleshed out if need be.  
# Appendices  
1. Pokemon Map Randomizer - A randomizer in which the entrances of the game (doors, caves, holes, etc.) lead to a new area by shuffling the end points of said entrances. This can lead to a door opening up into a cave or even a hole in the ground dropping you inside of a building.

# **Revisions**  
I am unsure if I want to add a database to this project, so I may try to find some other way to go about the usage of images that would not require them to be stored. I am mostly viewing it from the perspective of "I'm not sure where the database would need to be set up, I don't know if the images would need to be stored there long term anyways, and user authentication would slow down the process to use the program." I'm really hesitant to use databases because I felt like I was barely staying afloat in the Databases course last semester, with it adding a fair amount of stress in trying to figure out what was going on in the diagrams and setting it up.  
 When I was thinking of how to go about this project, I came across a tracker that was basically the thing I wanted to create, but more specialized for the game I had in mind. It can be found at [this link](https://sekii.gitlab.io/pokemon-tracker/), and seems to be a really effective/fleshed out version of what I would want to make. The main thing I liked about it was that it does not require any registering or anything, so using it is relatively easy. Because this project I am working on would involve the uploading/use of images from a person's computer, I have been thinking about ways that you could have them paired into a singular directory when the map is saved, as well as how all the links would work with one another. For your point about adding notes, I've actually been testing something similar to that at the current moment, with the coordinates placing a button on where the map is clicked (still in testing, but it is a work in progress).  
You also mention something about randomizer integration in your analysis of the current data within this page, but the more I have thought about the randomizer in relation to this project it would not be necessary to have the randomizer interface with the project. I say this because the randomizer itself would not be interfacing with the project, it would be the GBA Emulator interacting with it, as you would have to use some sort of rendering to grab the map from the games and then draw the map up so that it was usable for the program. I do not know if that would be a viable option, as it could add a lot of extra time just trying to get that functionality to work. If you need me to explain it a bit more than I have here, I can do that as well.  

# **Revisions: January 18-20th, 2023**
* [User Objectives:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#user-objectives) Revised objectives to refer to data being saved locally for clarity   
* [Would Like to Haves:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#would-like-to-haves) Further clarified the difference between doors and notes to avoid confusion
* [If Time Allows:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#if-time-allows) Removed 'mobile friendly' as a goal, may be re-added if thought necessary   
* [User Characteristics:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#user-characteristics) Made wording more professional    
* [Communications Interfaces:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#communications-interfaces) Revised to reflect the change to a more 'desktop oriented' program    
* [Hardware Constraints:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#hardware-constraints) Revised to reflect the change to a more 'desktop oriented' program    
* [Maintenance:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#maintenance) Clarified wording for a more concise message    
* [Portability:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#portability) Revised to reflect the change to a more 'desktop oriented' program    
* [Extensibility:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#extensibility) Revised to address the possibility of version changes affecting the program in terms of a desktop app, rather than a web app
* [Development Process Constraints:](https://github.com/jammsilv/PracticumProject/wiki/System-Requirements-Specification#development-process-constraints) Revised to reflect the change to a more 'desktop oriented' program and added the possibility of using IntelliJ for the main IDE