# Overview of Diagrams.js
The file manages user inputs and initializing different properties of the diagram in Diagram Dugga. 
The purpose of this file is to create a canvas where a user can create different types of diagrams, these being ER, IE, UML, State and Sequence. The program allows the user to intreact with it using the mouse and keyboard. With the keyboard the user can access shortcuts instead of accessing the toolbar via mouse. The mouse functionallity include clicking an element, clicking and dragging an element, etc. 

# The classes of Diagrams.js
### Point (As of April 2 2024)
The class Point is used as a parameter in the file. The class has a x and y-cordinate, by default set to 0. Point contains the function `add()`, this will add another instance of Point’s values to its own.

### StateChange (As of April 2 2024)
This class is used for whenever a state has been changed in the canvas, this could be when a element has been resized. It represents a change that is stored in the StateMachine. 

The class contains a static object called `ChangeTypes`, this variable lists all the different possible scenarios that a state can posses. This could be: `ELEMENT_CREATED` or `ELEMENT_MOVED_AND_RESIZED`. There can be several instances of ChangeType inside one StateChange. StateChange also contains the function `appendValuesFrom()`. The function be using the StateChange as a parameter, the function will copy all of the states and the flags will be merge into this one. It will not copy the id-key, since the key is blacklisted.

### StateChangeFactory (As of April 2 2024)
This class will create a new element-object, this will have return a StateChange with the appropriate values set for each types.


#### Methods
The method `ElementCreated()` takes unique values from the default and returns a new StateChange with the element ids and those values. The method `ElementDeleted()` will for every object in the array, get id and add it to the array ids. The method `ElementsMoved()` is a bit more complex, but the method will update the StateChange values with new the new x and y-coordinates. `ElementsResized()` changes the StateChange for all elements that were resized. `ElementsMovedAndResized()` will update the StateChange with the new width and height as well as the new x and y-position. `ElementAttributesChanged()` will use a list of changed objects and for attribut in it, it will add it to the values of a StateChange. For the method `LineAdded()`, it will get the keys and set the values for the line and return a new StateChange. `LinesRemoved()` will remove lines, and will return a new StateChange. The same can be said for `ElementsAndLinesDeleted`. For the method `ElementsAndLinesCreated()`, it will take all the elements and lines created as input, it will then filter out the unique keys from elements and lines respectively. The keys will be values that will be respectively pushed to a new StateChange with their ID and timestamp. 

### StateMachine (As of April 3 2024)
The StateMachine-class handles storage and usage history allowing undoing and redoing changes. 

The StateMachine class is designed to manage and manipulate the state of the diagram program. The StateMachine is capable of tracking changes to diagram elements and lines over time, allowing for operations such as undo, redo, and playback of changes. 

#### Methods
##### `save`
Accepts an array of StateChange objects and a ChangeType. It processes each StateChange, determining whether each change should be recorded as a new entry in the history log or if it should modify the last state (soft change).
The method implements logic to remove future states if the current index is not at the end of the history log, ensuring the integrity of the undo functionality.
It distinguishes between soft and hard changes based on the nature of the change and time constraints, updating the historyLog and currentHistoryIndex accordingly.

##### `removeFutureStates`
Removes any states that are "ahead" of the current history index, ensuring that when a new change is saved after undoing actions, the redone states are discarded.

##### `stepBack ` and `stepForward` 
These methods implement undo and redo functionalities, respectively, by adjusting the currentHistoryIndex and calling a method to restore the diagram state to that point in history. They handle edge cases, such as bounds checking.

##### `scrubHistory`
Resets the diagram to its initial state and then reapplies changes up to a specified index in the history log, effectively rebuilding the diagram to a past state.

##### `restoreState` 
Takes a StateChange object and applies its changes to the diagram. It can handle the addition of new elements or lines, deletion, and modification of existing ones based on the keys and values in the StateChange.

##### `gotoInitialState` 
Resets the diagram to the initial state that was stored upon the StateMachine's instantiation. This involves clearing current diagram data and lines, then re-adding the initial elements and lines.

##### `replay`
Plays back the history of changes from a specified starting point or from the beginning if no start point is provided. It uses a timer to apply each state change sequentially with a delay, visually simulating the changes over time on the diagram.
This StateMachine class is a comprehensive system for managing diagram states, providing robust functionality for undoing, redoing, and replaying state changes, which is crucial for interactive diagramming tools that require precise state management and the ability to inspect and revert changes dynamically.