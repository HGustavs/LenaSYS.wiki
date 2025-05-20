# Sequence-diagram Wiki
## Current Functionality

The Sequence Diagram Tool is a web-based application that allows users to create and edit sequence diagrams. The tool offers the following features:

* Adding and editing actors, objects and activation boxes
* Adding and editing actions (send/show data)
* Adding and editing loops and conditions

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
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/3b4ead66-6d82-4c6d-852a-55967f932627)
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/d74cac3f-3b01-4e7b-9214-570f9edd7d03)

Issue reference: #10229

Line function allows the user to add lines between different elements. The lines represents in the sequence diagram different messages between the lifelines. The lines need to be connected to elements and can't float freely. To place a line the user press on the line icon in the toolbar and clicks on the two elements the line should be attached too. 


The lines length, position and angle is decided by the connected elements. By clicking on a line the properties can be changed in the Options panel. Properties kinds can be: Normal, Double or Recursive and for label a button to add the text string "<<include>>" or a text field to add user input. Cardinalities have each side a text field for user inputs and dropdown menu with icons for each line pointer. Icons list: None, Arrow, Triangle, Black_Triangle, White_Diamond, Black_Diamond, 0-M, 0-1, 1, 1!, 1-M, M, Weak.    
 
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/57b45561-f0f7-4fdb-bdc4-c31dbe88c059)


### Message
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/334158b8-9ddd-436f-bdb6-8fad2da36291)

To represent a message the icon "Black_Triangle" can be used on the pointers of the line to show the direction of the message and also a label to show it's content. 

Issue reference: #13226

To represent a reply message the icon "Arrow" can be used. Note that the line can not be changed into dotted so this is the best possible way to represent a reply message.


![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/6f0e1145-95eb-40fe-81e3-87218157855a)


## Save/Load
### Save current diagram
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/24cbf801-8ba8-4366-843c-b6c006bf07f2)

To save a diagram the user clicks on "Save current diagram". In the table that appears a name is required in the text field and after "Save" button is clicked the diagram will be saved.

![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/923a1139-97ae-4d4a-a9e1-b3ea13c69443)

### Load diagram
![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/e5eedea8-03d2-4230-8ad0-93a80160b2fe)

To load a diagram the user click on "Load diagram". In the table that appears every row represent a diagram, the user can select a diagram by clicking on it or delete it by pressing the "Delete" button next to it.

![bild](https://github.com/HGustavs/LenaSYS/assets/128935884/50cf0f1f-c1a6-4046-a061-6ccbf0805c58)


## Current Functions (Duggasys/diagram.php)

* setElementPlacementType(type):

Sets the type of element from the toolbar to place. Type for sequence elements: 12 = Lifeline, 13 = Activation, 14 = Condition/loop.

* togglePlacementType(type, type):
  
Toggles and sets the element to be shown and available to be selected from the toolbar.

* setMouseMode(type):

Sets the element to the mouse and can be placed by left click on the application screen.