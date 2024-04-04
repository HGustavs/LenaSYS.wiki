When new developers enter the project some confusion can arise to what type of functionality certain diagram files use for class diagrams and which files are used for the diagrams. This Wiki page gives an overall explanation of different functionality that diagram files use for handeling class diagrams and how it's implemented with various functions in DuggaSys.

# Creative functions
In this section different functions relating to class diagrams are explained.

## UML Class

## UML inheritance

## appearance panel
I have been documenting the relationship between the functionality in diagram.php and how its architecture is defined in the class diagram. So I looked into diagram.php more deeply and saw a function that seemed right for handling data such as the relation's name, type, font, and colors.

Image 1 shows the appearance panel that you can find in diagram.php where the user actions update the  display. 
<img width="242" alt="Screenshot 2024-04-03 at 16 39 27" src="https://github.com/HGustavs/LenaSYS/assets/129367092/b9b4578d-9397-43bf-afad-8bd977edc1a2">
> Image 1: Appearance. Filepath: DuggaSys/diagram.php



Image 2 shows classes and attributes based on user settings for class diagram. The Appearance class has properties like relationName, backgroundColor, etc., set by the user.
<img width="917" alt="Screenshot 2024-04-03 at 18 21 13" src="https://github.com/HGustavs/LenaSYS/assets/129367092/72643808-7d58-4d53-acb4-ccdbdaf78a25">
> Image 2: Class diagram example. Filepath: DuggaSys/diagram.php




Image 3 shows an example that illustrates how diagram.php works with the class diagram, showing how user actions affect what the diagram.php file displays.
<img width="1165" alt="Screenshot 2024-04-03 at 18 25 41" src="https://github.com/HGustavs/LenaSYS/assets/129367092/99f37e08-a5fa-490f-9a2b-28fd9eb0351d">
> Image 3: PHP code example. Filepath: DuggaSys/diagram.php.







## Option panel

The diagram.php file is used to create diagrams of various types. Specifically for class diagrams it contains functionality such as loading a set of example diagrams that can be UML, EI or ER diagram. If UML diagram is loaded it creates an example set of classes, enteties and conditions with its own variables and functions that can be manipualted for change depending on the system to be explained. This example can be seen in image 4 and 5.

![Screenshot 2024-04-03 151829](https://github.com/HGustavs/LenaSYS/assets/164863298/6c72cc0b-4fae-4e94-bc95-de5cc2646bc8)
> Image 4: Options. Filepath: DuggaSys/diagram.php

![Screenshot 2024-04-03 151921](https://github.com/HGustavs/LenaSYS/assets/164863298/b9eeab13-c3bf-48fb-acea-7eb55bb199f4)
> Image 5: Class diagram example. Filepath: DuggaSys/diagram.php


Image 6 shows how these different choices of example diagrams are created in the diagram.php file while image 7 gives a insight in how they are used in the toggleDiagramDropdown() function in diagram.js file.

![b7a84abb198ee018e7c44c2aa2d85216](https://github.com/HGustavs/LenaSYS/assets/164863298/a79fd1b5-410d-4cc3-a831-9266eb3347c1)
> Image 6: diagramDropDownToggle. Filepath: DuggaSys/diagram.php


![60f18020b803db94abe5c3baab88f7ce](https://github.com/HGustavs/LenaSYS/assets/164863298/564d8d44-c10b-4751-a550-084de2c28c72)
> Image 7: toggleDiagramDropdown(). Filepath: DuggaSys/diagram.js

## IO-Handeling

For input and output handeling the diagram_IOHandler.php file handels features like loading, uploading and usage of example canvas with the implemenentations made in the diagram_IOHandler.js file. The diagram_IOHandler.php file essentially acts as a user interface for diagrams where directories can be created etc. For example one could upload a pre-created class diagram and use it here, altough its not specifically created for class diagrams, instead various of other formats can be used. Image 8 shows functionality of the diagram_IOHandler.php file which could be used for a class diagram.

![Screenshot 2024-04-04 114445](https://github.com/HGustavs/LenaSYS/assets/164863298/9f810386-aa37-479c-b606-ff9ea63fb71f)
> Image 8: IO-Handeling. Filepath: Duggasys/diagram_IOHandler.php