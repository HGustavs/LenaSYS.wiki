# ER-diagram Wiki

##   Current Functionality
The ER Diagram Tool is a web-based application that allows users to create and edit ER (Entity-Relationship) diagrams. The tool offers the following features:

* Adding and editing entities, attributes, and relationships
* Adding and editing cardinality constraints (1-to-1, 1-to-many, many-to-many)
* Import/Export diagrams

The main page of the application:

<img width="1413" alt="main" src="https://github.com/HGustavs/LenaSYS/assets/129263559/24a432b3-59d5-4d0e-9257-8becb652619e">

# Toolbar for diagram

## Modes:

### ER Entity
<img width="200" alt="Screenshot 2024-04-03 at 16 32 54" src="https://github.com/HGustavs/LenaSYS/assets/129263559/bb0279d2-a1e8-4f1c-a607-a9d0f6cea2bb">

ER entity function allows the user to add ER-entity to the diagram. Each ER-entity represents an object which is representation of concepts or data. Each entity can hold a name of an object. ER entity is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty square which indicates ER-entity or using keyboard by pressing "3" . 

By double-clicking on entity, "Options" panel comes on the right side of the screen with options : Type (ER, IE, UML, SD), Name, Variant (weak, normal) and Color (11 colors). Changes can be saved by clicking "Save". 
<br>Issue reference: #13116, #12358

<img width="616" alt="Screenshot 2024-04-03 at 16 42 32" src="https://github.com/HGustavs/LenaSYS/assets/129263559/c70643bf-5421-4358-be20-448c2f1a8c3d">

An entity can be "Locked/Unlocked", preventing its movement or the placement of other entities too closely.

<img width="504" alt="Screenshot 2024-04-03 at 21 22 51" src="https://github.com/HGustavs/LenaSYS/assets/129263559/ef7edd4f-e8ef-40f2-b4f8-a92ce87f8eec">


### ER Relations
<img width="197" alt="Screenshot 2024-04-03 at 16 52 02" src="https://github.com/HGustavs/LenaSYS/assets/129263559/49218b35-e8e1-4982-9b4f-1ec375b03afd">
<br>Issue reference: #12162

ER Relations represents association/relation between entities. Relations can have a name and by double-clicking on it it provides same "Options" panel as ER ER entity. ER Relations is set by default but it can also be activated by long-pressing on the icon and selected by clicking on empty "diamond" which indicates ER-relation or using keyboard by pressing "4". 

<img width="493" alt="Screenshot 2024-04-03 at 16 56 55" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d922b875-e0e4-497c-8d47-03c79564687e">

<br>
<img width="47" alt="Screenshot 2024-04-04 at 10 49 25" src="https://github.com/HGustavs/LenaSYS/assets/129263559/e5ba3ef5-f107-4ddc-b964-80fb6e0a72cc">

An attribute allows user to create attributes for entities. Attribute can be selected by double-clicking on the "oval". By double-clicking on en attribute, "Options" panel comes on the right side of the screen with options: Name, Variant(normal, weakKey, multiple, candidate, primary, computed) and it can be save and/or locked/unlocked. 

<img width="487" alt="Screenshot 2024-04-03 at 21 30 40" src="https://github.com/HGustavs/LenaSYS/assets/129263559/1544dda4-e20d-4743-92e4-9d03da2b5f38">



### Line
<img width="44" alt="Screenshot 2024-04-03 at 21 12 26" src="https://github.com/HGustavs/LenaSYS/assets/129263559/d6904ee1-8ef5-438d-bd31-163792257e7d">

Line represents connection between elements. Line can be activated by clicking on en icon or using keyboard by pressing "7". By double-clicking on the line, "Options" panel comes on the right side of the screen with option: Kinds(normal, double, recursive). 
<br>Issue reference: #13470

<img width="559" alt="Screenshot 2024-04-03 at 21 34 47" src="https://github.com/HGustavs/LenaSYS/assets/129263559/6d284d2b-8e4b-43d4-b480-2eb165ecd8b1">


## ER Table
### Toggle ER-Table
<img width="47" alt="Screenshot 2024-04-04 at 09 42 21" src="https://github.com/HGustavs/LenaSYS/assets/129263559/54487ddf-43a5-406c-8ba1-35f5e857784d">
<br>Issue reference: #11996

Toggle ER-Table function shows a relation data table with all properties included. After clicking on the icon or pressing "E" on the keyboard properties can be seen on the right side of the screen in the "Options" container.
<br>Issue reference: #13218, #13212

<img width="934" alt="Screenshot 2024-04-04 at 09 47 47" src="https://github.com/HGustavs/LenaSYS/assets/129263559/3a796545-37bf-476f-971b-478832e8cc2f">

## Check
### Toggle error-check
<img width="48" alt="Screenshot 2024-04-04 at 09 54 20" src="https://github.com/HGustavs/LenaSYS/assets/129263559/a34405c1-c3ec-4d6e-be08-bed1db7c729e">


Toggle error-check shows errors on the ER-diagram. After clicking on the icon or pressing "H" on the keyboard mistakes will be shown with the red boarder on the ER-diagram. The message "Error Check tool is ON" shows up. By clicking again on the icon the message "Error Check tool is OFF" and mistakes are not shown anymore.
<img width="637" alt="Screenshot 2024-04-04 at 09 53 12" src="https://github.com/HGustavs/LenaSYS/assets/129263559/7d800f86-3eaa-4cac-9a4c-81d3f99703d3">

<br>Issue reference: #12804

## Save
### Save current diagram
<img width="50" alt="Screenshot 2024-04-04 at 10 04 04" src="https://github.com/HGustavs/LenaSYS/assets/129263559/0530349a-d86c-423c-a203-008d57670cef">

By clicking on "Save current diagram" button a table with required name for the diagram shows up. After clicking on "Save" diagram will be saved.

<br>
<img width="321" alt="Screenshot 2024-04-04 at 10 06 36" src="https://github.com/HGustavs/LenaSYS/assets/129263559/2f6d89c2-fc51-4012-a28f-198fb5183a92">


## Current Functions (Duggasys/diagram.php)
* `setElementPlacementType(type)`: <br> Sets the type of ER-Diagram element to be placed when using the placement tool.

`<br>
function setElementPlacementType(type = elementTypes.EREntity)<br>
{<br>
    elementTypeSelected = type;<br>
}<br>
`
The code defines a function called setElementPlacementType with a parameter type set to a default value of elementTypes.EREntity. Inside the function, it assigns the value of the parameter type to the variable elementTypeSelected. This function is likely intended to set the placement type of an element in a system or application, with the default placement type being an entity in an Entity-Relationship (ER) diagram.

* `togglePlacementType(parentType, childType)`: <br> Toggles the visibility of specific ER-Diagram element types within the placement tool.

* `togglePlacementTypeBox(parentType, childType)`: <br> Toggles the visibility of the specific ER-Diagram element type selection box within the placement tool.

* `toggleErTable()`: <br> Toggles the visibility of the ER-Diagram table.

* `toggleErrorCheck()`: <br> Toggles the error checking feature for the ER-Diagram.

* `toggleDiagramDropdown()`: <br> Toggles the diagram dropdown menu for the ER-Diagram.

* `importDiagram()`: <br> Imports an ER-Diagram.



