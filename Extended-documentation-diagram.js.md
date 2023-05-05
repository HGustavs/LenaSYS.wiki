# General information (2023-05-04)
This file mainly manages user inputs as well as initializing different properties in the diagram in Diagram Dugga. The user inputs range from keyboard shortcuts for the toolbar buttons and actions on the diagram canvas involving the mouse. Mouse actions such as clicking an element, clicking and dragging an element, etc.

# Classes (2023-05-05) 

Gets more detailed documentation due to their importance and extensive use in the file. 

## The Point class has two points; x and y. It can be used as a 2D-vector. 

The add(other) function adds another Point’s values to its own. 

## The StateChange class represents a change stored in the StateMachine. StateChange contains a list of StateChange.ChangeTypes in the local property stateChanges, that in turn contains a flag to describe each change. 

The appendValuesFrom(changes) function copies the keys that aren’t blacklisted (aren’t equal to “id”) of another StateChange. 

## The StateChangeFactory class constructs state changes with appropriate values set for each situation. This factory will also map passed argument into correct properties in the valuesPassed object. 

The static ElementCreated(element) function gets the values that are unique from the default and returns a new StateChange with the element ids and those values. 

The static ElementsDeleted(elements) function returns a new StateChange with the elements ids of the elements that have been or are going to be deleted. 

##  The function static ElementsMoved(elementIDs, moveX, moveY) returns an array with the element ids, the x and y distance they were moved (null if they weren’t), as well as the time that the values were pushed to the array. 

The static ElementResized(elementIDs, changeX, changeY) function returns a new StateChange with the element ids and the width change. 

The static ElementMovedAndResized(elementIDs, moveX, moveY, changeX, changeY) function returns a new StateChange with the element ids, together with the x-axis movement and width change.  

The static ElementAttributesChanged(elementID, changeList) function returns a new StateChange with the element ids and the changed attributes. 

The static LineAdded(line) function gets the values that are unique from the default and returns a new StateChange with the line ids and those values. 

The static LinesRemoved(lines) function returns a new StateChange with the line ids of the lines that have been or are going to be removed. 

The function static ElementsAndLinesDeleted(elements, lines) function returns a new StateChange with the line and element ids of the lines and elements that have been or are going to be removed. 

The static ElementsAndLinesCreated(elements, lines) function returns an array with the element and line ids, the values that are different from the default and the time that they were pushed to the array. 

##  The class StateMachine handles storage and retrieval of usage history allowing undoing and redoing changes. Internal data should ONLY be modified through class methods to prevent weird behaviour.  

The function save (stateChangeArray, changeType) stores the passed state change into the state machine. If the change is hard it will be pushed onto the history log. A soft change will modify the previously stored state IF that state allows it. The soft state will otherwise be pushed into the history log instead. StateChanges REQUIRE flags to be identified by the stepBack and stepForward methods! Used in a lot of places, mainly when elements or lines are moved, changed, added or removed. 

The function removeFutureStates() removes the history entries that are after current index. Used in save, exportWithHistory, storeDiagramInLocalStorage, loadDiagram, loadDiagramFromString and commented out in resetDiagram. 

The function stepBack () undoes the last stored history log changes and it determines what should be looked for by reading the state change flags. Bound to ctrl+z. Used in document.addEventListener and toggleStepBack. 

The function stepForward() redoes the last stored history log changes and it determines what should be looked for by reading the state change flags. Bound to ctrl+y. Used in document.addEventListener and toggleStepForward. 

The function scrubHistory(endIndex) restores the states up to endIndex. Used in stepBack, replay, changeReplayState, toggleReplay, loadDiagram and loadDiagramFromString. 

The function restoreState(state) restores the given state. Used in functions replay, scrubhistory and stepforward. 

The function gotoInitialState() sets the state to its inital values. Used in scrubHistory. 

The function replay(cri = parseInt(document.getElementById("replay-range").value)) creates a timer and goes through all states grouped by time, starting with cri. Used in setReplayDelay and setReplayRunning(state) that also attaches replay to the Play button if state is false.