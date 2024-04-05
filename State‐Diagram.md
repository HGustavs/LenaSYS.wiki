# State-chart Diagram wiki

## Current Functionality

The State-diagram tool is a web based tool giving users the ability to create and edit state chart diagrams. This wiki is made with the intent to clarify and give a general outlook of the state-chart diagram functions of the DuggaSys diagram tool. The diagram tool offers the following features used for creating State-chart diagrams:

* Adding and editing states
* Adding and editing initial/start nodes, final/end nodes and super state
* Adding and editing transition between states

# Toolbar for diagram

## Modes:

### State-Chart states

The toolbar on the left-hand side has many different features that can be used to create
state-chart diagrams. To get a state you press and hold on the ER entity icon represented by a big square. That will create a pop out menu that includes State-chart states. 

![Skärmbild 2024-04-03 113324](https://github.com/HGustavs/LenaSYS/assets/129264882/23ee0940-e09a-45a7-b6d6-d05b43800a74)


By double clicking a state or using the "o" key shortcut and clicking on the element. Or clicking on the "option" tab on the right side of the window, then the "options" panel pops out from the right side of the screen. This panel allows for editing of the Name, attributes and the color of the state. The panel also includes 2 buttons, one of witch a used to save the edited name, attributes and color. And the other button is used to lock the states position in the diagram and stops it from being moved until it is unlocked with the same button. 

![Skärmbild 2024-04-04 142931](https://github.com/HGustavs/LenaSYS/assets/129264882/1acdf830-aaa2-4298-9c21-926da9a20161)

[#13607](https://github.com/HGustavs/LenaSYS/issues/13607)

Issue relating to changing of attributes in options menu:
[#13961](https://github.com/HGustavs/LenaSYS/issues/13961)



The panel also allows the user to transform the selected element into one of 4 options. A UML class element, a ER entity, an IE entity or a state.

![Skärmbild 2024-04-04 155545](https://github.com/HGustavs/LenaSYS/assets/129264882/cdc85207-f3a9-4711-84e3-ec8d8c5413ad)

Issue relating to changing of types in options:
[#14058](https://github.com/HGustavs/LenaSYS/issues/14058)



### State elements

To create an initial state, a final state or a super state you press and hold the initial state icon represented by a white circle. 

![Skärmbild 2024-04-03 112818](https://github.com/HGustavs/LenaSYS/assets/129264882/85a305cd-59c5-4b05-975e-73fddc5ffa50)

Just like with the regular states, you can double click these elements or clicking on the key "o" and clicking the element or clicking on the "option" tab on the right side of the window, to get the "option" menu. But with the initial state and the final state the options only include picking a color for the element and the two buttons "save" and "lock" with the same functionality that they have with the regular state.

![Skärmbild 2024-04-04 161347](https://github.com/HGustavs/LenaSYS/assets/129264882/9619e700-55d7-4111-89a0-c58037d70d70)

While with the super state you also get the option to rename the element as well as the same color, save and lock options.


![Skärmbild 2024-04-04 161730](https://github.com/HGustavs/LenaSYS/assets/129264882/4c7a9d0c-204b-4e44-9486-f781c6ea76b2)

Issue relating to clipping outline for superstate:
[#14038](https://github.com/HGustavs/LenaSYS/issues/14038) 

Issue relating to movement of super states and lifelines:
[#14192](https://github.com/HGustavs/LenaSYS/issues/14192)


### State transition

The "line" functionality in the toolbar on the left-hand side is used to create arrows/lines between the different state-chart elements.

![Skärmbild 2024-04-04 162046](https://github.com/HGustavs/LenaSYS/assets/129264882/c1fbeaaf-da62-4ddb-8f2a-91abe9088235)

By double clicking the lines or clicking on the key "o" and clicking the line or clicking on the "option" tab on the right side of the window, you get the same "option" menu. But with the lines the options include "Label" where you can ad a label and decide if the arrow should represent an "include" relation between the different elements. You also get "Cardinalities" option where you can set the "start" and/or "end" cardinalities of the line. You also get the "icon" option to pick at what end the line should have arrows. As well as a "Line type" option to decide if the line should go straight from one element to the next or if it should be segmented to follow the grid of the diagram. And lastly you have the usual "save" button to confirm the changes made.

![Skärmbild 2024-04-04 162759](https://github.com/HGustavs/LenaSYS/assets/129264882/a1f12490-22d9-4241-bd1a-a586c947f987)

Some issues involving the Line functionality of the diagram tool include:

Issue relating to lines drawn between initial states and regular states:
[#13649](https://github.com/HGustavs/LenaSYS/issues/13649)

Issue relating to the label of recursive arrow being behind its state:
[#14191](https://github.com/HGustavs/LenaSYS/issues/14191)

Issue relating to the saving of Straight vs Segmented lines:
[#13730](https://github.com/HGustavs/LenaSYS/issues/13730)

## Some functions relating to state-chart diagrams (DuggaSys/diagram.php)
* `setElementPlacementType(type)`: <br> Sets the type of State-Diagram element to be placed when using the placement tool.

* `togglePlacementType(parentType, childType)`: <br> Toggles the visibility of specific State-Diagram element types within the placement tool.
