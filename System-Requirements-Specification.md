# Introduction 
### System Overview
The purpose of this project would be to make a system that would allow for individuals to upload an image and then be able to add notes to it, either using symbols as placeholders that, when clicked upon, could be either interacted with or expand out what is contained within the note. The main audience for this project, at least, what I am intending this to be used for, would be for Pokemon Entrance Randomizer1 mods, which are for older pokemon games and shuffle around where doors take you, allowing for a new experience playing the game while also acting as a maze of sorts. The reason why this project needs to be made is to solve the issue of being able to keep track of all these random entrances, as being able to remember what sequence of doors to take to get to a particular area can be quite challenging when there are multiple like it. By using a program like this, it would make the process for beating the game much easier while still forcing the player to go around and discover the paths on their own, keeping the mystery the mod seeks to create. However, I could also see this project (if done in this more general scope) being possibly useful in classrooms or assignments, as one could try to use the program to take different images and then put icons that link to other images within on it, or contain data about it. One such example would be an assignment that requires someone to label different parts of the brain, which one could type out each part and then assign it to a different piece of the image. Currently, there are no stakeholders for the project, as it was something that I came up with on my own after doing more thinking on the general idea. In terms of whether the intention of this project would be to make a fully functional application or just to construct a prototype, I would hope to make the program fully functional, but if I end up reaching a time crunch then I may resort to making a prototype project that I would be able to use as a basis to work off of later down the line.  
### Human Resources 
The potential users that may be consulted for the making of this program would be people who use the map randomizer for Pokemon Emerald, as they would have a decent idea as to what should be included/would be helpful when trying to navigate something as difficult as this.
# User Requirements
### User Objectives
#### Must Haves  
• Image adding functionality  
• Ability to save/load, so data can be stored and then accessed again at a later time  
• Ability to add notes, so that info can be stored alongside the image currently being selected  
• Be able to append notes along the side of the window, would likely be used if doors werent enough or were unable to be added to the program  
#### Would Like to Haves  
• Ability to add multiple images into one active map (map would be a container, with the images being displayed)  
• Ability to link notes together to create “doors”, possibly through a drop down menu of all existing doors, organized by images  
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
The user characteristics are fairly lax overall, as the program is being made with a focus on people who are able to operate programs but not necessarily need super in depth knowledge on computers for it to function well. The main thing that would be tricky would be the actual playthrough of the game, rather than the operation of this program (optimally).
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

• Inputs  

• Outputs  

• Criticality  

• Risks  

• Dependencies  

### Adding Labels
• Description  

• Inputs  

• Outputs  

• Criticality  

• Risks  

• Dependencies  

# Interface Requirements
### User Interfaces
### Hardware Interfaces
### Communications Interfaces
### Software Interfaces
# Non-Functional Requirements
### Hardware Constraints
### Performance Requirements
### System Environment Constraints 
### Security Requirements 
### Reliability 
### Maintenance 
### Portability 
### Extensibility 
### Development Process Constraints 
# System Models
# Operational Scenarios
# Appendices
