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




### Using Display_none:
Instead of using the style tag in the inline HTML code (e.g., style="display: none;") or adding it to the ID, you should add the class display_none to the class attribute. This approach helps move away from using the style tag in HTML code overall but still makes it easy for testing by simply changing the class to display_flex, facilitating easy testing of pop-up elements in the system.