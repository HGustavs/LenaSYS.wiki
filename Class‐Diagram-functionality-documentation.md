When new developers enter the project some confusion might arise to what type of functionality certain diagram files use for class diagrams and which files are used for the diagrams. This Wiki page gives an overall explanation of different functionality that diagram files use for handeling UML and Class diagrams and how it's implemented with various functions in DuggaSys. 

# Current functionality for UML Class diagrams.
The UML/Class diagram tool is used to create and manipulate UML and Class diagrams where its main page is shown in image 1 below. Some functions that the tool gives are:

* Adding and editing UML related objects
* Use pre-created frameworks for Class diagrams
* Import/Export diagrams
* Place and move elements using drag-and-drop
* Change layer order with "Bring to Front" and "Send to Back" buttons
* Change the colors for Class elements
* Undo and Redo changes to UML elements 
(Main file: DuggaSys/diagram.php)

Original issue reference: #11248

![Screenshot 2024-04-05 090145](https://github.com/HGustavs/LenaSYS/assets/164863298/a5c11a0d-150f-4682-b1a4-8eeb6e87c9eb)
> Image 1: Main page. Filepath: Duggasys/diagram.php


# UML / Class diagram options

The UML/Class diagram toolbar provides several tools that let you build and customize your diagrams. Below are the main options and what they do, with examples and images to help you understand how they work.

## UML Class
This tool is used to create a class or entity in your class diagram. Each UML class comes with a predefined structure that separates attributes (variables) from functions (methods).

Images 2 and 3 below show how a UML class can be created using the toolbar. When a class is selected from the toolbar, it can be placed on the canvas using the mouse. This interaction is handled in the diagram.php file, which calls functions from diagram.js to handle how and where the element appears.

Issue references: #11445, #11556, #11480

![Screenshot 2024-04-04 122450](https://github.com/HGustavs/LenaSYS/assets/164863298/1b277742-3ee2-42a1-b521-1ceca9109f1b)
> Image 2: UML Class. Filepath: DuggaSys/diagram.php (Selecting UML Class from the toolbar.)


![Screenshot 2024-04-04 122506](https://github.com/HGustavs/LenaSYS/assets/164863298/66a72d5c-63aa-4dbe-b0a7-4bfd4e2573d7)
> Image 3: Classes creation. Filepath: DuggaSys/diagram.php (Creating a class on the canvas.)


The functionality to place the elements or the entities are created in the diagram.js file and shown in image 4. This functionality is called from the diagram.php file which acts like a mouseplacer of a chosen UML class. 

![Screenshot 2024-04-04 122708](https://github.com/HGustavs/LenaSYS/assets/164863298/8771f1d6-a215-45be-9e56-9d5d6067b464)
> Image 4: UML Classes implementation. Filepath: DuggaSys/diagram.js

## UML Inheritance
This tool is used to connect two UML classes with an inheritance relationship. It visually represents that one class inherits from another or that various features are passed on from one class to another. For example, a Tesla class might inherit from a Car class. Image 5 shows how the module/triangle creates the connection and indicates inheritance.
Issue reference: #11763
![Screenshot 2024-04-05 094851](https://github.com/HGustavs/LenaSYS/assets/164863298/a1bf8a52-d2ad-46e8-a6b6-07ea46ff3f98)
> Image 5: UML Inheritance. Filepath: DuggaSys/diagram.php



## Option Panel

The option panel (shown in images 6 and 7) lets users choose between different diagram types (like UML, ER, or EI). For UML diagrams, the system loads a pre-made example including sample classes and relationships that you can modify.

These examples are defined in diagram.php, while the logic for switching between diagram types is managed by toggleDiagramDropdown() in diagram.js.

Issue reference: #12694, #11610

![Screenshot 2024-04-03 151829](https://github.com/HGustavs/LenaSYS/assets/164863298/6c72cc0b-4fae-4e94-bc95-de5cc2646bc8)
> Image 6: Option panel interface. Filepath: DuggaSys/diagram.php

![Screenshot 2024-04-03 151921](https://github.com/HGustavs/LenaSYS/assets/164863298/b9eeab13-c3bf-48fb-acea-7eb55bb199f4)
> Image 7:Example UML diagram created by the system. Filepath: DuggaSys/diagram.php


Image 8 shows how these different choices of example diagrams are created in the diagram.php file while image 9 gives a insight in how they are used in the toggleDiagramDropdown() function in diagram.js file.

![b7a84abb198ee018e7c44c2aa2d85216](https://github.com/HGustavs/LenaSYS/assets/164863298/a79fd1b5-410d-4cc3-a831-9266eb3347c1)
> Image 8: diagramDropDownToggle. Filepath: DuggaSys/diagram.php


![60f18020b803db94abe5c3baab88f7ce](https://github.com/HGustavs/LenaSYS/assets/164863298/564d8d44-c10b-4751-a550-084de2c28c72)
> Image 9: toggleDiagramDropdown(). Filepath: DuggaSys/diagram.js

## Layer Controls (Z-Index)
Users can manually set the layering of diagram elements using:

“Bring to Front”

“Send to Back”

These buttons are styled to interact with the z property of each element. Triggering them updates the element's render order by reloading the diagram.
Files: options.js, mouse.js

![image](https://github.com/user-attachments/assets/80c2f449-02a1-4261-95c4-1484ad80c221)
> Image 10: bringToFront,sendToBack buttons

## Change class element colors
Change the colors for Class elements – lets you customize the background color of class boxes, which can help group related classes visually or improve readability in larger diagrams.

![image](https://github.com/user-attachments/assets/23797418-bf08-42d9-958c-2c9c03fadcb1)
> Image 11: Displays the possibilty to manipulate the colors. ( colorSelection(element) )

## Undo and Redo changes
This functionality allows users to easily revert recent actions or reapply them. It helps when experimenting with different layouts or structures in the UML diagram, letting you backtrack or move forward through changes without losing progress. 
![image](https://github.com/user-attachments/assets/db53f003-8583-4217-a123-dd354e69d371)
> Image 12: Buttons for toggleStepBack() toggleStepForward()

## Stereotype Label
Stereotypes are supported as part of UML class elements. A stereotype is a label that can be added above the class name to provide additional context or classification (for example, <<interface>>, <<abstract>>, or custom tags). This helps clarify the role or behavior of a class in the system. Stereotypes can be added or edited by clicking on the class element and modifying the input field labeled “Stereotype” in the options panel.

![image](https://github.com/user-attachments/assets/751bb638-2a15-4b04-bea3-acc01f5ced37)
> Image 13: Stereotype box to provide additional information (addToLine("stereotype", "");  element.js, diagram.js,option.js)

# Current functions (Duggasys/diagram.php, duggasys/diagram.js)
* `setElementPlacementType(type)`: <br> Sets the type of Class-Diagram element to be placed when using the placement tool.

* `togglePlacementType(parentType, childType)`: <br> Toggles the visibility of specific Class-Diagram element types within the placement tool.

* `togglePlacementTypeBox(parentType, childType)`: <br> Toggles the visibility of the specific Class-Diagram element type selection box within the placement tool.

* `toggleErrorCheck()`: <br> Toggles the error checking feature for the Class-Diagram.

* `toggleDiagramDropdown()`: <br> Toggles the diagram dropdown menu for the Class-Diagram.

* `importDiagram()`: <br> Imports an Class-Diagram.
