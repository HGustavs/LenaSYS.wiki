## Colour selector
The colour selector in diagram dugga has been updated frequently, it has since before been equipped with a colour palette which as of 2022-05-16 has not been removed. The palette was further modified to adhere to colour blind users and may be found in diagram.js under: 

`const colors =  ["#ffffff", "#c4e4fc", "#ffd4d4", "#fff4c2", "#c4f8bd", "#648fff", "#DC267F", "#FFB000", "#FE6100", #000000];`


**Before**:

<img src="https://user-images.githubusercontent.com/81613484/168551835-ec9aa303-236a-4646-ae8f-ad05e1857b66.png" alt="old color palette" width="300"/>

>_Image 1: Showcasing the palette before the colour blind version was added._

**After**:

<img src="https://user-images.githubusercontent.com/81613484/168552186-28807d99-8fc9-4999-8ace-22f35ef92393.png" alt="old color palette" width="300"/>

>_Image 2: Displaying the palette after colour blind options had been added._
***

## Motivation behind the palette:
The palette was since before equipped with lighter colors to adhere to the previous visual display of the box selection functionality as it was hard to distinguish marked objects from the different colours in the palette when darker colours were implemented. Since then the showcasing of the box selection functionality has changed into the marked objects turning into a lighter version of the primary purple color with white text (see image 3), therefore a darker palette could again be reinstated. 

<img width="300" alt="markingObjects" src="https://user-images.githubusercontent.com/81613484/168577471-9bdd9330-f931-4634-b8d9-6981ac27889f.png">

> _Image 3: Displaying the new way of displaying the box selection functionality._


The newer darker colours were extracted from the _"IBM Color Blind Safe Palette"_ which included colours such as #648fff
#785ef0, #dc267f, #fe6100, #ffb000, #000000, #ffffff to give a good contrast. The colours chosen from this palette were chosen to correspond to the already lighter version of them (see image 1 and 2). Other palettes that were considred and might be useful to future developers were the _"Wong"_-palette and _"Tol"_-palette.

## Material design
As of (n.d.) the background colour contrast according to material design has been incorporated into the diagram pages, specifically the white text over the background colours #DC267F and #000000 is being fully supported. This change addresses a note logged in 2022-05-16 which stated that these changes were not incorporated before. 

Now:
 
![image](https://github.com/user-attachments/assets/7c444719-d162-4d4f-8b45-97b772a6d3de)
>_Image 4: Displays the white text over the background colour #000000 

![image](https://github.com/user-attachments/assets/fd295623-47a3-4510-9e89-21c757191fc2)
>_Image 5: Displays the white text over the background colour #DC267F
