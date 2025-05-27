# Design and implementation of responsive design

**Purpose:** This page is intended to give new developers an overview of this part of the project's starting point and the progress made up so far *(spring 2025)*.

## What we started with:
The mobile version of the diagram was not great at the beginning. Many elements had fixed sizes which lead to an absurd overflow leaving elements/information out of the screen. The initial mobile version was not mobile friendly either because the previous developers did not take in to consideration that mobile devices have a limited width and height. The previous version did not take up 100% of the width and is filling the whole page with too many elements instead of hiding less important elements. The images below shows initial mobile version of the diagram, see image 1, 2 & 3. 


<table>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/5b7c4a98-53bf-4bff-80c9-b037bba24084" width="200" />
</td>
<td>
<img src="https://github.com/user-attachments/assets/e1b0b78a-1944-49b6-ac7b-93aec7873316" width="200" />
</td>
<td>
<img src="https://github.com/user-attachments/assets/73fdfff9-094d-45bf-812b-7c8876fad857" width="200" />
</td>
</tr>
<tr>
<td>
Image 1
</td>
<td>
Image 2
</td>
<td>
Image 3
</td>
</tr>
</table>

>Image 1: Shows the start view of the diagram page in the mobile version

>Image 2: Shows the view of the grid

>Image 3: Shows the visualization of selecting tools

## Mockups:
Before implementing the mobile version of the diagram we had to create mockups. The mockups acts as a way to share and discover ideas, and it would simplify and reduce the time and effort behind the implementation because the mockups captures the core design and functionality. The core of ever mockup was to keep it simplistic by only displaying necessary elements and take the limited width and height in consideration. 

The mockup was divided in to several mockups on different elements e.g. _option panel_ and _diagram toolbar_. 

One of the first mockups done was on hiding the toolbar in an efficient way without losing existing functionality and preventing a drop in user experience. Image 4 and 5 shows the initial mockup, and image 6 displays the final and accepted mockup on hiding the toolbar. The mockups also consisted of designing an floating action button more known as a "FAB" (see image 9 & 10), the top menu (see image 7 & 8) and option panel. The showDugga was also redesigned for mobile version however, the mockup follows the same design as the option panel by toggling two floating buttons instead of the buttons above.  

- Option panel mockup - https://github.com/HGustavs/LenaSYS/issues/17413#issuecomment-2871859082  
- showDugga mockup - https://github.com/HGustavs/LenaSYS/issues/17485#issuecomment-2883738432

<table>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/aebafbec-6d15-4d11-98df-3c0180a8ba46" width="200"/>
</td>
<td>
<img src="https://github.com/user-attachments/assets/265c668f-2213-4cbd-b2e3-7f5049eb4513" width="200"/>
</td>
<td>
<img src="https://github.com/user-attachments/assets/a2d48dba-a6c1-4521-ad00-66b5623757fe" width="200" />
</td>
</tr>
<tr>
<td>
Image 4
</td>
<td>
Image 5
</td>
<td>
Image 6
</td>
</tr>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/a9faa70c-730e-4656-80f7-f8421ec2a47c" width="200"/>
</td>
<td>
<img src="https://github.com/user-attachments/assets/eb24b58b-dbb5-45a3-9b16-808dcb543eb3" width="200" />
</td>
</tr>
<tr>
<td>Image 7</td>
<td>Image 8</td>
</tr>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/e63f362b-a63a-490e-bd83-6b7d8c0f410b" width="200" />
</td>
<td>
<img src="https://github.com/user-attachments/assets/aebc1577-4039-4ba6-b0e5-f531754398f2" width="200" />
</td>
<td>

</td>
</tr>
<tr>
<td>Image 9</td>
<td>Image 10</td>
</tr>
</table>

>Image 4: It shows the initial mockup on how to display the toolbar without the ruler toggled

>Image 5: It shows how the toolbar is hidden from the user with the ruler toggled

>Image 6: It shows the final mockup on hiding the toolbar on mobile version

>Image 7: It shows how the top menu should look like when toggled and if the user is logged in

>Image 8: It shows how the top menu should look like when toggled and if the user is not logged in

>Image 9: It shows how the FAB should be positioned on the screens of mobiles

>Image 10: It shows how the content inside the FAB should be displayed

## Implementation:
Some key things of the implementation was to use relative length units instead of absolute. In the css try to use these length units _em_, _vw_, _vh_, _rem_ and _%_ instead of _px_. The media query needed for the implementation was `@media screen/only screen and (max-width: 414px)`, which applied the mobile design when the screen was equal to 414px or less than it. 

`mobile-diagram.css` - a css file that contains the styling of the mobile version of the diagram-toolbar and sidebar (top menu).

`toggleToolbar()` - Toggles the visibility of the mobile version of the diagram toolbar.

`secondToolbarToggle()` - Toggles the visibility of the mobile version of the sidebar (top menu).

`toggleOptionsPane()` -  Toggles the visibility of the option panel. 