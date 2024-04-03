When new developers enter the project some confusion can arise to what type of functionality certain diagram files use for class diagrams and which files are used for the diagrams. This Wiki page gives an overall explanation of different functionality that diagram files use for handeling class diagrams and how it's implemented with various functions in DuggaSys.

# Diagrams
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