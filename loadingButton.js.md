# Loading button
`loadingButton.js` resides in the Shared directory in lenasys _LenaSYS/Shared/loadingButton.js_. By replacing old buttons using the _LoadingButton_ class they get spinning/loading functionality.

<img src="https://github.com/HGustavs/LenaSYS/assets/98206230/f8ba223d-2a7f-41c3-9635-08f58e4270c4" alt="image" width="15%">

## Old buttons/inputs
Before using the LoadingButton class, buttons/inputs where hard coded like such 
```
<input id='saveCourse' class='submit-button' type='button' value='Save' title='Save changes' onclick="validateForm('editCourse')" />
```
By using the LoadingButton class buttons get a dynamic spinner when they are clicked on, which stops when the request is completed.

## New buttons
Replace old buttons such as the one above by defining a container where the button should reside, here are two buttons that will use the LoadingButton class
```html
<div id="buttonContainerDeleteCourse"></div>
<div id="buttonContainerSaveCourse"></div>
```
Make sure to include `loadingButton.js`
```js
<script src="../Shared/loadingButton.js"></script>
```

Within `loadingButton.js` add an item for each container to the actions object with the correct container and information
```js
  const actions = {
    saveRepo: {
      action: () => validateForm, // Function, () => is used to reference the function without calling it
      argument: "githubPopupWindow", // Argument to pass to the function
      buttonLabel: "Save Repo", // Button label
      containerId: "buttonContainerSaveRepo", // Container ID
      // style: 'float:right; margin-right:5px;', // Optional: Custom styling
      // color: 'Blue' // Optional: Custom color
      buttonId: "saveRepo" // Optional: Custom ID
    },
    saveCourse: {
      action: () => validateForm,
      argument: "editCourse",
      buttonLabel: "Save",
      containerId: "buttonContainerSaveCourse"
    },
    deleteCourse: {
      action: () => openDeleteForm,
      argument: "",
      buttonLabel: "Delete",
      containerId: "buttonContainerDeleteCourse",
      style: 'float:left; margin-right:5px;',
      color: 'DarkRed'
    }
```

As you can see there are 6 arguments action, argument, buttonLabel, containerID, style and color, where style and color are optional. 
- **action** action/argument that should be called onclick
- **argument** argument that is passed to the action/function
- **buttonLabel** text that is displayed on the button
- **containerID** the same containerID that you specified in the php file, where the button will appear
- **style** Optional styling
- **color** Optional color
- **buttonId** Optional ID for the button

They will default to the regular purple-like LenaSYS color and float right margin 5 if nothing else is specified. In the picture below you can an example of where custom styling is appropriate, since the delete button instead floats left and is red.
 
![image](https://github.com/HGustavs/LenaSYS/assets/98206230/274fb632-3b75-4de1-a0f4-d9f260747ac3)

The spinner is also working!
