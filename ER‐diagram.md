# ER-diagram Wiki

##   Current Functionality
The ER Diagram Tool is a web-based application that allows users to create and edit ER (Entity-Relationship) diagrams. The tool offers the following features:

* Adding and editing entities, attributes, and relationships
* Adding and editing cardinality constraints (1-to-1, 1-to-many, many-to-many)
* Adding and editing notes
* Camera functionality
* Grid and snap-to-grid functionality
* Ruler for measuring distances
* Undo and redo functionality
* Exporting diagrams

The main page of the application:

<img width="1413" alt="main" src="https://github.com/HGustavs/LenaSYS/assets/129263559/24a432b3-59d5-4d0e-9257-8becb652619e">

# Toolbar for diagram

## Modes:

### Pointer
<img width="42" alt="Screenshot 2024-04-03 at 16 05 52" src="https://github.com/HGustavs/LenaSYS/assets/129263559/78916596-cd0b-4517-a9ef-ac40286e0fef">

Pointer allows the user navigate the workspace - select and move different objects (entities, relations, lines, notes...). Pointer can be activated by left-click on a mouse on the Pointer icon or using keyboard by pressing "1".

### Box Selection
<img width="42" alt="Screenshot 2024-04-03 at 16 30 41" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d9c2ac8d-a20b-4bd8-b938-fd472be973e9">

Box Selection function allows to select multiple elements within the selected area. It can be activated by left-click on a mouse on the Box Selection icon or using keyboard by pressing "2". To select multiple elements user needs to click on the start point of the area which user needs to be selected ant drag the marked area over the elements. After marking the elements they could be deleted or moved.

<img width="667" alt="Screenshot 2024-04-03 at 21 21 15" src="https://github.com/HGustavs/LenaSYS/assets/129263559/afb3dd1c-a759-4cb9-8bbd-e94306dba42f">


### ER Entity
<img width="200" alt="Screenshot 2024-04-03 at 16 32 54" src="https://github.com/HGustavs/LenaSYS/assets/129263559/bb0279d2-a1e8-4f1c-a607-a9d0f6cea2bb">

ER entity function allows the user to add ER-entity to the diagram. Each ER-entity represents an object which is representation of concepts or data. Each entity can hold a name of an object. ER entity is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty square which indicates ER-entity or using keyboard by pressing "3" . 

By double-clicking on entity, "Options" panel comes on the right side of the screen with options : Type (ER, IE, UML, SD), Name, Variant (weak, normal) and Color (11 colors). Changes can be saved by clicking "Save". 

<img width="616" alt="Screenshot 2024-04-03 at 16 42 32" src="https://github.com/HGustavs/LenaSYS/assets/129263559/c70643bf-5421-4358-be20-448c2f1a8c3d">

An entity can be "Locked/Unlocked", preventing its movement or the placement of other entities too closely.

<img width="504" alt="Screenshot 2024-04-03 at 21 22 51" src="https://github.com/HGustavs/LenaSYS/assets/129263559/ef7edd4f-e8ef-40f2-b4f8-a92ce87f8eec">


### ER Relations
<img width="197" alt="Screenshot 2024-04-03 at 16 52 02" src="https://github.com/HGustavs/LenaSYS/assets/129263559/49218b35-e8e1-4982-9b4f-1ec375b03afd">

ER Relations represents association/relation between entities. Relations can have a name and by double-clicking on it it provides same "Options" panel as ER ER entity. ER Relations is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty "diamond" which indicates ER-relation or using keyboard by pressing "4". 

<img width="493" alt="Screenshot 2024-04-03 at 16 56 55" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d922b875-e0e4-497c-8d47-03c79564687e">

<br>
<img width="47" alt="Screenshot 2024-04-04 at 10 49 25" src="https://github.com/HGustavs/LenaSYS/assets/129263559/e5ba3ef5-f107-4ddc-b964-80fb6e0a72cc">

An attribute allows user to create attributes for entities. Attribute can be selected by double-clicking on the "oval". By double-clicking on en attribute, "Options" panel comes on the right side of the screen with options: Name, Variant(normal, weakKey, multiple, candidate, primary, computed) and it can be save and/or locked/unlocked. 

<img width="487" alt="Screenshot 2024-04-03 at 21 30 40" src="https://github.com/HGustavs/LenaSYS/assets/129263559/1544dda4-e20d-4743-92e4-9d03da2b5f38">



### Line
<img width="44" alt="Screenshot 2024-04-03 at 21 12 26" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d6904ee1-8ef5-438d-bd31-163792257e7d">

Line represents connection between elements. Line can be activated by clicking on en icon or using keyboard by pressing "7". By double-clicking on the line, "Options" panel comes on the right side of the screen with option: Kinds(normal, double, recursive). 

<img width="559" alt="Screenshot 2024-04-03 at 21 34 47" src="https://github.com/HGustavs/LenaSYS/assets/129263559/6d284d2b-8e4b-43d4-b480-2eb165ecd8b1">


### Other tools which are not used for ER-diagram:
* UML initial states
* Sequence lifeline
* Notes


## Camera:
### Reset view
<img width="50" alt="Screenshot 2024-04-03 at 21 36 49" src="https://github.com/HGustavs/LenaSYS/assets/129263559/e6083b45-bf42-40de-9582-b543dc05ba2e">

Reset view tool centers the camera to reset the view to the original size. This can be done by clicking on the Reset view icon or clicking on a "HOME" button. 

## History:
### Reset diagram 
<img width="50" alt="Screenshot 2024-04-04 at 09 16 36" src="https://github.com/HGustavs/LenaSYS/assets/129263559/83f21cb7-e780-422f-9af5-e1bee7d3a2cd">

Reset diagram tool resets the diagram to the default view. Tool can be activated by clicking on the icon.

### Redo
<img width="44" alt="Screenshot 2024-04-04 at 09 19 04" src="https://github.com/HGustavs/LenaSYS/assets/129263559/5e644803-49c2-42ae-9a29-25d2d5edc350">

Redo tool redoes the last change. For example if "Undo" actions needs to be reset. It can be activated by clicking on the icon or by pressing "CTRL + Y" on the keyboard. 

### Undo
<img width="44" alt="Screenshot 2024-04-04 at 09 22 54" src="https://github.com/HGustavs/LenaSYS/assets/129263559/e4403da7-c2d4-4557-9458-fd59844a0356">

Undo toll undoes the last change. It can be activated by clicking on the icon or by pressing "CTRL + Z" on the keyboard. 

### Enter replay mode
<img width="44" alt="Screenshot 2024-04-04 at 09 24 09" src="https://github.com/HGustavs/LenaSYS/assets/129263559/82e1e8cd-30b6-4573-b88f-2f03496fbf7b">

Replay mode shows the sequence of changes under the diagram creating process. "Play" button allows user to start/pause the replay. "Replay" button allows user to repeat the action. "Exit" button exits the replay mode. It can be also exited by pressing "escape" button on the keyboard.  
<img width="990" alt="Screenshot 2024-04-04 at 09 31 39" src="https://github.com/HGustavs/LenaSYS/assets/129263559/c63c8629-14d0-4a51-83fb-ec5d6fbd7445">

The "Delay" option allows user to delay the process (0.1s, 0.25s, 0.5s, 0.75s, 1s, 1.25s, 1.5s, 1.75s, 2s). It can be enabled by dragging the cursor to the left or right.
The "Change" option allows the user to follow changes one after another at their own chosen speed. It can be enabled by dragging the cursor to the left or right.
<img width="456" alt="Screenshot 2024-04-04 at 09 40 27" src="https://github.com/HGustavs/LenaSYS/assets/129263559/2f8690c0-0e0a-4f14-a2d5-58775aa32aa9">


## ER Table
### Toggle ER-Table
<img width="47" alt="Screenshot 2024-04-04 at 09 42 21" src="https://github.com/HGustavs/LenaSYS/assets/129263559/54487ddf-43a5-406c-8ba1-35f5e857784d">

Toggle ER-Table function shows a relation data table with all properties included. After clicking on the icon or pressing "E" on the keyboard properties can be seen on the right side of the screen in the "Options" container.

<img width="934" alt="Screenshot 2024-04-04 at 09 47 47" src="https://github.com/HGustavs/LenaSYS/assets/129263559/3a796545-37bf-476f-971b-478832e8cc2f">


## Testcase
### Toggle test-cases
<img width="46" alt="Screenshot 2024-04-04 at 09 48 58" src="https://github.com/HGustavs/LenaSYS/assets/129263559/40f16c1e-e01f-4e16-acd1-1c30a54ae6a6">

It is used for state diagrams.


## Check
### Toggle error-check
<img width="48" alt="Screenshot 2024-04-04 at 09 54 20" src="https://github.com/HGustavs/LenaSYS/assets/129263559/a34405c1-c3ec-4d6e-be08-bed1db7c729e">


Toggle error-check shows errors on the ER-diagram. After clicking on the icon or pressing "H" on the keyboard mistakes will be shown with the red boarder on the ER-diagram. 
<img width="637" alt="Screenshot 2024-04-04 at 09 53 12" src="https://github.com/HGustavs/LenaSYS/assets/129263559/7d800f86-3eaa-4cac-9a4c-81d3f99703d3">


## Save
### Save current diagram
<img width="50" alt="Screenshot 2024-04-04 at 10 04 04" src="https://github.com/HGustavs/LenaSYS/assets/129263559/0530349a-d86c-423c-a203-008d57670cef">

By clicking on "Save current diagram" button a table with required name for the diagram shows up. After clicking on "Save" diagram will be saved in ????????
<img width="321" alt="Screenshot 2024-04-04 at 10 06 36" src="https://github.com/HGustavs/LenaSYS/assets/129263559/2f6d89c2-fc51-4012-a28f-198fb5183a92">


### Technical Description
The ER Diagram Tool is implemented using the following technologies:

* HTML, CSS, and JavaScript for the front-end
* PHP for handling server-side requests
* MySQL for storing diagram data

## Current Functions (Duggasys/diagram.php)
* setElementPlacementType(type): <br> Sets the type of ER-Diagram element to be placed when using the placement tool.

* togglePlacementType(parentType, childType): <br> Toggles the visibility of specific ER-Diagram element types within the placement tool.

* holdPlacementButtonDown(type):  <br>
  Handles the mouse button event when placing an ER-Diagram element.

* holdPlacementButtonUp(): <br> Handles the mouse button release event when placing an ER-Diagram element.

* togglePlacementTypeBox(parentType, childType): <br> Toggles the visibility of the specific ER-Diagram element type selection box within the placement tool.

* centerCamera(): <br> Centers the camera on the diagram.

* resetDiagramAlert(): <br> Alerts the user that the diagram will be reset.

* toggleErTable(): <br> Toggles the visibility of the ER-Diagram table.

* toggleErrorCheck(): <br> Toggles the error checking feature for the ER-Diagram.

* toggleGrid(): <br> Toggles the grid for the ER-Diagram.

* toggleSnapToGrid(): <br> Toggles the snap-to-grid feature for the ER-Diagram.

* toggleRuler(): <br> Toggles the ruler for the ER-Diagram.

* toggleA4Template(): <br> Toggles the A4 template for the ER-Diagram.

* toggleA4Vertical(): <br> Toggles the A4 template's vertical orientation.

* toggleA4Horizontal(): <br> Toggles the A4 template's horizontal orientation.

* toggleDarkmode(): <br> Toggles the dark mode for the ER-Diagram.

* toggleDiagramDropdown(): <br> Toggles the diagram dropdown menu for the ER-Diagram.

* loadMockupDiagram(): <br> Loads a mockup diagram for the ER-Diagram.

* importDiagram(): <br> Imports an ER-Diagram.

* loadDiagram(): <br> Loads an ER-Diagram from local storage.

* undoLastAction(): <br> Undoes the last action taken on the ER-Diagram.

* redoLastAction(): <br> Redoes the last undone action on the ER-Diagram.





### Front-end
The front-end of the ER Diagram Tool is built using HTML, CSS, and JavaScript. The user interface is composed of a toolbar for adding and editing elements, a canvas for creating and editing the diagram, and a panel for displaying properties and options.

* The toolbar contains buttons for adding and editing different types of elements, including entities, attributes, relationships, and notes. The toolbar also has buttons for toggling grid and snap-to-grid functionality, ruler, and undo/redo functionality.

* The canvas is where the user can create and edit the ER diagram. The canvas is implemented using SVG (Scalable Vector Graphics), which allows for the creation of vector-based graphics that can be scaled without losing quality.

* The properties and options panel is used for displaying and editing the properties of the selected element. The panel is hidden by default and can be shown by clicking on the element.

### Back-end
The back-end of the ER Diagram Tool is built using PHP and MySQL. The server-side scripts handle requests from the front-end, such as adding and editing elements, and storing the diagram data in the database.

The diagram data is stored in a MySQL database using a JSON format. This allows for easy storage and retrieval of the diagram data.

### Communication
The front-end and back-end communicate using AJAX (Asynchronous JavaScript and XML) requests. The front-end sends requests to the server-side scripts, which then process the request and return the data to the front-end.

### Security
To ensure the security of the diagram data, all requests are verified using a secure authentication mechanism. This ensures that only authorized users can access and modify the diagram data.

### Testing
The ER Diagram Tool is tested using a combination of manual and automated testing methods. Manual testing is used to verify the functionality and usability of the tool, while automated testing is used to ensure the reliability and performance of the tool.


