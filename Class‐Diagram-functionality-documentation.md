When new developers enter the project some confusion can arise to what type of functionality certain diagrams use for class diagrams. This Wiki page gives an overall explanation of different functionality that diagrams use for handeling class diagrams and how it's implemented with various functions in DuggaSys.

# Diagrams

## diagram.php

This file is used to create diagrams of various types. Specifically for class diagrams it contains functionality such as loading a set of example diagrams that can be UML, EI or ER diagram. If UML diagram is loaded it creates an example set of classes, enteties and conditions with its own variables and functions that can be manipualted for change depending on the system to be explained. This example can be seen in image 1 and 2.

