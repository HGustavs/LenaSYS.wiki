# General information (2023-05-04)
This file mainly manages user inputs as well as initializing different properties in the diagram in Diagram Dugga. The user inputs range from keyboard shortcuts for the toolbar buttons and actions on the diagram canvas involving the mouse. Mouse actions such as clicking an element, clicking and dragging an element, etc.

# Classes. Lines 1-719 (2023-05-04)
Gets more detailed documentation due to their importance and extensive use in the file. 

## The Point class has two points; x and y. It can be used as a 2D-vector. Lines 3-28. 

The add(other) function adds another Point’s values to its own. Lines 20-27. 

## The StateChange class represents a change stored in the StateMachine. StateChange contains a list of StateChange.ChangeTypes in the local property stateChanges, that in turn contains a flag to describe each change. Lines 30-101. 

The appendValuesFrom(changes) function copies the keys that aren’t blacklisted (aren’t equal to “id”) of another StateChange. Lines 82-100. 

## The StateChangeFactory class constructs state changes with appropriate values set for each situation. This factory will also map passed argument into correct properties in the valuesPassed object. Lines 103-320. 

The static ElementCreated(element) function gets the values that are unique from the default and returns a new StateChange with the element ids and those values. Lines 108-128. 

The static ElementsDeleted(elements) function returns a new StateChange with the elements ids of the elements that have been or are going to be deleted. Lines 130-144. 

##  The function static ElementsMoved(elementIDs, moveX, moveY) returns an array with the element ids, the x and y distance they were moved (null if they weren’t), as well as the time that the values were pushed to the array. Lines 146-170. 

The static ElementResized(elementIDs, changeX, changeY) function returns a new StateChange with the element ids and the width change. Lines 172-185. 

The static ElementMovedAndResized(elementIDs, moveX, moveY, changeX, changeY) function returns a new StateChange with the element ids, together with the x-axis movement and width change. Lines 187-202 

The static ElementAttributesChanged(elementID, changeList) function returns a new StateChange with the element ids and the changed attributes. Lines 204-217. 

The static LineAdded(line) function gets the values that are unique from the default and returns a new StateChange with the line ids and those values. Lines 219-240. 

The static LinesRemoved(lines) function returns a new StateChange with the line ids of the lines that have been or are going to be removed. Lines 242-256. 

The function static ElementsAndLinesDeleted(elements, lines) function returns a new StateChange with the line and element ids of the lines and elements that have been or are going to be removed. Lines 258-278. 

The static ElementsAndLinesCreated(elements, lines) function returns an array with the element and line ids, the values that are different from the default and the time that they were pushed to the array. Lines 280-320. 