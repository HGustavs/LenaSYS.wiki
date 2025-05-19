Documentation of files involving or relating to the Diagram program.

# Intro to add more documentation.
 \# = h1 and \#\# = h2 and beyond.  <br/>
> test  

*test*
* test  
test  
test

# Diagram suit
## diagram.php
Responsible for creating the user interface for the diagram in Diagram Dugga.
The desktop interface consists of a toolbar situated on the left side of the diagram with a range of clickable tools/buttons. The buttons all have unique icons and tool-tip descriptions, and when pressed the buttons will call specific functions located in **diagram.js** that influence the diagram in some way. 
This file is also in charge of creating a container where the elements get added to and drawn out on the screen. The elements are initialized in **diagram.js**.
There is also a options panel on the right side of the screen that similarly to the tollbar have buttons that are clickable.

Then there is also the mobile interface with the same functionality as the desktop just at new locations. Diagram functions are in he bottom menu, while the side menu have the overreaching site functions such as login and load dugga.

## diagram.js
This file mainly manages user inputs as well as initializing different properties in the diagram in Diagram Dugga. The user inputs range from keyboard shortcuts for the toolbar buttons and actions on the diagram canvas involving the mouse. Mouse actions such as clicking an element, clicking and dragging an element, etc. More extensive documentation at [Extended documentation diagram.js](https://github.com/HGustavs/LenaSYS/wiki/Extended-documentation-diagram.js).


# diagram_IOHandler suit
### diagram_IOHandler.php
UI for creating and finding, folders to save diagrams in.
The folders only go 2 layers deep.
The program gives the user options to create a mainfolder to hold subfolders in which each subfolder holds a diagram.
When creatin a subfolder you get the option to choose persmissions.
The folders and subfolders gets put in a mainfolder called "Save"

Requesting a diagram folder will send a request to diagram.php 
of which folder in the repository 'save' on the server to load.

### diagram_IOHandler.php notes:
    - Diagram files does not save or load on the subfolder.
    - Choosing permission does nothing to permissions.
    - 'Upload Canvas' and 'Example canvas' options does not seem to do anything.

## diagram_IOHandler.js

Handles the Save, Download and export functinality of the graph created in Diagram Dugga
