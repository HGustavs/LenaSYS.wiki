When new developers enter the project some confusion can arise to what type of functionality certain diagrams use. This Wikipage gives an overall explanation of the different diagrams and how it's implemented with various functions.

# Diagrams

## diagram.php

## diagram.js
This file essentially serves as the control center for user interactions within Duggas diagram. It's responsible for interpreting and managing a wide range of user inputs, spanning from simple keyboard shortcuts to intricate mouse actions on the diagram canvas. For instance, it handles the logic behind what happens when you click on buttons in the toolbar or perform actions like clicking an element, dragging it around, or resizing it. Essentially, it's the engine that translates user actions into meaningful operations within the application. The file is structured to provide flexibility and responsiveness to user inputs, ensuring a seamless user experience.

For example an implementation in the diagram.js is to be able to move multiple selected objects without the need for external keys(see Image 1 below). This was implemented and fixed by the closed issue #11667 where the implementation is shown in image 2 below. 


![Screenshot 2024-04-03 140855](https://github.com/HGustavs/LenaSYS/assets/164863298/dab597a1-b4e2-41ce-a07b-24e7e318c038)

Image 1 - Moving multiple objects



![e8213e802c082106fd01ea4ba66a0a26](https://github.com/HGustavs/LenaSYS/assets/164863298/1a8552c9-0fb3-44d4-ba6f-74d2a4de23ab)

Image 2 - [Fixed issue #11667](https://github.com/HGustavs/LenaSYS/pull/11755/commits/baf3d3d7adc76206a7c0e59121c96cf345ed76fe) 


## diagram_IOHandler

## diagram_IOHandler.php