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
state-chart diagrams. To get a state you press and hold on the ER entity icon represented by a big square. That will create a popout menu that includes State-chart states. 

![Skärmbild 2024-04-03 113324](https://github.com/HGustavs/LenaSYS/assets/129264882/23ee0940-e09a-45a7-b6d6-d05b43800a74)


By double klicking a state the "options" panel pops out from the right side of the screen. This panel allows for editing of the Name, attributes and the color of the state. The panel also includes 2 buttons, one of witch a used to save the edited name, attributes and color. And the other button is used to lock the states possition in the diagram and stops it from being moved untill it is unlocked with the same button. 

![Skärmbild 2024-04-04 142931](https://github.com/HGustavs/LenaSYS/assets/129264882/1acdf830-aaa2-4298-9c21-926da9a20161)

Issue relating to changing of attributes in options menu:
https://github.com/HGustavs/LenaSYS/issues/13961 



The panel also allows the user to transform the selected element into one of 4 options. A UML class element, a ER entity, an IE entity or a state.

![Skärmbild 2024-04-04 155545](https://github.com/HGustavs/LenaSYS/assets/129264882/cdc85207-f3a9-4711-84e3-ec8d8c5413ad)

Issue relating to changing of types in options:
https://github.com/HGustavs/LenaSYS/issues/14058



### State elements

To create an initial state, a final state or a super state you press and hold the initial state icon represented by a white circle. 

![Skärmbild 2024-04-03 112818](https://github.com/HGustavs/LenaSYS/assets/129264882/85a305cd-59c5-4b05-975e-73fddc5ffa50)

The code responsible for this popout menu is located in the diagram.php file in the DuggaSys repository. The code spans from line 514 to lin 558 and looks like this.

> <div> <!--state elements start--><!--Initial state button-->
     <div id="elementPlacement9"
          class="SDButton diagramIcons toolbarMode"
          onclick='setElementPlacementType(9); setMouseMode(2);'
          onmouseup='holdPlacementButtonUp()'
          onmousedown="holdPlacementButtonDown(9)"><!--<-- UML functionality -->
         <img src="../Shared/icons/diagram_UML_initial_state.svg" alt="UML initial state"/>
         <span class="toolTipText"><b>UML initial state</b><br>
             <p>Creates an initial state for UML.</p>
             <p>The initial state represents the start of a process.</p>
             <br>
             <p id="tooltip-STATE_INITIAL" class="key_tooltip">Keybinding:</p>
         </span>
         <div id="togglePlacementTypeButton9" class="placementTypeIcon togglePlacementTypeButton">
             <img src="../Shared/icons/diagram_toolbar_arrow.svg" alt="An arrow for expanding this menu option"/>
         </div>
     </div>    
     <div id="diagramPopOut"><!--Initial state -->
         <div id="togglePlacementTypeBox9" class="togglePlacementTypeBox togglePlacementTypeBoxEntity"><!--<-- UML functionality start-->
             <div class="placementTypeBoxIcons activePlacementType" onclick='togglePlacementType(9,9); setElementPlacementType(9); setMouseMode(2);'>
                 <img src="../Shared/icons/diagram_UML_initial_state.svg" alt="UML initial state"/>
                 <span class="placementTypeToolTipText"><b>UML initial state</b><br>
                     <p>Creates an initial state for UML.</p>
                     <p>The initial state represents the start of a process.</p>
                 </span>
             </div><!--Final state -->
             <div class="placementTypeBoxIcons" onclick='togglePlacementType(10,9); setElementPlacementType(10); setMouseMode(2);'>
                 <img src="../Shared/icons/diagram_UML_final_state.svg" alt="UML final state"/>
                 <span class="placementTypeToolTipText"><b>UML final state</b><br>
                     <p>Change to UML final state</p>
                     <p>Creates a final state for UML.</p>
                     <p>The final state represents where a process ends.</p>
                 </span>
             </div><!--Super state -->
             <div class="placementTypeBoxIcons" onclick='togglePlacementType(11,9); setElementPlacementType(11); setMouseMode(2);' >
                 <img src="../Shared/icons/diagram_super_state.svg" alt="UML super state"/>
                 <span class="placementTypeToolTipText"><b>UML super state</b><br>
                     <p>Change to UML super state</p>
                     <p>Creates a super state.</p>
                     <p>A state that can contain substates.</p>
                 </span>
             </div>                           
         </div>
     </div>
> </div>

### State transition


