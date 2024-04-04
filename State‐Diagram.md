# State-chart Diagram wiki

## Current Functionality

The State-diagram tool is a web based tool giving users the ability to create and edit state chart diagrams. This wiki is made with the intent to clarify and give a general outlook of the state-chart diagram functions of the DuggaSys diagram tool. The diagram tool offers the following features used for creating State-chart diagrams:

* Adding and editing states
* Adding and editing initial/start nodes, final/end nodes and super state
* Adding and editing transition between states

# Toolbar for diagram

## Modes:

### State diagram

The toolbar on the left-hand side has many different features that can be used to create
state-chart diagrams. To get a state you press and hold on the ER entity icon represented by a big square. That will create a popout menu that includes State-chart states. 

![Skärmbild 2024-04-03 113324](https://github.com/HGustavs/LenaSYS/assets/129264882/23ee0940-e09a-45a7-b6d6-d05b43800a74)

The code responsible for this popout menu is located in the diagram.php file in the DuggaSys repository. The code spans from line 99 to lin 132 and looks like this.

> <div id="diagramPopOut">
    <div id="togglePlacementTypeBox0" class="togglePlacementTypeBox togglePlacementTypeBoxEntity"><!--<-- UML functionality start-->
        <div class="ERButton placementTypeBoxIcons activePlacementType" onclick='togglePlacementType(0,0); setElementPlacementType(0); setMouseMode(2);'>
            <img src="../Shared/icons/diagram_entity.svg" alt="ER entity"/>
            <span class="placementTypeToolTipText"><b>ER entity</b><br>
                <p>Each entity represents an object which is a representation of concepts or data.</p>
                <p>The entity only holds the name of the object and if it depends on another object.</p>
            </span>
        </div>
        <div class="UMLButton placementTypeBoxIcons" onclick='togglePlacementType(4,0); setElementPlacementType(4); setMouseMode(2);'>
            <img src="../Shared/icons/diagram_UML_entity.svg" alt="UML class"/>
            <span class="placementTypeToolTipText"><b>UML class</b><br>
                <p>Change to UML class</p>
                <p>Each class entity represents its own class along with the attributes and operations held within the class.</p>
            </span>
        </div>
        <div class="IEButton placementTypeBoxIcons" onclick='togglePlacementType(6,0); setElementPlacementType(6); setMouseMode(2);' >
            <img src="../Shared/icons/diagram_IE_entity.svg" alt="IE entity"/>
            <span class="placementTypeToolTipText"><b>IE entity</b><br>
                <p>Change to IE entity</p>
                <p>Each entity represents an object along with its attributes.</p>
                <p>Each entity is represented by a table with a field that shows attributes.</p>
            </span>
        </div>
        <div class="SDButton placementTypeBoxIcons" onclick='togglePlacementType(8,0); setElementPlacementType(8); setMouseMode(2);' > <!-- Dummy button,
             functions like IE-button -->
            <img class="SDState-rounded" src="../Shared/icons/diagram_state.svg" alt="State diagram state"/>
            <span class="placementTypeToolTipText"><b>State diagram state</b><br>
                <p>Change to state diagram state</p>
                <p>A state diagram state is a representation of a status a process can have.</p>
                <p>Each state represents a unique status that a process can have.</p>
            </span>
        </div>
    </div>
> </div>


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


