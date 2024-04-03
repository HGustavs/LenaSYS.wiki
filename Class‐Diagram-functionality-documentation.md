When new developers enter the project some confusion can arise to what type of functionality certain diagram files use for class diagrams and which files are used for the diagrams. This Wiki page gives an overall explanation of different functionality that diagram files use for handeling class diagrams and how it's implemented with various functions in DuggaSys.

## appearance panel
I have been documenting the relationship between the functionality in diagram.php and how its architecture is defined in the class diagram. So I looked into diagram.php more deeply and saw a function that seemed right for handling data such as the relation's name, type, font, and colors.

image1 is the appearance panel that you can find in diagram.php where the user actions update the  display. 
<img width="242" alt="Screenshot 2024-04-03 at 16 39 27" src="https://github.com/HGustavs/LenaSYS/assets/129367092/b9b4578d-9397-43bf-afad-8bd977edc1a2">

diagram.php: Appearance. Filepath: DuggaSys/diagram.php



## Class Diagram

Image2 is the class diagram that shows classes and attributes based on user settings. The Appearance class has properties like relationName, backgroundColor, etc., set by the user.
<img width="917" alt="Screenshot 2024-04-03 at 18 21 13" src="https://github.com/HGustavs/LenaSYS/assets/129367092/72643808-7d58-4d53-acb4-ccdbdaf78a25">
diagram.php: Class diagram example. Filepath: DuggaSys/diagram.php



## Code example:

The code shows how diagram.php could look like.
Image3 is an example that illustrates how diagram.php works with the class diagram, showing how user actions affect what the diagram.php file displays.
<img width="1165" alt="Screenshot 2024-04-03 at 18 25 41" src="https://github.com/HGustavs/LenaSYS/assets/129367092/99f37e08-a5fa-490f-9a2b-28fd9eb0351d">
diagram.php: PHP code example. Filepath: DuggaSys/diagram.php.







## Option panel

The diagram.php file is used to create diagrams of various types. Specifically for class diagrams it contains functionality such as loading a set of example diagrams that can be UML, EI or ER diagram. If UML diagram is loaded it creates an example set of classes, enteties and conditions with its own variables and functions that can be manipualted for change depending on the system to be explained. This example can be seen in image 1 and 2.

![Screenshot 2024-04-03 151829](https://github.com/HGustavs/LenaSYS/assets/164863298/6c72cc0b-4fae-4e94-bc95-de5cc2646bc8)
> diagram.php: Options. Filepath: DuggaSys/diagram.php

![Screenshot 2024-04-03 151921](https://github.com/HGustavs/LenaSYS/assets/164863298/b9eeab13-c3bf-48fb-acea-7eb55bb199f4)
> diagram.php: Class diagram example. Filepath: DuggaSys/diagram.php


Image 3 shows how these different choices of example diagrams are created in the diagram.php file while image 4 gives a insight in how they are used in the toggleDiagramDropdown() function in diagram.js file.

![b7a84abb198ee018e7c44c2aa2d85216](https://github.com/HGustavs/LenaSYS/assets/164863298/a79fd1b5-410d-4cc3-a831-9266eb3347c1)
> diagram.php: diagramDropDownToggle. Filepath: DuggaSys/diagram.php


![60f18020b803db94abe5c3baab88f7ce](https://github.com/HGustavs/LenaSYS/assets/164863298/564d8d44-c10b-4751-a550-084de2c28c72)
> diagram.js: toggleDiagramDropdown(). Filepath: DuggaSys/diagram.js