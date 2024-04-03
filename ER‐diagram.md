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

### ER Entity
<img width="200" alt="Screenshot 2024-04-03 at 16 32 54" src="https://github.com/HGustavs/LenaSYS/assets/129263559/bb0279d2-a1e8-4f1c-a607-a9d0f6cea2bb">

ER entity function allows the user to add ER-entity to the diagram. Each ER-entity represents an object which is representation of concepts or data. Each entity can hold a name of an object. ER entity is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty square which indicates ER-entity or using keyboard by pressing "3" . 

By double-clicking on entity, "Options" panel comes on the right side of the screen with options : Type (ER, IE, UML, SD), Name, Variant (weak, normal) and Color (11 colors). Changes can be saved by clicking "Save". 
<img width="616" alt="Screenshot 2024-04-03 at 16 42 32" src="https://github.com/HGustavs/LenaSYS/assets/129263559/c70643bf-5421-4358-be20-448c2f1a8c3d">

An entity can be "Locked/Unlocked", preventing its movement or the placement of other entities too closely.
<img width="633" alt="Screenshot 2024-04-03 at 16 49 44" src="https://github.com/HGustavs/LenaSYS/assets/129263559/8cf47606-6373-46b9-8b04-d0075e686849">


### ER Relations
<img width="197" alt="Screenshot 2024-04-03 at 16 52 02" src="https://github.com/HGustavs/LenaSYS/assets/129263559/49218b35-e8e1-4982-9b4f-1ec375b03afd">

ER Relations represents relationship between entities. Relationship can have a name and by double-clicking on it it provides same "Options" panel as ER ER entity. ER Relations is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty "diamond" which indicates ER-entity or using keyboard by pressing "4". 
<img width="493" alt="Screenshot 2024-04-03 at 16 56 55" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d922b875-e0e4-497c-8d47-03c79564687e">


### Line
### UML initial states
### Sequence lifeline
### Notes

## Camera:
### Reset view

## History:
### Reset diagram 
### Redo
### Undo
### Enter replay mode

## ER Table
### Toggle ER-Table

## Testcase
### Toggle test-cases


### Technical Description
The ER Diagram Tool is implemented using the following technologies:

* HTML, CSS, and JavaScript for the front-end
* PHP for handling server-side requests
* MySQL for storing diagram data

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


