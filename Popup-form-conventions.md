# GUI and interaction conventions for popup forms
## Conventional looking popup form
<img align="left" width="40%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/e94ee086-8b69-44e2-8bb3-036a545a10d3" alt="Conventional looking form" title="'editSection' in sectioned.php" > 

![image](https://github.com/HGustavs/LenaSYS/assets/128893264/274f56f3-e2bd-4624-8f95-2cc0be904252)


* It Should be made of a header, body, and footer. 
<br> - The header only contains a title and the exit button.
<br> - The body contains all the fillable form elements, titles, and content.
<br> - The footer contains the main submit/save/continue/cancel buttons.

* The body elements use the class `inputwrapper` or `flexwrapper` to help fit in sections of the form. Alternatively, the tags `table`, `tbody`, `tr`, and `td` can be used with similar results.
<br> - Each field should contain a short title either outside or inside the input element.
<br> - Each element that can be wrong should include an error dialog.

* Have a fixed minimal width of 200px and should not exceed 80% of vertical screen space.

* Pressing outside the box, the ESC button, on the full red X square, or a custom cancel button closes the popup form.

| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Container background | `loginBoxContainer` | ${\color{#00000099}███}$ `#00000099` | transparent layer over the site |
| Main box | `loginBox` `DarkModeBackgrounds` `DarkModeText` | ${\color{#ccc}███}$ `--color-background-2` `#ccc`,<br>${\color{#121212}███}$ `--color-background` `#121212`| Border 2px, ${\color{#999}█}$`#999`; Shadow; padding 4px; |
| Box Header | `loginBoxheader` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` ||
| Exit | `cursorPointer` (`loginBoxheader` div) | ${\color{#c75050}███}$ `#c75050` ||
| Main button | `submit-button` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` | has a `:disabled` attribute with 0.3 opacity |
| Input field | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`,<br> ${\color{#000}███}$ `#000` | text color ${\color{#202020}█}$`#202020`, ${\color{#fff}█}$`#fff` <br> border 1px `--color-border-2` ${\color{#ccc}███}$ `#ccc` |

# Error handling conventions
## First line error messages
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/eb514b39-ae41-448d-bebe-f2e56d28bfe2" alt="Standard looking error response light 1" title="'editCourse' in courseed.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/84320ae3-be1e-4bc5-a86d-e5ed50b9c118" alt="Standard looking error response light 2" title="'editCourseVersion' in sectioned.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/78224ce0-b852-458c-9c74-0ed728916f84" alt="Standard looking error response light 3" title="'editSection' in sectioned.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/27029efd-880f-4c37-8fee-5b8638121189" alt="Standard looking error response light 4" title="'editDugga' in duggaed.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/2bcf8aaa-d22b-4d02-aace-458621b9e15e" alt="Standard looking error response dark" title="'editSection' in sectioned.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/ef3b3d13-69d9-4c40-8d82-4e570db436ce" alt="Standard looking error response dark 2" title="'editSection' in sectioned.php">

### Errors
* The First Line errors are the ones detected client-side.
* Basic error checking per keystroke should be available to reduce giving the server obvious unnecessary bad data.
<br> - The save/submit/continue button should be faded out and be disabled if bad input is detected.

* Each error should be obvious and explained with a dialog element pointing at the specific input field it is referring to.
<br> - The dialog box should fade in, and the field should turn red.

* The error dialog should not block the view of other input fields irrelevant to the field with the error.
<br> - The main box currently does not show the error dialog outside itself which means that the error dialog has to neatly fit inside.
<br> - If the input fields cover more than half the width, then the dialog should fit below, pushing other fields further down.
<br> - It should be possible to have multiple error messages for a single input field.

### Code examples
An input field that needs error checking requires method calls to validate the form for each keystroke:
```html
<input onkeyup="quickValidateForm('editSection', 'saveBtn')">...</input>
<input onchange="validateSectName('sectionname')">...</input>
```
Inside a function like `quickValidateForm`, each element has to return true for the button to retain its enabled state.
```javascript
//Example code cutouts. In this case 'editSection' becomes formid and the 'saveBtn' becomes saveButton
const formContainer = document.getElementById(formid);
const inputs = formContainer.querySelectorAll("input.validate")
const saveButton = document.getElementById(submitButton);
inputs.forEach(input => {
		if(elementIsValid(input)) {
			numberOfValidInputs++;
		}
	});
//The disabled is a tag also changes CSS properties
saveButton.disabled = numberOfValidInputs === inputs.length
```
Each element will be tested against either default or custom regex depending on what's required: 
```javascript
//Example code cutouts, element = input
const regex = {
	coursename: /^[A-ZÅÄÖa-zåäö]+( ?(- ?)?[A-ZÅÄÖa-zåäö]+)*$/,
	coursecode: /^[a-zA-Z]{2}\d{3}[a-zA-Z]{1}$/,
	courseGitURL: /^(https?:\/\/)?(github)(\.com\/)([\w-]*\/)([\w-]+)$/
};
...
element.value.match(regex[element.name]); //returns a boolean
... // or
element.value.match(/^[A-Za-zÅÄÖåäö\s\d():_-]+$/);
```
Each element should have a corresponding action when given bad data which changes style by convention and brings up the correct dialog message.
Currently, the built-in jQuery methods `fadeIn()` and `fadeOut()` are used to animate the dialog elements appearing. The input elements can change their CSS through the method `classList.add("")` and `classList.remove("")` or if necessary, be changed manually.
```javascript
//Example code cutouts
$(errorMsg).fadeIn();
name.classList.add("color-change-invalid");
name.classList.remove("color-change-valid");
... // and if valid 
$(errorMsg).fadeOut();
name.classList.remove("color-change-invalid");
name.classList.add("color-change-valid");
```
| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Input field neutral | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`, <br>${\color{#000}███}$ `#000` ||
| Input field error | `textinput` (usually custom class per type) | ${\color{#ff5577}███}$ `#ff5577`|Border 2px ${\color{#e54}█}$`#e54` |
| Input field success | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`, <br>${\color{#000}███}$ `#000` | Border 2px ${\color{#338833}█}$`#338833`|
| error dialog | `formDialog` `tooltipDugga` | ${\color{#000}███}$ `#000`,<br> ${\color{#fff}███}$ `#fff` | contains an `::after` element that should be placed pointing at input field |
| arrow | `formDialogText::after` | ${\color{#000}███}$ `#000`,<br> ${\color{#fff}███}$ `#fff` | uses a 0px sized element with a 5px solid border with one side only visible to achieve a pointing arrow |

## Second line errors are the ones detected and returned by the server.
<img align="left" width="30%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/6e31237e-3900-4e0e-9701-6be32e593515" alt="Server side error response light 1" title="'loginBox' in courseed.php">

### Error view
* Currently, the server-side errors are viewed under the footer.
* Most server errors are not caught before leaving or reloading the page, which means that there are usually no errors viewed under the footer.

| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Footer text | none | ${\color{#c75050}███}$ `#c75050`| |

<br><br><br>

## Currently known popup forms on LenaSYS
| Name| file| id | status |
|---|---|---|---|
| login | courseed.php | loginBox | uses table and needs no changes |
| logout | navheader.php | logoutBox | needs no changes |
| Edit server settings | courseed.php | editSettings | visual adjustments needed |
| Edit course | courseed.php | editCourse | slight visual adjustments needed |
| New course | courseed.php | newCourse | visual adjustments needed |
| Edit section | sectioned.php | editSection | visual adjustments needed |
| New course version | sectioned.php | newCourseVersion | visual adjustments needed |
| Edit course version | sectioned.php | editCourseVersion | visually and functionally incorrect, it is possible to save without everything being correct |
| Edit dugga | duggaed.php | editDugga | visual adjustments needed |
| Add User | accessed.php | createUser | visual adjustments needed |