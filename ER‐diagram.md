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
### Box Selection
### ER Entities
### ER Relations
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


