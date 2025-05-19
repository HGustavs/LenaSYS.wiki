When new developers enter the project some confusion might arise to what type of functionality certain diagram files use for class diagrams and which files are used for the diagrams. This Wiki page gives an overall explanation of different functionality that diagram files use for handeling UML and Class diagrams and how it's implemented with various functions in DuggaSys. 

# Current functionality for UML Class diagrams.
The UML/Class diagram tool is used to create and manipulate UML and Class diagrams where its main page is shown in image 1 below. Some functions that the tool gives are:

* Adding and editing UML related objects
* Use pre-created frameworks for Class diagrams
* Import/Export diagrams
* Place and move elements using drag-and-drop
* Snap objects to align automatically (especially useful for Sequence Diagrams)
* Change layer order with "Bring to Front" and "Send to Back" buttons
(Main file: DuggaSys/diagram.php)

Original issue reference: #11248

![Screenshot 2024-04-05 090145](https://github.com/HGustavs/LenaSYS/assets/164863298/a5c11a0d-150f-4682-b1a4-8eeb6e87c9eb)
> Image 1: Main page. Filepath: Duggasys/diagram.php


# UML / Class diagram toolbar options

The UML/Class diagram toolbar provides several tools that let you build and customize your diagrams. Below are the main options and what they do, with examples and images to help you understand how they work.

## UML Class
This function is used to create a class/entity for a class diagram with a preset structure that contains attributes and function seperatly. Image 2 and 3 shows how a UML class can be created in the diagram.php file below.
Issue reference: #11445, #11556, #11480

![Screenshot 2024-04-04 122450](https://github.com/HGustavs/LenaSYS/assets/164863298/1b277742-3ee2-42a1-b521-1ceca9109f1b)
> Image 2: UML Class. Filepath: DuggaSys/diagram.php


![Screenshot 2024-04-04 122506](https://github.com/HGustavs/LenaSYS/assets/164863298/66a72d5c-63aa-4dbe-b0a7-4bfd4e2573d7)
> Image 3: Classes creation. Filepath: DuggaSys/diagram.php


The functionality to place the elements or the entities are created in the diagram.js file and shown in image 4. This functionality is called from the diagram.php file which acts like a mouseplacer of a chosen UML class. 

![Screenshot 2024-04-04 122708](https://github.com/HGustavs/LenaSYS/assets/164863298/8771f1d6-a215-45be-9e56-9d5d6067b464)
> Image 4: UML Classes implementation. Filepath: DuggaSys/diagram.js

## UML Inheritance
This functionality is used to create a connection or a type of relation between different classes in a UML/Class diagram to illustrate inheritance or that various features are passed on from one class to another. Image 5 shows how the module/triangle creates the connection and indicates inheritance. Example that a Tesla class could inherit from the Car class.
Issue reference: #11763
![Screenshot 2024-04-05 094851](https://github.com/HGustavs/LenaSYS/assets/164863298/a1bf8a52-d2ad-46e8-a6b6-07ea46ff3f98)
> Image 5: UML Inheritance. Filepath: DuggaSys/diagram.php



## Option Panel

The diagram.php file is used to create diagrams of various types. Specifically for class diagrams it contains functionality such as loading a set of example diagrams that can be UML, EI or ER diagram. If UML diagram is loaded it creates an example set of classes, enteties and conditions with its own variables and functions that can be manipualted for change depending on the system to be explained. This example can be seen in image 6 and 7.
Issue reference: #12694, #11610

![Screenshot 2024-04-03 151829](https://github.com/HGustavs/LenaSYS/assets/164863298/6c72cc0b-4fae-4e94-bc95-de5cc2646bc8)
> Image 6: Options. Filepath: DuggaSys/diagram.php

![Screenshot 2024-04-03 151921](https://github.com/HGustavs/LenaSYS/assets/164863298/b9eeab13-c3bf-48fb-acea-7eb55bb199f4)
> Image 7: Class diagram example. Filepath: DuggaSys/diagram.php


Image 8 shows how these different choices of example diagrams are created in the diagram.php file while image 9 gives a insight in how they are used in the toggleDiagramDropdown() function in diagram.js file.

![b7a84abb198ee018e7c44c2aa2d85216](https://github.com/HGustavs/LenaSYS/assets/164863298/a79fd1b5-410d-4cc3-a831-9266eb3347c1)
> Image 8: diagramDropDownToggle. Filepath: DuggaSys/diagram.php


![60f18020b803db94abe5c3baab88f7ce](https://github.com/HGustavs/LenaSYS/assets/164863298/564d8d44-c10b-4751-a550-084de2c28c72)
> Image 9: toggleDiagramDropdown(). Filepath: DuggaSys/diagram.js


# Current functions (Duggasys/diagram.php, duggasys/diagram.js)
* `setElementPlacementType(type)`: <br> Sets the type of Class-Diagram element to be placed when using the placement tool.

* `togglePlacementType(parentType, childType)`: <br> Toggles the visibility of specific Class-Diagram element types within the placement tool.

* `togglePlacementTypeBox(parentType, childType)`: <br> Toggles the visibility of the specific Class-Diagram element type selection box within the placement tool.

* `toggleErrorCheck()`: <br> Toggles the error checking feature for the Class-Diagram.

* `toggleDiagramDropdown()`: <br> Toggles the diagram dropdown menu for the Class-Diagram.

* `importDiagram()`: <br> Imports an Class-Diagram.
