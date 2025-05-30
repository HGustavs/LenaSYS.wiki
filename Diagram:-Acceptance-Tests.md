# Diagram acceptance tests

These are all the scripts for the acceptance tests conducted during the project period in spring 2025 ([#17438](https://github.com/HGustavs/LenaSYS/issues/17438)). The three tests can serve as templates for future testing or as a basis for creating new tests. If you want to reuse the same tests, make sure to update the images if necessary, as it's important that the images reflect the actual results observed during testing.

# Acceptance test UML class model

**Start point: diagram.php or diagram dugga**

<img
  src="https://github.com/user-attachments/assets/d2ff074b-5dd8-4367-a07e-763159a90589" alt="Image" align="right" width="150"
/>

1. <ins>**Create Class : Animal**</ins>

- In the models sidebar right click the icon third from the top
- Left click the option named “UML class”
- Now place the element anywhere on the canvas
- Now select the Pointer (First option on the side menu)  
- Click the Class you just created and then click the Option row to the right
- Name the Class “Animal” with the attributes : “Color” and size
- Add the functions Eat and Sleep

<img
  src="https://github.com/user-attachments/assets/bec167d9-6f40-437b-bfee-d3720dd5f5b1" alt="Image" align="right" width="100" 
/>

2. <ins>**Create: UML inheritance**</ins>
- Right click the 4th option in the menu bar and click UML inheritance (triangle)
- Place it below the class Animal
- Now select the line option (5th menu option) and draw it from animal to the inheritance element.

3. <ins>**Create Subclasses: Wild and Pet from Animal**</ins>

- As done with Animal, create two new class objects and place them below the inheritance. 
- Draw a line to each of the new classes from the inheritance.
- Name the  classes Wild and Pet	
- Give wild the attribute: sharp teeth and the function: hunt
- Give Pet the attribute: name and the function: beg food

<img
  src="https://github.com/user-attachments/assets/3c969724-bfb8-4da1-8205-7029b96ccc18" alt="Image" width="250" 
/>

4. <ins>**Create Subclasses: Dog and Cat, from Pet**</ins>

- Below Pet: create a new UML inheritance and add a line from pet to it.
- Create classes Dog and Cat below the new inheritance and add lines from it to the new classes.
- Dog, attribute : Hairy Function: Fetch and bark
- Car, attribute : night vision, Function: meow

<img
  src="https://github.com/user-attachments/assets/b7f50ac0-5b05-4c8e-9ef2-99fbbfa71957" alt="Image" width="250" 
/>

5. <ins>**Create Class: Person**</ins>

- Create a new Class object named Person
- Attributes: id and name, Functions: Eat, sleep & work
- Draw a line to pet
- Using the pointer click the line and in options set 1..1 as start cardinality and 0..* as the end.
- Draw a recursive line on person(double clicking with line element)
- Give the recursive line cardinality 0..* on both sides.
<img
  src="https://github.com/user-attachments/assets/2781c8fb-ea6e-474a-bb30-193a948610ef" alt="Image" width="350" 
/>

6. <ins>**Create Classes: House & Car**</ins>

- Create the classes house and car and connect them by line to Person
- Make an aditional line from person to car
- House have attributes: rooms and size
- Car, attributes: Color and brand Function: Start and Drive
- House cardinality, start: 0..1  end: 0..*
- Line 1, Car cardinality, start: 0..1 end 0..* 
- add Label "Owner" to line 1
- Car, line 2. cardinality start: 1 end : 0..1 with icon "white diamond" on the car side (association)

<img
  src="https://github.com/user-attachments/assets/c8ee071a-4143-486d-a66a-12bbf4af2752" alt="Image" width="350" 
/>

7. <ins>**Create Class: Tire**</ins>
- Create a class and name it Tire
- Give it attributes: Air pressure and Brand
- Function: Roll
- draw a line from Car to Tire
- add the cardinality start: 1 end: 
- Inside the line options choose the icon "Black diamond" so its on the Car side.


<img
  src="https://github.com/user-attachments/assets/c0571bfb-7235-4eb7-8e19-b9be88329dc9" alt="Image" width="350" 
/>

***



# Acceptance test for creation of ER Model and generation of basic database table

_**Start point:** ../LenaSYS/DuggaSys/diagram.php_


### 1. Create the necessary ER Entities:

- Select the ER Entity tool in the sidebar. (_Keybind "3"_)
- Place five entities in a square shape, one entity in each corner. The last entity should be to the right of the top right entity.

![Image](https://github.com/user-attachments/assets/cbf7dd0b-9d89-4912-88c9-33e04b1d9946)

- Select the pointer tool in the sidebar. (_Keybind "1"_)
- Use the pointer to select the entities and name them _Building_, _Apartment_, _Room_, _Company_, and _Person_ - in the options panel - according to the above image. Press the save button after renaming each entity.
- Select the _**Apartment**_ entity with the pointer tool and change its variant to _weak_. Click save. 
- Do the same thing with the **_Room_** entity.


### 2. Create the ER Relations:

- Select the ER Relation tool in the sidebar. (_Keybind "4"_)
- Place relations between each entity pair, except for between **_Apartment_** and **_Person_**.
- Using the pointer tool, select the relations and name them _Has_, _Has_, _Owns_, and _Employs_ according to the below image.
- Select the **_Has_** relations and change their variants to _weak_.

![Image](https://github.com/user-attachments/assets/01e14515-e972-4137-8d54-2e5659e52cb3)


### 3. Lines and cardinalities:

- Select the Line tool in the sidebar. (_Keybind "5"_)
- Create lines between the ER Relations and the Entities they are positioned between.
- If done in correct order, the line to the left of **_Apartment_** should be a double line. If not, use the pointer tool to select the line, click the _double_ option in the options panel and click save.
- The line to the right of **_Apartment_** should have automatically been changed to a double line. Select it to change it into a _normal_ line and click save.

![Image](https://github.com/user-attachments/assets/772d675d-45b6-463c-b8ad-b1640bbe7d15)

- Using the pointer tool, highlight the line to the right of the **_Building_** entity. Change its cardinality to _1_ in the options menu.
- Highlight the line to the **left** of the **_Apartment_** entity. Change its cardinality to _N_.
- Highlight the line to the **right** of the **_Apartment_** entity. Change its cardinality to _1_.
- Highlight the line to the **left** of the **_Room_** entity. Change its cardinality to _N_.
- Highlight the line **below** the **_Building_** entity. Change its cardinality to _N_.
- Highlight the line **above** the **_Company_** entity. Change its cardinality to _1_.
- Highlight the line to the **right** of the **_Company_** entity. Change its cardinality to _1_.
- Highlight the line to the **left** of the **_Person_** entity. Change its cardinality to _N_.


### 4. Create the Relation Attributes:

- Right click the ER Relation tool in the sidebar to display more tool options. Choose the oval shaped tool named _ER Attribute_.
- Place an attribute above both **_Has_** relations, one to the left of the **_Owns_** relation and one below the **_Employs_** relation.
- Name the attributes _AmountOfApartments_, _AmountOfRooms_, _AmountOfBuildings_ and _AmountOfEmployees_ according to the below image. Change all of their variants to _computed_. Click save.
- Use the line tool to connect lines from the attributes to their respective relations.

![Image](https://github.com/user-attachments/assets/1a5c30fd-90da-43df-8aa9-f741137e9aed)


### 5. Create attributes for the Building Entity:

- Using the ER Attribute tool, place three attributes around the **_Building_** entity.
- Select the attributes using the pointer tool and name them _Floors_, _Street_ and _BuildingNr._, according to the below image. Resize attributes to fit text if necessary by using the pointer tool to select the attribute and then dragging the blue nodes.
- Change the variants of **_Street_** and **_BuildingNr._** to _candidate_.
- Using the line tool, create lines between the attributes and the **_Building_** entity.

![Image](https://github.com/user-attachments/assets/e6176795-6a70-4383-9e86-89cbd5081f34)


### 6. Create attributes for the Apartment Entity:

- Place four attributes around the **_Apartment_** entity.
- Name the attributes _ApartmentNr._, _Area_, _Price_, and _Floor_ according to the below image. Resize to fit text if needed.
- Select the **_ApartmentNr._** attribute and change its variant to _weakKey_.
- Use the line tool to create lines between the attributes and the **_Apartment_** entity.

![Image](https://github.com/user-attachments/assets/454d8c40-67a0-4885-9b99-2cb3f0e9743c)


### 7. Create attributes for the Room Entity:

- Place four attributes around the **_Room_** entity.
- Name the attributes _RoomID_, _Type_, _Area_ and _Windows_ according to the below image.
- Select the **_RoomID_** attribute and change its variant to _weakKey_.
- Use the line tool to connect lines between the attributes and the **_Room_** entity.

![Image](https://github.com/user-attachments/assets/de2caa75-7042-4353-9055-ed30a5cab763)

### 8. Create attributes for the Company Entity:

- Place six attributes around the **_Company_** entity.
- Name the attributes _Email_, _Phone Nr._, _Address_, _Worth_, _Name_, and _Owner_, according to the below image.
- Select **_Address_** and change its variant to _multiple_. Do the same thing with **_Name_** but change the variant to _primary_.
- Create lines between the attributes and the **_Company_** entity using the line tool.

![Image](https://github.com/user-attachments/assets/911ace71-2005-4c49-a31f-a92dfb35c79c)


### 9. Create attributes for the Person Entity:

- Place four attributes around the **_Person_** entity.
- Name the created attributes _ID_, _Name_, _Age_, and _PhoneNr._ according to the below image.
- Change the variant of **_ID_** to _primary_.
- Draw lines between the created attributes and the **_Person_** entity.

![Image](https://github.com/user-attachments/assets/d35e9825-9573-4dc2-909b-8749c40a99a2)

- Create two additional attributes beneath the **_Name_** attribute. 
- Name the attributes _FirstName_ and _LastName_. Resize them to fit text if needed.
- Connect lines from the **_Name_** attribute to the _FirstName_ and _LastName_ attributes.

![Image](https://github.com/user-attachments/assets/bd32b0ce-4f71-41a9-9b38-d0faeb5ae349)


### Finished diagram should look something like this.

![Image](https://github.com/user-attachments/assets/b9c6cbb1-dcfd-4648-8360-93c3510bea0f)


### 10. Generate database table from model:

- Make sure that no element is selected and that the options panel is visible.
- Press the button in the sidebar labeled **_ER-Table_** to generate a simple database table from the created model.
- Table will show up in options panel and should look like the below image.

![Image](https://github.com/user-attachments/assets/7830f30e-0831-48d0-b112-7a3f703dfd55)

***

# Acceptance test for zooming behavior

__Starting point: diagram.php or Diagram Dugga__

### 1. <ins>**Open an example diagram**</ins>

* Left-click the yellow side-bar on the right-most side of the drawing area, (***Options***)

* When the options have opened, select ***Example diagrams*** (6th option in the **Toggle** section) 

![Image](https://github.com/user-attachments/assets/1b1d1f6b-d15f-4293-8b4c-ac11d983e01a)

* In the drop-down that now appears (**Empty board**), select the diagram type to open

![Image](https://github.com/user-attachments/assets/b7a91c7f-fc76-4ccf-abd8-75c5b7b63bf7)

* After selecting the diagram type, left-click the ***Load*** button below the drop-down

* Close the options-tab by left-clicking ***Options*** in the top left of the yellow side-bar

![Image](https://github.com/user-attachments/assets/67fb1087-9be5-4358-b858-d4f719f5affa)

### 2. <ins>Zooming out behavior on UML diagram</ins>

* The example UML diagram is now open in 1x zoom 

* In the bottom left corner of the drawing area there is a small zoom-panel 

![Image](https://github.com/user-attachments/assets/104d8fd6-9aac-4d3d-809e-7b0f606ab1de)

* The zoom-panel shows the current zoom-ratio, options to zoom in or out, and a zoom reset option

![Image](https://github.com/user-attachments/assets/9d987c65-71b5-4b94-a4ab-095a4f5ad106)

* To ***zoom out*** left-click on the magnifying glass with a minus-sign in it

![Image](https://github.com/user-attachments/assets/55ef7b01-de77-4e06-becf-80496d94bdcb)

* Left-clicking the zoom-out magnifying glass once changes the ratio to 0.75x making the diagram slightly smaller

![Image](https://github.com/user-attachments/assets/1d024c4b-7392-4b95-8354-76db8c75fe62)

* Continuing to left-click the ***zoom-out*** magnifying glass makes the background grid and diagram change size in accordance to the ratio, but can at most be zoomed out to 0.25x 

![Image](https://github.com/user-attachments/assets/64c56ff9-2c61-460d-82f5-5308bb7a15d6)

![Image](https://github.com/user-attachments/assets/2605c30e-00af-4e07-b1ae-84c2fe604427)

### 3. <ins>Resetting zoom-ratio on UML diagram</ins> 

**<ins>Option 1 : Zoom in one step at a time</ins>**

* Left-pressing on the magnifying glass with a small plus-sign in it will cause the diagram to be zoomed in by one interval

![Image](https://github.com/user-attachments/assets/c00ccb76-1e66-480c-ba85-6d56a80e8616)

![Image](https://github.com/user-attachments/assets/72da2d17-6eb4-4e88-8bb4-1b8a16030e57)

* To return to the original ratio, 1x, left-press the zoom-in magnifying glass until the zoom-panel shows **1x** to the right of the left-most magnifying glass 

![Image](https://github.com/user-attachments/assets/2450bbb9-8326-43fe-ad8a-7b47ccc53a55)

![Image](https://github.com/user-attachments/assets/ca0020de-9b88-4b35-acdf-4b23ea453b0a)

**<ins>Option 2: Using "zoom reset"-function</ins>**

* The right-most magnifying glass in the zoom-panel represents a zoom-reset 

![Image](https://github.com/user-attachments/assets/7ffa9fd6-67b9-4b45-b338-b8db120720c8)

* In any zoom-range, other than 1x, left-pressing this button resets the zoom to 1x

![Image](https://github.com/user-attachments/assets/649aec14-7457-4677-b2d7-30c95cd2a5f3)

![Image](https://github.com/user-attachments/assets/a424dbe2-3946-42a9-952e-94f56866fb93)

### 4. <ins>Zooming in behavior on UML diagram</ins>

* The example UML diagram is open in 1x zoom after resetting the zoom-ratio

* To ***zoom in*** left-click on the magnifying glass with a plus-sign in it

![Image](https://github.com/user-attachments/assets/e13397a5-6faa-4671-ac64-240086da7f77)

* Left-clicking the zoom-in magnifying glass once changes the ratio to 1.25x making the diagram slightly larger

![Image](https://github.com/user-attachments/assets/abb36016-9865-4831-8a10-947271bd5f8a)

* Continuing to left-click the ***zoom-in*** magnifying glass makes the background grid and diagram change size in accordance to the ratio, but can at most be zoomed in to 2x 

![Image](https://github.com/user-attachments/assets/58659d65-8fee-47b8-b4f0-3008fcb811ce)

![Image](https://github.com/user-attachments/assets/c213a643-db01-449f-8ba2-801747bebe22)

### 5. <ins>**Open an example  ER diagram**</ins>

* Left-pressing  **Options** on the right-most side of the drawing-area opens the *options*-tab 

![Image](https://github.com/user-attachments/assets/7b8fcadc-73c8-42d8-b817-69e002e4f0c1)

* In the **Toggle**-section, left-clicking the drop-down (second choice from the bottom of the toggle-section) opens up more options för example-diagrams 

![Image](https://github.com/user-attachments/assets/eae42805-dd78-4684-8eb3-15a7049ecc47)

* Left-press the option **ER diagrams** and then left-press the **Load**-button right below the drop-down 

![Image](https://github.com/user-attachments/assets/193ce37c-4b1a-4d6b-9da7-3b5051fdb504)

* Left-press **Options** in the top-left corner of the yellow options-tab to close it 

![Image](https://github.com/user-attachments/assets/e1550b65-281d-468a-8a81-c873785cdb8c)

### 6. <ins>**Zooming out behavior on the ER diagram**</ins>

* As done with the UML diagram above, left-click the magnifying glass with a minus-sign in the zoom-panel at the bottom left corner of the drawing-area 

![Image](https://github.com/user-attachments/assets/e05f6245-7e1c-41da-ab6f-9c57bbb8d139)

* The ratio changes to 0.75x, and the diagram becomes slightly smaller 

![Image](https://github.com/user-attachments/assets/4b2560bb-1eda-4a0d-9239-3841bf68dc57)

* Continuing to left-press the zoom-out button makes the diagram and drawing area zoom out to, at most, 0.25x 

![Image](https://github.com/user-attachments/assets/1cd4f1d3-c31b-424b-b088-e4391f28b838)

![Image](https://github.com/user-attachments/assets/75dc6a72-20e8-4872-a257-9c45712ea857)

### 7. <ins>**Resetting zoom-ratio on the ER diagram**</ins>

* See **step 3** above for both metods of returning to 1x-ratio 

### 8. <ins>**Zooming-in behavior on the ER diagram**</ins>

* The example ER diagram is open in 1x zoom after resetting the zoom-ratio

* To ***zoom in*** left-click on the magnifying glass with a plus-sign in it

![Image](https://github.com/user-attachments/assets/e13397a5-6faa-4671-ac64-240086da7f77)

* Left-clicking the zoom-in magnifying glass once changes the ratio to 1.25x making the diagram slightly larger

![Image](https://github.com/user-attachments/assets/7c0d9f4b-4566-4c0e-963c-37ed93370acf)

* Continuing to left-click the ***zoom-in*** magnifying glass makes the background grid and diagram change size in accordance to the ratio, but can at most be zoomed in to 2x 

![Image](https://github.com/user-attachments/assets/fdab1ccd-e57f-4d5f-bb73-56d1738301ed)

![Image](https://github.com/user-attachments/assets/495c3f0d-15ad-4541-a010-37b74eb576ed)