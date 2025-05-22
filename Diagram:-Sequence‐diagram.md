# Sequence-diagram Wiki
## Current Functionality

The Sequence Diagram Tool is a web-based application that allows users to create and edit sequence diagrams. The tool offers the following features:

* Adding and editing actors, objects and activation boxes
* Adding and editing actions (send/show data)
* Adding and editing loops and conditions
* Key Binding: 7

_The main page with a sequence diagram made in the application:_
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/efa19d98-6e0b-48ac-95be-8bc53a9d3a90)

# Toolbar for diagram

Documentation: #14243

## Modes:

### Sequence Lifeline (Actor)
<img width="145" alt="toolbar" src="https://github.com/user-attachments/assets/e8127edd-f951-4ad4-8369-e45a17a71204" />

Issue references: #13599 #13773

The Sequence Lifeline (Actor) function allows the user to add a Lifeline Actor to the diagram. Sequence Lifeline (Actor) is set as a default option in the Sequence Toolbar but can also be selected by hovering over the icon and selecting it from the panel that appears.

While in pointer mode, click on a Sequence Lifeline (Actor) to change its properties in the Options Panel that is positioned at the right side of the screen. Here you can change the name and color of the element. Alterations can be saved either by clicking the Properties’ save button or by pressing enter. Bring to Front/Back allows for the element to be pushed in front of or behind other elements on the diagram grid. A Sequence Lifeline (Actor) can also be locked/unlocked to prevent any further relocation of the element.


![image](https://github.com/user-attachments/assets/71a062df-5e69-4f54-94b7-e214d0eb0ad2)

### Sequence Lifeline (Object)
<img width="144" alt="toolbar2" src="https://github.com/user-attachments/assets/1d5cd88a-7702-4814-822f-140dd42b8d10" />

The Sequence Lifeline (Object) function allows the user to add a Lifeline Object to the diagram. Sequence Lifeline (Object) can be selected by hovering over the Sequence Toolbar icon and selecting it from the panel that appears.

While in pointer mode, click on a Sequence Lifeline (Object) to change its properties in the Options Panel that is positioned at the right side of the screen. Here you can change the name and color of the element. Alterations can be saved either by clicking the Properties’ save button or by pressing enter. Bring to Front/Back allows for the element to be pushed in front of or behind other elements on the diagram grid. A Sequence Lifeline (Object) can also be locked/unlocked to prevent any further relocation of the element.

![image](https://github.com/user-attachments/assets/b20a0338-e4f2-4797-b8ed-47621970d91b)

### Sequence Activation
<img width="144" alt="toolbar3" src="https://github.com/user-attachments/assets/eee14427-ce4b-4f94-8104-6a67992674ba" />

Issue references: #13604 #13824

The Sequence Activation function allows the user to add activation boxes to the diagram. The boxes make it possible to draw lines sending messages between the Sequence Lifelines. Sequence Activation is not set to default but can be selected by hovering over the Sequence Toolbar icon and selecting it from the panel that appears.


By clicking the Activation element you get the ability to change the size of the Activation box. When targeted the Options Panel permits change to the property's color, to change its layer to front or back, to lock/unlock its placement and to save these changes.

![image](https://github.com/user-attachments/assets/955a267e-a4f6-4705-8bbc-d96fe319da81)


### Sequence Condition
<img width="143" alt="toolbar4" src="https://github.com/user-attachments/assets/b0ffed47-94b8-4cac-976f-cddab4067843" />

Issue references: #13914

The Sequence Condition function allows the user to add condition boxes to the diagram. The boxes represent conditions for when specific actions should take place. A Sequence Condition can be a loop or have multiple if/else-conditions. Sequence Condition is not set to default but can be selected by hovering over the Sequence Toolbar icon and selecting it from the panel that appears.

The size of the Sequence Condition can be changed by clicking on the element and pull and drag the different sides. Its properties can also be changed. Type (loop, alt) changes depending on how many alternatives the user inputs. Color can be changed and also the element can be saved or brought to front/back and locked/unlocked. If only one alternative/condition is written the Condition box becomes a Loop.  

![image](https://github.com/user-attachments/assets/786cfad4-5890-42d5-8ad7-d4e6eefd6fb2)

If two or more alternatives/conditions are written the Condition box becomes an Alt with multiple different branches that can change what actions will take place in the diagram.

![image](https://github.com/user-attachments/assets/ccc34f27-1fc4-4186-91c3-19bc179e42cd)

### Line
![image](https://github.com/user-attachments/assets/5bd1ee7f-e38a-4964-889c-71732bd9a8a1)

Issue reference: #10229

The Line function allows the user to add lines between different elements. Within the Sequence Diagram the Lines represent different messages being sent between the Lifelines. The Lines need to be connected to Activation elements and can't float freely. To place a line the user presses on the Line icon in the Toolbar and clicks on the two elements the line should be attached to. 

The line's length, position and angle is decided by the connected elements. By clicking on a line the properties can be changed in the Options Panel. Properties' kind can be either Normal or Dashed and a label can be added to the Line. The only icons allowed for a Sequence Diagram Line are the Arrow and the Black Triangle. If the user clicks an Activation element to draw a Line and then re-clicks that same element the Line will automatically become recursive with an added Black Triangle.
 
![image](https://github.com/user-attachments/assets/3543afe5-1524-49e6-bcc1-d21d4ef58eb5)

### Message
![image](https://github.com/user-attachments/assets/a661bb93-38f7-4894-a53b-877862022f71)

To represent a message the icon "ARROW" can be used on the pointers of the line to show the direction of the message and also a label to show its content. 

Issue reference: #13226

To represent a reply message the icon "ARROW" can be used together with a dashed line. Note that "ARROW" is currently the only icon available for Sequence Diagrams, even though a more chevron-like version should be implemented in the future to better suit the standard for Sequence reply messages.

![image](https://github.com/user-attachments/assets/a8827edf-ad72-4722-a95a-77f91527f4b7)

## Save/Load
### Save current diagram
![image](https://github.com/user-attachments/assets/0d25598a-7ad3-4ef1-be7b-ea2c33f71e67)

To save a diagram the user can either click on "Save" or "Save As" in the Tool Bar - or alternatively use the key binding: "ctrl + s". In the table that appears a name is required in the text field and after the "Save" button is clicked the diagram will be saved. When the user has a saved file to work in "Save" or "ctrl + s" function as a quick save to that particular file. Meanwhile, utilizing "Save As" would instead allow the user to rename the file or pick a new file name to create a duplicate file with another name.

![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/923a1139-97ae-4d4a-a9e1-b3ea13c69443)

### Load diagram
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/e5eedea8-03d2-4230-8ad0-93a80160b2fe)

To load a diagram the user clicks on the "Load" icon in the Tool Bar. In the table that appears every row represents a diagram, the user can select a diagram by clicking on it or delete it by pressing the "Delete" button next to it. The loadable "latestChange" file is automatically added as soon as the user makes a change to the diagram and functions as a kind of quick save to make sure no changes are permanently lost. This "latestChange" file is continually updated by itself as the user makes alterations to the diagram.

![image](https://github.com/user-attachments/assets/3ed8e427-2689-4b4b-849e-3842de50cd38)

## Current Functions (Duggasys/diagram.php)

* `setElementPlacementType(type)`: <br>

Toggles the visibility of specific Sequence Diagram element types within the placement tool.

* `togglePlacementType(parentType, childType)`: <br>
  
Toggles the visibility of the specific Sequence Diagram element type selection box within the placement tool.

* `setMouseMode(type)`: <br>

Sets the element to the mouse and can be placed by left-clicking on the application screen.