Documentation of files involving or relating to the Diagram program.

# Intro to add more documentation.
 \# = h1 and \#\# = h2 and beyond.  <br/>
> test  

*test*
* test  
test  
test

# Diagram suit
## Diagram.js

## Diagram.php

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
