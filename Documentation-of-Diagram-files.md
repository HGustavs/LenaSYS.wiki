# Overview of Diagrams.php
Responsible for creating the user interface for the diagram in Diagram Dugga.
The desktop interface consists of a toolbar situated on the left side of the diagram with a range of clickable tools/buttons. The buttons all have unique icons and tool-tip descriptions, and when pressed the buttons will call specific functions located in **diagram.js** that influence the diagram in some way. 
This file is also in charge of creating a container where the elements get added to and drawn out on the screen. The elements are initialized in **diagram.js**.
There is also a options panel on the right side of the screen that similarly to the tollbar have buttons that are clickable.
Then there is the mobile interface with the same functionality as the desktop just at new locations. Diagram functions are in he bottom menu, while the side menu have the overreaching site functions such as login and load dugga.

# Overview of Diagrams.js
The file, diagram.js, and all other files in the "diagram"-folder manages user inputs and initializing different properties of the diagram in Diagram Dugga. 
The purpose of this file is to create a canvas where a user can create different types of diagrams, these being ER, IE, UML, State and Sequence. The program allows the user to intreact with it using the mouse and keyboard. With the keyboard the user can access shortcuts instead of accessing the toolbar via mouse. The mouse functionallity include clicking an element, clicking and dragging an element, etc. 

# The classes of Diagrams.js (As of April 22 2025)
### Element
The class Element handles all elements in the diagram, such as the type, size, position, color, and attributes and functions for UML, IE, and State entities. 

The class contains the function `FindElementById` that finds an element in the data array by using it's ID.
`GetElementSize` gets the dimensions (width and height) of a specific element. Similarily it also contains the function `GetElementPosition` which gets the element's position from the x and y coordinates. 

The function `GetFillColor` does precisely what it describes - it gets the color of the fill. The function `GetStrokeColor` gets the color of the stroke. 

The final function, `GetProperties` gets the attributes and functions for the UML, IE, and State entities. 

### Point 
The class Point is used as a parameter in the file. The class has a x and y-cordinate, by default set to 0. Point contains the function `add()`, this will add another instance of Point’s values to its own.

### Rect
The class Rect is used for generating the rectangles (entities) in the diagram and checking their position for any partial or full overlap - this is checked in the functions `partialOverlap` and `overlap`. 

### StateChange 
This class is used for whenever a state has been changed in the canvas, this could be when a element has been resized. It represents a change that is stored in the StateMachine. 

The class contains a static object called `ChangeTypes`, this variable lists all the different possible scenarios that a state can posses. This could be: `ELEMENT_CREATED` or `ELEMENT_MOVED_AND_RESIZED`. There can be several instances of ChangeType inside one StateChange. StateChange also contains the function `appendValuesFrom()`. The function be using the StateChange as a parameter, the function will copy all of the states and the flags will be merge into this one. It will not copy the id-key, since the key is blacklisted.

### StateChangeFactory 
This class will create a new element-object, this will have return a StateChange with the appropriate values set for each types.

#### Methods
The method `ElementCreated()` takes unique values from the default and returns a new StateChange with the element ids and those values. The method `ElementDeleted()` will for every object in the array, get id and add it to the array ids. The method `ElementsMoved()` is a bit more complex, but the method will update the StateChange values with new the new x and y-coordinates. `ElementsResized()` changes the StateChange for all elements that were resized. `ElementsMovedAndResized()` will update the StateChange with the new width and height as well as the new x and y-position. `ElementAttributesChanged()` will use a list of changed objects and for attribut in it, it will add it to the values of a StateChange. For the method `LineAdded()`, it will get the keys and set the values for the line and return a new StateChange. `LinesRemoved()` will remove lines, and will return a new StateChange. The same can be said for `ElementsAndLinesDeleted`. For the method `ElementsAndLinesCreated()`, it will take all the elements and lines created as input, it will then filter out the unique keys from elements and lines respectively. The keys will be values that will be respectively pushed to a new StateChange with their ID and timestamp. 

### StateMachine 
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

# Enums (As of April 22 2025)
### Keybinds
Self explanatory. Defines keyboard shortcuts for various actions within the system, such as stepping through the history (undo/redo), deleting elements, switching between different modes (like pointer or box selection), zooming in/out, toggling settings (grid, dark mode, etc.), and specific actions like creating different types of entities or relationships. 

### Mouse Modes
Enumerates the current input modes available to the user, such as selecting, box selection, placing elements, or creating edges, directly affecting how mouse inputs are interpreted by the program.

### Element Types
Lists all the different types of elements that can be created within the diagram, including entities, relations, attributes, and special types for different methodologies (ER, UML, IE, SD), as well as notes and sequence diagram elements. This enumeration is critical for the tool's ability to construct and differentiate between various diagram elements.

### Element Types Names
Similar to elementTypes, but uses string names instead of numeric IDs for each element type. This could be used for displaying names in the UI or for serialization purposes.

### Pointer States
Defines the different states the cursor can be in when interacting with elements in the diagram, such as clicking on different parts of elements (containers, nodes, lines, etc.).

### Message Types
Specifies categories for user feedback messages (error, warning, success), which can be used to display popup notifications or alerts to the user based on the outcome of their actions.

### Attribute, Entity, and Relation States
Describes available styles or states for attributes, entities, and relations, such as normal, weak, or primary for attributes, and similar for entities and relations. These states affect how elements are drawn and may also influence interaction logic.

### Entity, Relation, and Line Types
Outlines the different types of entities, relations, and lines that can exist within the diagram, again segmented by methodology (ER, UML, IE, SD). This includes the appearance and behavior of these elements and the options available for connecting elements with lines, including cardinality and special icons or markers to denote the nature of the relationship.

### Inheritance States
Defines states for representing inheritance in UML and IE methodologies, indicating whether inherited entities are disjoint or overlapping, which influences how inheritance relationships are visualized and interpreted.

### Line Kinds and Cardinality
Enumerates options for the appearance of lines (normal, double, dashed, recursive) and the cardinality markers that can be placed on lines (many, one), allowing for a detailed specification of relationships between entities.

### Line Icons
Provides options for icons that can be displayed at the end of lines in UML, IE, and SD diagrams, offering visual cues about the nature of the relationships (e.g., aggregation, composition, inheritance).

# Global Variables (As of April 22 2025)

### Data and HTML Building Variables
Variables for storing service data, constructing strings for HTML content, defining SVG definitions, and referencing the main diagram container.

### Interaction Variables
Variables like `deltaX`, `deltaY`, `startX`, `startY`, etc, are used to track mouse movements, starting positions, and dimensions during interactions like dragging or resizing elements. Meanwhile, `deleteBtnX`, `deleteBtnY`, `deleteBtnSize`, etc, are specifics for handling deletion actions and interface elements. The variables `hasRecursion`, `startNodeLeft`, `startNodeRight`, etc, flag conditions and states during interaction.

### Zoom Variables
The variables manage zoom functionality, with `desiredZoomfact`, `zoomfact`, `zoomOrigo`, `camera`, etc, controlling the zoom level, origin point for zooming, and the camera's position in the coordinate system. `zoomAllowed` is a control flag to manage zoom interactions, especially for touchpad use.

### Constants
Define fixed values used throughout the application, like `elementwidth`, `elementheight`, `textheight`,`colors`, `strokeColors`, etc, which determine the appearance of diagram elements and the UI.

### Diagram Element and Interaction Management
Arrays to store diagram elements (entities, relationships) and their labels. `context`, `previousContext`, `contextLine`, `previousContextLine`, etc, track the current and previous selections and interactions within the diagram.

### Input and Selection States
Variables like `ctrlPressed`, `altPressed`, `escPressed` indicate if certain control keys are pressed. `boxSelectionInUse`, `propFieldState`, etc, signal the use of specific interaction modes like box selection.

### Diagram Configuration and Settings
`diagramType` defines which types of diagrams are permitted. `settings` encompasses configurations for the ruler, grid, and miscellaneous settings including zoom behavior and replay functionality.

### Diagram Data Management 
The `data`, `lines`, `errorData`, etc, arrays manage the elements within the diagram, including tracking errors and specific attributes related to different types of diagram elements.

### Temporary and Utility Variables
`ghostElement`, `ghostLine` are placeholders for new elements or connections being added to the diagram. `preResizeHeight` and other similar variables are used for managing dynamic changes or interactions.

# Defaults (As of April 22 2025)

## Element Defaults
``EREntity, ERRelation, ERAttr, Ghost:`` These defaults are for Entity-Relationship (ER) diagram elements, including entities, relationships, attributes, and a placeholder (Ghost) for new elements during their placement phase. Each has properties like name, kind, fill, stroke, width, height, and specific to ER elements, a type and possibly state, attributes, functions, and canChangeTo which lists what other types it can morph into.

``UMLEntity, UMLRelation:`` Defaults for Unified Modeling Language (UML) elements, including classes and relationships such as inheritance. They include similar properties to ER elements but are tailored for UML diagrams, including attributes and functions for UMLEntity.

``IEEntity, IERelation:`` Defaults for Information Engineering (IE) elements, focusing on entities and their relationships. Similar to UML and ER defaults, but designed for IE diagrams with attributes and functions.

``SDEntity:`` Defaults for State Diagram (SD) elements, with properties to represent the state, including attributes and functions.

``UMLInitialState, UMLFinalState, UMLSuperState:`` Specialized defaults for UML state diagram elements, denoting initial and final states, as well as superstates, with specific dimensions and colors.

``sequenceActorAndObject, sequenceActivation, sequenceLoopOrAlt:`` Defaults for sequence diagram elements, including actors/objects, activations, and loops or alternatives, each with specific properties like actorOrObject for sequenceActorAndObject and alternatives, altOrLoop for sequenceLoopOrAlt.

`defaultLine`: Defines the default appearance and type of lines connecting elements within the diagram, with kind specifying the line's style.

# Init and Setup (As of April 22 2025)
### Initialization and Setup 
At the start, an event listener is added to the window object that triggers when the DOM (Document Object Model) is fully loaded. This listener hides a loading spinner and calls a series of functions to initialize the application, including fetching data and setting up the initial state of the diagram editor.

### Global Variables and State Machine
The code defines several global variables for managing diagram lines, attribute relations, and counters for various entities. It also initializes a state machine, which is essential for managing the state and interactions within the diagram editor. The state machine likely handles user inputs, diagram updates, and other dynamic aspects of the application.

### Data Initialization Function (getData) 
This function is responsible for setting up the diagram editor's environment. It includes fetching diagram data, adding event listeners for user interactions (like mouse down, mouse up, mouse move, and mouse wheel events), and initializing UI components such as toolbars, grid settings, rulers, and keyboard shortcuts. It appears to lay out the groundwork for user interaction with the diagramming tool.

### Diagram Type Visibility and Interaction Handling 
The latter part of the code defines functions that manage the visibility and interactivity of different diagram element placement buttons based on the diagram type (ER, UML, IE, SD, SE, NOTE). It uses conditional logic to show or hide certain UI elements (buttons for placing different kinds of diagram elements) depending on the type of diagram being edited. This setup allows for a dynamic interface that adjusts to the specific needs of the diagram type being worked on.

### Event Handlers for Diagram Element Placement
For each diagram type and its associated buttons, event handlers are assigned for mouse down actions to initiate the placement of diagram elements. This interactive functionality is key to enabling users to build diagrams by selecting and placing various types of elements onto the canvas.

# Events (As of April 22 2025)

## Window and Document Events 

### Keyboard Interactions
The code defines actions for when specific keys or combinations are pressed and released. These actions include toggling controls like zoom, grid snapping, and dark mode, selecting all elements, moving objects, changing the camera center, and more specialized functions like initiating element placement or triggering state changes.

### Window Resize 
Adjusts the diagram's layout and elements in response to window size changes to maintain the proper arrangement and visibility.

## Mouse Events

### General Mouse Interactions
Handles mouse down, up, and move events across the diagramming area. This includes initiating element dragging, selecting, resizing, placing new elements, and managing the selection box for group actions.

### Element and Line Interaction
Specialized handlers for interactions with diagram elements (entities, relationships, attributes, etc.) and lines, including clicking to select, double-clicking for properties, dragging to move or resize, and more.

### Zooming
Utilizes the mouse wheel for zooming in and out of the diagram view, providing a dynamic way to inspect details or get an overview.

## Diagram Interaction Logic

### Element Placement and Edge Creation
Supports placing new diagram elements (like entities, relationships, and notes) and creating edges (lines) between elements, including handling the temporary visual feedback (ghost elements and lines) for placement before confirmation.

### Selection and Manipulation
Allows for selecting one or multiple elements, moving them around, and dynamically updating properties like size and position based on user input.

### Visual Feedback and Utilities
Provides visual cues for various actions, like changing cursor styles, displaying selection boxes, and updating toolbars based on the context of the interaction.

## State Management and Utility Functions

### State Changes and History
Manages changes in the diagram's state, such as element placement or property updates, enabling undo/redo functionality through a history mechanism.

### Utility Functions
Includes various utilities for calculating positions, determining selection, and handling complex interactions like label placement and line detection for interactions.

# Element Manipulation (As of April 22 2025)

## ID Generation and Utility Functions
### ID Generation
Generates unique hexadecimal IDs for new diagram elements or lines to ensure they can be individually referenced and managed.

### Finding Indexes
Searches for and returns the index of a given element or line in the data arrays based on its ID.

## Element and Line Manipulation
### Adding Elements/Lines 
Functions for adding new diagram elements or lines to the respective data arrays, with optional state machine logging for undo/redo functionality.

### Removing Elements/Lines 
Functions for removing specified elements or lines from the diagram, including handling related elements (like lines connected to a deleted element), with state machine integration.

### Copy/Paste
Enables copying a selection of elements and lines and pasting them into the diagram, including handling the repositioning of pasted components relative to the current mouse position.

## Interaction Feedback
### Ghost Elements and Lines
Utilizes "ghost" elements and lines for visual feedback during the creation or connection process, providing users with a preview of where the new element or line will be placed.

## Element and Line Properties
### Changing Properties
Functions to apply changes to the properties of selected elements or lines, including updating types, names, attributes, and more, based on user input from options or properties panels.

### Update Selection
Manages the current selection context, allowing users to select or deselect elements and lines through interactions like mouse clicks or keyboard commands.

### Select All
A utility function to select all elements and lines in the diagram, facilitating bulk actions.

## Utility and Cleanup
### Clear Functions
Functions to clear the selection context or "ghost" previews, resetting the interaction state to a default without any selection or pending creation actions.

# Helper Functions
| Category                           | Function                         | What it does                                                                                                                                                                                                                                        |
|------------------------------------|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Coordinate Conversion              | `screenToDiagramCoordinates`     | Converts screen pixel coordinates to diagram-specific coordinates, accommodating for the current zoom level and scroll position. This is crucial for accurately placing and interacting with diagram elements based on mouse input.                |
| Enum and Type Checks               | `enumContainsPropertyValue`      | Checks if a given value exists within an enumeration, allowing for type-safe operations and checks within the tool.                                                                                                                                |
| Geometric Calculations             | `getPoint`                       | Constructs a point object from x and y coordinates, useful for various geometric calculations.                                                                                                                                                     |
| Geometric Calculations             | `getRectFromPoints`              | Generates a rectangle object given the top-left and bottom-right points.                                                                                                                                                                            |
| Geometric Calculations             | `getRectFromElement`             | Creates a rectangle from a diagram element, taking into account the element's position and dimensions.                                                                                                                                              |
| Geometric Calculations             | `rectsIntersect`                 | Determines if two rectangles intersect, a common operation for detecting collisions and overlaps in the diagram space.                                                                                                                             |
| Diagram Element and Line Interactions | `setPos`                       | Moves a set of objects by a specified distance, updating their positions in the diagram. This function can respect grid snapping settings and checks for potential overlaps to prevent elements from being placed too closely together.           |
| Diagram Element and Line Interactions | `isKeybindValid`              | Checks if a key event matches a specific keybinding, taking into account modifiers like Ctrl or Alt. This is used for handling keyboard shortcuts.                                                                                                 |
| Diagram Element and Line Interactions | `findUMLEntityFromLine , findUMLInheritanceFromLine, findEntityFromLine, findAttributeFromLine`  | These functions search for specific types of entities or attributes connected by a line, facilitating operations like identifying relationships in entity-relationship diagrams or inheritance in UML class diagrams.                                                                                                              |
| File Handling                      | `getExtension`                   | Extracts the file extension from a filename string, useful for handling file uploads or downloads within the application.                                                                                                                          |
| Collision and Overlap Detection    | `entityIsOverlapping`            | Checks if placing an entity at a given position would result in overlapping with any existing diagram elements. This is critical for ensuring that diagram elements don’t visually intersect in an unintended manner.                                   |


# Mouse Mode Functions (As of April 22 2025)
| Category                   | Function                                                              | What it does                                                                                                                       |
|----------------------------|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Mouse Mode Management      | `setMouseMode`                                                        | Switches the current mouse mode to one of the predefined modes, such as pointer, element placement, edge creation, or box selection, allowing for different interactions with the diagram based on the selected mode. |
| Mouse Mode Management      | `setContainerStyles`                                                  | Adjusts the cursor style on the diagram canvas to reflect the current mouse mode, providing visual feedback to the user about the available interaction. |
| Mouse Mode Management      | `onMouseModeEnabled`, `onMouseModeDisabled`                           | These functions handle the setup and teardown actions when switching between mouse modes, ensuring the interface reflects the current state accurately. This includes activating or deactivating visual cues like ghost elements or selection boxes. |
| Box Selection              | `boxSelect_Start`, `boxSelect_Update`, `boxSelect_End`               | Control the lifecycle of a box selection operation, from initiation, dynamic resizing based on mouse movement, to completion. These functions manage the selection of elements and connections within the defined box area. |
| Box Selection              | `boxSelect_Draw`                                                      | Renders the visual representation of the selection box on the diagram canvas, updating its size and position in real-time as the user drags the mouse. |
| Box Selection              | `getElementsInsideCoordinateBox`, `getLinesInsideCoordinateBox`       | Determine which diagram elements and lines are contained within the selection box, marking them as selected.                          |
| Box Selection              | `lineIsInsideRect`, `intersectsBox`                                   | Provide geometric calculations to support selection logic, determining whether lines fall entirely within the selection box or intersect its boundaries. |
| Utility Functions          | `calculateDeltaExceeded`                                              | Checks if the mouse has moved beyond a certain threshold from its original position, used to differentiate between a click and a drag operation. |
| Utility Functions          | `intersectsLine`                                                      | Determines if two line segments intersect, a utility function that can support various geometric calculations in the tool.          |


# GUI (As of April 22 2025)
| Category                               | Function                                                              | What it does                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------|-----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| State Diagram Information Generation   | `generateStateDiagramInfo`                                            | Analyzes the diagram's state elements, such as initial, final, super states, and connections, to generate a textual representation of the state diagram.                                                                                                                                                                                                                 |
| Diagram Interaction Controls           | `toggleDiagramDropdown`, `toggleStepForward`, `toggleStepBack`, `toggleEntityLocked`, `toggleGrid`, `toggleDarkmode`, `toggleReplay` | Functions like toggleDiagramDropdown, toggleStepForward, toggleStepBack, toggleEntityLocked, toggleGrid, toggleDarkmode, and toggleReplay provide the user with the ability to modify the viewing and interaction modes of the diagram. This includes toggling between different diagram types, stepping through undo/redo history, locking entities to prevent movement, switching grid visibility, toggling dark mode, and enabling a replay mode that shows the history of diagram changes. |
| ER Table Generation                    | `generateErTableString`                                               | Compiles an ER table from the entities, attributes, and relations defined in an ER diagram. This function categorizes elements as either strong or weak entities, identifies relationships, and formats the information into a string that represents the ER table.                                                                                                      |
| Diagram Configuration and Aesthetics   | `toggleA4Template`, `toggleErrorCheck`, `toggleSnapToGrid`             | Functions such as toggleA4Template, toggleErrorCheck, and toggleSnapToGrid allow users to adjust the layout and settings of the diagram. These include toggling an A4 paper template overlay, enabling/disabling error checking, and toggling snap-to-grid functionality.                                                                                                  |
| Utility Functions                      | `formatERStrongEntities`, `formatERWeakEntities`                       | Utility functions like formatERStrongEntities and formatERWeakEntities help in organizing the data from the ER diagram into a structured format for further processing or display. Event listeners and conditional checks are used extensively to respond to user actions and adjust the tool's settings or display messages accordingly.                              |
| Interactive Diagram Editing Tools      | `toggleRuler`                                                         | Toggles the visibility and position of a ruler overlay within the diagram editor. It visually indicates whether the ruler is active by changing the toggle button's color and style.                                                                                                                                                                                    |
| Element Placement and Interaction      | `setElementPlacementType`                                             | Sets the type of diagram element to be placed next, allowing for dynamic switching between different kinds of diagrammatic representations (e.g., entities, relationships).                                                                                                                                                                                             |
| Element Placement and Interaction      | `holdPlacementButtonDown`, `holdPlacementButtonUp`                     | These functions work together to detect a prolonged mouse button press on an element placement button, triggering the display of a sub-toolbar for more detailed element type selections.                                                                                                                                                                              |
| Element Placement and Interaction      | `togglePlacementTypeBox`                                              | Toggles the visibility of a sub-toolbar containing different diagram element types, enhancing the user interface by providing more granular control over element selection.                                                                                                                                                                                            |
| Zooming and Viewing Adjustments        | `zoomin`, `zoomout`                                                   | Control the zoom level of the diagram view, optionally centering the zoom on the cursor's position to facilitate detailed editing.                                                                                                                                                                                                                                     |
| Zooming and Viewing Adjustments        | `zoomreset`                                                           | Resets the zoom level to default, providing a quick way for users to return to a standard view of their diagram.                                                                                                                                                                                                                                                     |
| Zooming and Viewing Adjustments        | `zoomCenter`                                                          | Zooms the view to a specific diagram center, adjusting the view to focus on a particular area of interest.                                                                                                                                                                                                                                                            |
| User Interface Updates and Property Editing | `generateContextProperties`                                       | Dynamically generates a properties panel based on the current selection within the diagram, allowing for real-time editing of element attributes.                                                                                                                                                                                                                       |
| User Interface Updates and Property Editing | `toggleOptionsPane`                                               | Manages the visibility of an options pane, enabling users to show or hide additional tools and settings.                                                                                                                                                                                                                                                               |
| Diagram Interaction Feedback           | `displayMessage`                                                      | Shows temporary, auto-dismissing messages to the user, providing feedback or alerts within the diagram editor.                                                                                                                                                                                                                                                         |
| Color Selection and Customization      | `toggleColorMenu`, `setElementColors`                                  | These functions enable users to change the color of diagram elements, offering a color selection menu for customization.                                                                                                                                                                                                                                              |
| Diagram Grid and Paper Size Management | `updateGridSize`, `updateA4Size`                                       | Adjust the visual representation of the diagram's grid and the A4 paper outline in response to zoom level changes, maintaining a consistent and accurate workspace.                                                                                                                                                                                                    |
| Utility and Miscellaneous              | `multipleColorsTest`                                                  | Checks for color consistency among selected elements, providing feedback when multiple colors are present, thus enhancing the user's awareness of selection diversity.                                                                                                                                                                                                   |


# Element Calculations (As of April 22 2025)
| Category                                | Function                    | What it does                                                                                                                                                                                                                                                 |
|-----------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sorting and Line Intersection           | `sortvectors`               | Sorts lines connected to an element by calculating their positions relative to other lines, ensuring a clean arrangement without overlaps. It helps maintain diagram clarity by organizing lines around elements based on their orientation and positional logic. |
| Sorting and Line Intersection           | `linetest`                  | Determines if two lines intersect within their lengths, critical for preventing visual clutter from overlapping lines. This function aids in maintaining clear connections and interactions within the diagram by ensuring lines intersect only at intended points. |
| Line Management                         | `clearLinesForElement`      | Resets connections for a specific element, clearing existing line associations. This is useful for updating an element's connections, allowing for a fresh start before re-establishing new line relationships.                                                |
| Line Management                         | `determineLine`             | Analyzes a line's directional orientation and its connection points between two elements. It identifies spatial relationships and ensures lines are drawn correctly, reflecting their intended directional flow.                                               |
| Line Management                         | `sortElementAssociations`   | Organizes connected lines on each side of an element, applying positional logic to maintain order and readability, especially critical when multiple lines converge on a single element.                                                                      |
| Line Addition and Proximity Evaluation  | `addLine`                   | Facilitates the creation of a new line between two elements, enforcing connection rules to ensure logical and allowed interactions. This function is central to diagram construction, allowing for the definition of relationships between elements.      |
| Line Addition and Proximity Evaluation  | `isClose`                   | Evaluates if two elements are "close" based on a predefined proximity value, influencing line drawing and element interaction. Proximity considerations can affect auto-connecting elements and the choice between curved and straight lines.              |
| Line Preprocessing                      | `preProcessLine`            | Performs final adjustments to a line's properties before its addition to the diagram. This preprocessing step enables the application of custom rules or properties, such as adjusting line types or setting end icons based on the connected elements or their spatial relation. |


# Drawing Functions (As of April 22 2025)
## ``drawLine``

| Category                               | Function                             | What it does                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Handling Different Line Styles         | `lineTypes`                          | Depending on the diagram and the relationship it represents, lines might need to be solid, dashed, or double. For example, dashed lines could represent optional relationships in ER diagrams, while double lines may indicate a stronger or different type of connection.                                                                                             |
| Handling Different Line Styles         | `adjustForTheme`                     | The color of the lines may change based on the user's theme preference (dark or light mode), ensuring readability and visual comfort. This dynamic adjustment is crucial for supporting users' diverse working environments.                                                                                                                                             |
| Visual Indicators for Diagram Semantics | `directionalityAndRelationshipTypes` | Many diagrams convey directionality (e.g., inheritance in UML) or specific types of relationships (e.g., aggregation, composition) through arrowheads or other end markers. The function must calculate the correct placement and orientation for these indicators.                                                                                                     |
| Visual Indicators for Diagram Semantics | `cardinalityAndLabels`               | In diagrams like ER or UML, understanding the nature of relationships is vital. The function supports rendering text labels or symbols near the lines to indicate cardinality (e.g., one-to-many) and other annotations provided by the user.                                                                                                                           |
| Special Rendering Cases                | `recursiveRelationships`             | When an entity or class is related to itself, special handling is needed to make these relationships clear without cluttering the diagram. The function might draw looped lines with adequate spacing and direction to indicate recursion.                                                                                                                             |
| Special Rendering Cases                | `connectionPoints`                   | Determining where a line should connect to an entity or class requires careful calculation. Instead of simply connecting to center points, the function may need to consider the shape and boundaries of the elements, as well as the best entry point for clarity.                                                                                                    |
| Dynamic Adjustments and User Interaction | `ghostLines`                        | When users are in the process of creating or editing lines, a "ghost" version of the line (often semi-transparent or in a different style) might be shown as a preview before the final placement. This requires the function to dynamically adjust based on user actions.                                                                                              |
| Dynamic Adjustments and User Interaction | `zoomAndScaling`                    | As users zoom in or out of the diagram, the visual representation of lines (including their width, markers, and labels) needs to scale appropriately to maintain readability and accuracy.                                                                                                                                                                               |

## Element Management and Arrow Calculations
| Category                                               | Function                | What it does                                                                                                                                                                                                                                                                                                                                                          |
|--------------------------------------------------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Arrow Base Calculation                                 | `calculateArrowBase`    | Calculates the coordinates of the base of an arrow by determining its position on a line segment. It uses the distance (size) from the target (to) point towards the source (from) point to establish where the base of the arrow should be placed, ensuring that the arrow is perfectly aligned with the line connecting two elements. |
| Arrow Rotation for Corners                             | `rotateArrowPoint`      | Adjusts the corner points of an arrow by rotating them around the base point (base). Depending on whether the rotation is clockwise or counter-clockwise, it alters the coordinates appropriately. This function is essential for defining the shape of the arrow, making sure that its corners are symmetric and correctly oriented relative to the base. |
| Diagram Redrawing                                      | `redrawArrows`          | Clears and redraws all arrows on the diagram. It removes outdated connections and applies new calculations to ensure that each arrow accurately represents the current state of the diagram. This is crucial for maintaining an updated and visually coherent representation of all directional relationships.                      |
| Node Management                                        | `addNodes`              | Adds interactive nodes to an element, allowing for resizing and manipulation of the element's shape directly through the interface. Provides dynamic adjustments to element sizes based on user requirements.                                                                                                                                                               |
| Node Management                                        | `removeNodes`           | Removes all node elements (with class `node`).                                                                                                                                                                                                                                                                                                                          |
| Ruler Drawing                                          | `drawRulerBars`         | Generates and updates ruler bars based on the diagram's current zoom level and window size. This function provides a visual measurement tool that helps users gauge distances and align elements more precisely within the diagram.                                                                                                                                        |
| Element Rendering and Dynamic Interface Interactions   | `drawElement`           | Constructs and returns a string representation of HTML and SVG elements tailored for rendering within a graphical interface. It adjusts element attributes such as dimensions, visibility, and interactivity based on the element's properties and state (e.g., ghosted for semi-transparent elements).<br>- Dynamically calculates dimensions based on zoom factors.<br>- Adjusts text visibility against element backgrounds.<br>- Applies conditional formatting based on the element's type and state (e.g., weak or overlapping relationships).<br>- Integrates with a broader system capable of detecting errors, managing interactive sessions, and updating visual representations in response to user interactions or system changes. |
| Element Rendering and Dynamic Interface Interactions   | `updatepos`             | Handles the dynamic updates of element positions based on mouse movements. It redraws arrows, selection boxes, and manages node updates and overlays, facilitating real-time interaction and visual feedback within the graphical user interface.                                                                                                                           |
| Check for errors                                       | `checkLineErrors`       | Verifies the integrity of lines, particularly focusing on the cardinality rules in ER diagrams. It ensures that relationships between entities and relations adhere to the defined cardinalities, flagging any discrepancies as errors.                                                                                                                                     |
| Check for errors                                       | `checkEREntityErrors`   | Conducts a thorough error check on ER entities. It checks for naming conflicts, inappropriate connections (such as entities directly connected to other entities without a relation), and verifies attribute connections. It also handles specific validations for weak entities, ensuring they have the correct keys and relationships defined.                     |
| Check for errors                                       | `checkERRelationErrors` | Focuses on relations within an ER diagram. It checks for issues such as relations connected directly to other relations without entities in between, attributes incorrectly shared across relations, and ensures that each relation is appropriately configured according to the diagram's rules.                                                                            |
| Check for errors                                       | `checkElementError`     | Checks for errors in the specified element based on its type (ER Entity, ER Relation, ER Attribute).                                                                                                                                                                                                                                                                   |
| Check for errors                                       | `errorReset`            | Resets the stroke color of all elements to a default value.                                                                                                                                                                                                                                                                                                             |
| Label and Styling Management                           | `updateLabelPos`        | Updates the position of a label based on new X and Y coordinates, considering constraints such as element boundaries.                                                                                                                                                                                                                                                    |
| Label and Styling Management                           | `calculateProcentualDistance` | Calculates the proportional distance from the label to the center point of its line.                                                                                                                                                                                                                                                                  |
| Label and Styling Management                           | `calculateLabelDisplacement`  | Calculates how much and in which direction a label should be displaced based on its orientation and position relative to its line.                                                                                                                                                                                                                                       |
| Label and Styling Management                           | `displaceFromLine`      | Adjusts the label's position to ensure it's correctly placed relative to the line it's associated with, based on the new coordinates.                                                                                                                                                                                                                                    |
| Label and Styling Management                           | `drawSelectionBox`      | Draws a selection box around selected elements, based on their coordinates.                                                                                                                                                                                                                                                                                             |
| Label and Styling Management                           | `updateCSSForAllElements` | Updates CSS properties for all elements to reflect changes in position, scale, or selection state.                                                                                                                                                                                                                                                                            |
| Label and Styling Management                           | `toggleBorderOfElements`| Toggles the border color of elements based on the current theme, ensuring visual consistency across different themes.                                                                                                                                                                                                                                                   |
| Sequence Diagram Manipulation                          | `toggleActorOrbject`    | Toggles selected sequence diagram elements between actor and object types.                                                                                                                                                                                                                                                                                             |
| Sequence Diagram Manipulation                          | `setSequenceAlternatives`| Sets the alternatives for a sequence in a diagram based on user input.                                                                                                                                                                                                                                                                                                  |
| Theme and Display Control                              | `isDarkTheme`           | Checks if the current theme is a dark theme, based on CSS file reference in localStorage.                                                                                                                                                                                                                                                                               |
| Theme and Display Control                              | `showdata`              | Redraws all elements and lines in the diagram, updating the display to reflect any changes.                                                                                                                                                                                                                                                                             |
| Container Management                                   | `updateContainerBounds` | Updates the size variables of the container element based on its current boundary dimensions.                                                                                                                                                                                                                                                                           |

# Camera Functions (As of April 22 2025)
| Function       | Signature | What it does                                                                                                                                                                                                                           |
|----------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `centerCamera` |           | Centers the camera or view based on the collective center of all elements within the data set, adjusting zoom and positioning to ensure all elements are visible.<br>- If there are no elements to center the camera around, it does nothing.<br>- Resets the zoom factor to 1 before recalculating.<br>- Calculates bounds by finding the min/max x and y coordinates.<br>- Adjusts `scrollX` and `scrollY` to center on the average point.<br>- Updates grid positions, ruler bars, and A4 paper simulation. |

# Camera Functions (As of April 22 2025)
| Function       | What it does                                                                                                                                                                                                                           |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `centerCamera` | Centers the camera or view based on the collective center of all elements within the data set, adjusting zoom and positioning to ensure all elements are visible.<br>- If there are no elements to center the camera around, it does nothing.<br>- Resets the zoom factor to 1 before recalculating.<br>- Calculates bounds by finding the min/max x and y coordinates.<br>- Adjusts `scrollX` and `scrollY` to center on the average point.<br>- Updates grid positions, ruler bars, and A4 paper simulation. |

# Load and Exports (As of April 22 2025)

## Download and Export Functions
| Function                     | What it does                                                                                                                                                                                                                                            |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `downloadFile`               | Creates a downloadable file from a JSON string and triggers a download.<br>- Creates an anchor-element, sets its attributes for downloading the specified content, and triggers a click event programmatically to start the download.<br>- Cleans up by removing the element.                                              |
| `exportWithHistory`          | Prepares and downloads the current state of the diagram including its history.<br>- Cleans up any future states from the history log.<br>- Compiles the history and initial state into an object.<br>- Triggers a file download using `downloadFile`.                                                                 |
| `storeDiagramInLocalStorage` | Saves the current diagram state to the browser’s localStorage.<br>- If there’s current history, removes future states.<br>- Compiles the data into an object.<br>- Stores or updates it under the specified key in localStorage.                                                                                     |
| `exportWithoutHistory`       | Prepares and downloads the current diagram data without including the history.<br>- Constructs a new object with filtered data and line elements, excluding unnecessary properties.<br>- Triggers a file download.                                                                                                  |

## Modal Handling Functions
| Function     | What it does                                                                                                                                                                                                                      |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `showModal`  | Displays a modal for loading saved diagrams from localStorage. It dynamically populates buttons for each saved diagram allowing users to load or delete them.<br>- Retrieves the list of saved diagrams from localStorage.<br>- For each diagram, creates a button to load the diagram and, if applicable, a delete button.<br>- Displays the number of available diagrams. |
| `closeModal` | Closes the modal window and overlays used for loading diagrams.                                                                                                                                                                                                                                   |

## Loading and Save Functions
| Function                              | What it does                                                                                                                                                                                                                                                   |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `loadMockupDiagram`                   | Loads a diagram from a specified path. Fetches the diagram data from the specified path using fetch, then loads it into the application using loadDiagram.                                                                                                       |
| `getFileContent`                      | Reads the content of a file. Uses a FileReader to asynchronously read the text content of the file.                                                                                                                                                            |
| `loadDiagram`                         | Loads diagram data from a file or object. Depending on the input, it processes either uploaded file data or directly assigned JSON data, updates the application state accordingly, and optionally displays messages based on the outcome.                         |
| `showModal`                           | Displays a modal for loading saved diagrams from localStorage. It dynamically populates buttons for each saved diagram allowing users to load or delete them.<br>- Retrieves the list of saved diagrams from localStorage.<br>- For each diagram, creates a button to load the diagram and, if applicable, a delete button.<br>- Displays the number of available diagrams. |
| `closeModal`                          | Closes the modal window and overlays used for loading diagrams.                                                                                                                                                                                                |
| `loadDiagramFromLocalStorage`         | Loads a specific diagram identified by its key from localStorage and displays it in the application.                                                                                                                                                           |
| `saveDiagramBeforeUnload`             | Attaches an event listener to the window that triggers the storeDiagramInLocalStorage function for the 'AutoSave' key when the user attempts to navigate away or close the page.                                                                              |
| `quickSaveDiagram`                    | Automatically saves to the latest file opened or prompts savesavePopup if no file is selected.                                                                                                                                                                 |
| `disableIfDataEmpty`                  | Disables certain UI elements if there is no data available to save, indicated by checking the stateMachine.currentHistoryIndex and the data length.                                                                                                          |
| `showSavePopout` and `hideSavePopout` | Shows or hides a popout dialogue that allows users to enter a filename under which to save the current diagram state in localStorage.                                                                                                                            |
| `showOverridePopout` and `closeOverridePopout` | Manages visibility of a popout that appears when a user tries to save a diagram under a filename that already exists, offering a choice to override.                                                                                                            |
| `loadConfirmPopup`                    | Reusable function that displays a yes/no popup. Returns a boolean promise if dependent on the answer. Takes variables for header text and message text to be used in the popup.                                                                               |
| `getCurrentFileName` and `saveDiagramAs` | Functions for handling custom file naming and saving mechanisms. Checks if the entered filename exists and handles the decision to overwrite or save under a new name.                                                                                           |
| `loadDiagramFromString`               | Loads diagram data from a string representation (typically when retrieved from localStorage). Handles both cases where the data includes a history log and where it's a simple snapshot of the diagram state.                                                    |
| `removeLocalDiagram`                  | Removes a diagram from localStorage, except for 'AutoSave', providing feedback if an attempt is made to delete the 'AutoSave'.                                                                                                                                 |
| `resetDiagramAlert`                   | Gives a warning and a choice to the user before reseting the diagram to the default state.                                                                                                                                                                     |

# diagram_IOHandler suit
### diagram_IOHandler.php
UI for creating and finding, folders to save diagrams in.
The folders only go 2 layers deep.
The program gives the user options to create a mainfolder to hold subfolders in which each subfolder holds a diagram.
When creatin a subfolder you get the option to choose persmissions.
The folders and subfolders gets put in a mainfolder called "Save"

Requesting a diagram folder will send a request to diagram.php 
of which folder in the repository 'save' on the server to load.

### diagram_IOHandler.php notes:
    - Diagram files does not save or load on the subfolder.
    - Choosing permission does nothing to permissions.
    - 'Upload Canvas' and 'Example canvas' options does not seem to do anything.

## diagram_IOHandler.js

Handles the Save, Download and export functinality of the graph created in Diagram Dugga

