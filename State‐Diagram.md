# State-chart Diagram wiki

## Current Functionality

The State-diagram tool is a web based tool giving users the ability to create and edit state chart diagrams. This wiki is made with the intent to clarify and give a general outlook of the state-chart diagram functions of the DuggaSys diagram tool. The diagram tool offers the following features used for creating State-chart diagrams:

* Adding and editing states
* Adding and editing initial/start nodes, final/end nodes and super state
* Adding and editing transition between states
* Adding and editing the lock color
* Changing layer order with "Bring to Front" and "Send to Back" buttons
* Adding colors for State elements

![state diagram](https://github.com/user-attachments/assets/a4df9d9e-f06d-49e7-a016-430b7805f766)
Figure 1: 


# Toolbar for diagram

## Modes:

### State-Chart states
Figure 2,3 shows what happens when a state is selected and place on the canvas

This toolbar is used to create a state in the state-chart. Each state shows its Name in the top section and an optional do: action below.
![toolbar selection](https://github.com/user-attachments/assets/75405d91-a9cc-4d49-ba72-654a9428f4d4)
figure 2:

To get or create the State-Chart, you select the fourth option which is State-Chart diagram, after selected the state can be placed on the canvas using the mouse
![state on canvas](https://github.com/user-attachments/assets/075a5758-21f8-4684-b993-28590b935988)
figure 3:

Issue related to the creation of state-diagram state:
[#13074](https://github.com/HGustavs/LenaSYS/issues/13074)

After you double-click a state, an options panel appears on the right.
The state chart let you drag its corners to resize it, or click and drag anywhere inside to move it around the canvas.
In the panel you can edit the state’s Name, Attributes, and Color.
Below those fields are four buttons:

Save – applies your edits.

Lock – prevents the state from being moved or resized until you unlock it again.

Bring to Front – moves the state above any overlapping shapes.

Send to Back – moves the state behind overlapping shapes.
![image](https://github.com/user-attachments/assets/9d5133c2-d429-428d-aaea-cad72834954c)
figure 4:

That dropdown under Example diagrams lets you switch between different diagram types:

Empty board gives you a blank slate

State chart diagrams loads a sample state-machine

IE diagrams, UML diagrams, and ER diagrams each load their respective example

Once selected one, hit the Load button and that template appears on the page.
![options](https://github.com/user-attachments/assets/4ce28f8a-5b2f-4531-881a-f2bf571f7b1f)
![the state loaded](https://github.com/user-attachments/assets/b4cfb634-e154-48e8-a741-db73d04ef887)
figure 5:

The little padlock always appears regardless of your state’s fill color. That way it remains legible whether the state is in light mode, dark mode.

![lock with color](https://github.com/user-attachments/assets/39151329-a17d-4032-b61a-17b0017919f5)
figure 6:

### State elements

![Skärmbild 2024-04-03 112818](https://github.com/HGustavs/LenaSYS/assets/129264882/85a305cd-59c5-4b05-975e-73fddc5ffa50)

figure 7:

To get or create an initial state, a final state or a super state, you select one of the three icons, after selected the icon can be placed on the canvas using the mouse.


Issue related to the creation of popout menu:
[#13607](https://github.com/HGustavs/LenaSYS/issues/13607)
Issue related to the creation of Super state:
[#13593](https://github.com/HGustavs/LenaSYS/pull/13593)

### State transition

![Skärmbild 2024-04-04 162046](https://github.com/HGustavs/LenaSYS/assets/129264882/c1fbeaaf-da62-4ddb-8f2a-91abe9088235)

The "line" functionality in the toolbar on the left-hand side is used to create arrows/lines between the different state-chart elements.

what changed in the options panel for that particular transition is: 

Cardinalities section removed

This picture shows two text boxes, “Start” and “End,” under a Cardinalities heading.
![image](https://github.com/user-attachments/assets/0e3309ed-a325-4a82-a4bd-169970a6a147)
figure 8: "before"

The picture below shows that those inputs are gone, they were only relevant for regular state-to-state relations, not for the initial-to-final connector.
![image](https://github.com/user-attachments/assets/0741728e-9184-4c87-ac36-762ad21de4ca)
figure 9: "after"


To create these states, you choose one of the state-chart options (initial or final) from the toolbar. Once selected, you can place it anywhere on the page using the mouse.
The only change in the options panel is the addition of two buttons—“Bring to Front” and “Send to Back.” Everything else remains exactly the same.

New Layering Controls

Bring to Front: Moves the selected state above all other elements, so it isn’t hidden behind anything.

Send to Back: Pushes the selected state underneath everything else on the canvas
![image](https://github.com/user-attachments/assets/48ed504c-9341-41db-80ff-f61c70cb591b)
![image](https://github.com/user-attachments/assets/4526f8f3-ac27-4aa3-9aae-a1e10878fb77)
figure 19:

You start by choosing the “Super State” tool from the left-hand toolbar.
Then click on the canvas to place a new super-state box.

Options Panel:
On the right, the Properties panel lets you edit the Name and Color of the super-state.
Save applies any changes immediately.

New Layer Controls:
Bring to Front pushes this state above all other elements.
Send to Back sends it underneath everything else.

![image](https://github.com/user-attachments/assets/c4b80bca-5c91-4542-a5b2-34d799fc4ddb)
figure 20:

Issue relating to implementation of labels on lines between states:
https://github.com/HGustavs/LenaSYS/pull/13352

## Some functions relating to state-chart diagrams (DuggaSys/diagram.php)
* `setElementPlacementType(type)`: <br> Sets the type of State-Diagram element to be placed when using the placement tool.

* `togglePlacementType(parentType, childType)`: <br> Toggles the visibility of specific State-Diagram element types within the placement tool.
