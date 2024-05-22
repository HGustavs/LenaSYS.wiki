### sections and subheadings

The document is divided in to subheadings: 
![image](https://github.com/HGustavs/LenaSYS/assets/96497530/e4243278-c5b7-4fef-b025-917ccc21855e)

these include:
 
* Colors
* Fonts 1
* Generics 
* Lists and Content
* Header
* Dialog Box
* Generic functions
* resulted.php 
* sectioned.php 
* courseed.php
* codeviewer.php
* fileed.php
* TOOLBAR/DROPDOWN/APPLICATION  
* Form Controls
* FILEED TABLE STYLING
* Appearance form (Diagram) 
* FAB Button (SectionED)
* Markdown preview
* Edit file preview
* DuggaEd - Variants editor 
* courseed (duplicate and should be moved to courseed.php)

Make Shure you put your code in the right subsection to make it easy to find and sort the code for future developers.
If your code dose not fit in to a subsection, one should be created and added here.

### Using Display_none:
Instead of using the style tag in the inline HTML code (e.g., style="display: none;") or adding it to the ID, you should add the class display_none to the class attribute. This approach helps move away from using the style tag in HTML code overall but still makes it easy for testing by simply changing the class to display_flex, facilitating easy testing of pop-up elements in the system.

### Assigning ID to visual things in html
In HTML, the id attribute should always be unique within a single document to ensure proper functionality of JavaScript and CSS, and to avoid conflicts. This is a best practice and a key aspect of writing well-structured HTML code. However, using the same id in different HTML documents is acceptable because each document is rendered independently. For example, if a pop-up appears on multiple pages and looks the same on each, using the same id for this pop-up across all documents maintains consistency. This allows for efficient management of styles and behaviors through a single CSS entry, ensuring that changes to the id in the CSS file are uniformly applied across all instances of the pop-up on different pages. Conversely, an input and a button in two different documents should not share the same id even if they perform similar functions, to avoid CSS conflicts and ensure proper styling and functionality.


## General Information about Hierarchy in CSS/Style

### ID Selectors

An ID selector is a type of selector that applies styles to an element with a specific ID. It is denoted by a hash symbol (#) followed by the ID name. Since each ID is unique within an HTML document, only one element can have a particular ID. Due to this uniqueness, ID selectors have a high specificity, meaning that styles defined using an ID selector will generally take precedence over those defined with other types of selectors.

### Class Selectors

A class selector applies styles to elements with a specific class and is denoted by a period (.) followed by the class name. Unlike IDs, multiple elements can share the same class, and a single element can have multiple classes. Class selectors have a moderate level of specificity, which is lower than that of ID selectors but higher than element selectors.

### Specificity Hierarchy

Specificity is calculated based on a ranking system, where different types of selectors are assigned different levels of importance. The specificity hierarchy from highest to lowest priority is as follows:

Inline styles: 
Styles applied directly within an HTML element using the style attribute have the highest specificity.

ID selectors: 
Selectors that target elements by their unique ID.

Class selectors, attribute selectors, and pseudo-classes: 
These include class selectors, selectors that match elements based on attributes, and pseudo-classes like :hover or :focus.

Element selectors and pseudo-elements: Selectors that target elements by their type (e.g., div, p, h1) and pseudo-elements like ::before and ::after.

Combining Specificity
When multiple selectors are combined, their specificity values are added together. For instance, combining an ID selector with a class selector results in a higher specificity than using either selector alone. This combined specificity helps determine which styles are ultimately applied to an element.

Practical Implications
In practical use, if an element has styles applied from both an ID selector and a class selector, the styles from the ID selector will take precedence due to its higher specificity.