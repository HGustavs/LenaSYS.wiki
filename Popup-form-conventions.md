# GUI and interaction conventions for popup forms
## Conventional looking popup form
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/89f513d9-4282-42b6-9242-99ce493f4d8c" alt="Conventional looking form" title="'editSection' in sectioned.php" > 
<img align="left" float="left"; width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/5224627a-5af0-4b8c-a519-81535a245514" alt="Conventional looking form" title="'Edit Course Versions' in sectioned.php" > 

### Rules to consider when maintaining or creating a popup form.

* It should be made of a header, body, and footer. 
<br> - The header only contains a title and the exit button.
<br> - The body contains all the fillable form elements, titles, and content.
<br> - The footer contains the main submit, save, continue, delete, and cancel buttons.

* Each body element should use the class `inputwrapper` or similar to achieve conventional form row sizes and to separate independent- or group dependent-input fields.
<br> - Each field should contain a short title, either outside or inside the input element.
<br> - Each element that can be wrong, should include a visible error dialog.

* The visible container should have a fixed minimal width of 200 pixels and should not exceed 80% of the vertical screen space.
<br> - If the form requires more than 3/4 of the available screen space, then it would be considered an exception and relieved from following any of these conventions except for the header.

* Pressing outside the box, the ESC button, on the full red X square in the header, or a custom cancel button should close the popup form.

* Note that IDs are used for the JavaScript validation and classes are used for the CSS properties, with some exceptions like `validate`.

| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Container background | `loginBoxContainer` | ${\color{#00000099}███}$ `#00000099` | slightly transparent dark layer |
| Main box | `formBox` <br>`DarkModeBackgrounds` <br>`DarkModeText` | ${\color{#ccc}███}$ `--color-background-2` `#ccc`,<br>${\color{#121212}███}$ `--color-background` `#121212`| Border 2px, ${\color{#999}█}$`#999`; Shadow; padding 4px; |
| Box Header | `formBoxheader` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` ||
| Body | `formBody` | transparent | 5px padding |
| Footer | `formFooter` | transparent | 5px padding |
| dialog wrapper | `dialogwrapper` | transparent | aligns error message with input field |
| Exit | `cursorPointer`<br> (`loginBoxheader` div) | ${\color{#c75050}███}$ `#c75050` | Uses the X character as icon |
| Main button | `submit-button` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` | has a `:disabled` attribute |
| Input field | `textinput`<br>`color-change-neutral`<br>`color-change-invalid`<br>`color-change-valid` | ${\color{#fff}███}$ `--color-background` `#fff`,<br> ${\color{#000}███}$ `--color-background` `#121212` | text color ${\color{#202020}█}$`#202020`, ${\color{#fff}█}$`#fff` <br> border 1px `--color-border-2` ${\color{#ccc}█}$ `#ccc` |

### Examples taken from 'Edit Server Settings' in courseed.php 
```html 
<!-- Edit Server Settings START -->
<div id='editSettings' onmouseover="validateMOTD('motd','dialog51', 'dialog52', 'submitMotd');" class='loginBoxContainer display_none'>
	<div class='formBox DarkModeBackgrounds DarkModeText' id='editSettings_loginBox'>
    		<div class='formBoxHeader'>
    			<h3>Edit Server Settings</h3>
    			<div class="cursorPointer" onclick='closeWindows();'>x</div>
    		</div>
		<div class="formBody"> <!-- Only one body element should exist and should host all the input fields -->
    			<div class='inputwrapper'>
				<span>Message of the day:</span>
				<div class="dialogwrapper">
					<input class='textinput' onkeyup="validateMOTD('motd','dialog51', 'dialog52', 'submitMotd')" type='text' id='motd' placeholder='Leave blank for no MOTD'/>
					<div class="formDialog">
						<span id="dialog51" class="formDialogText">Prohibited symbols</span>
					</div>
					<div class="formDialog"> <!-- More than one error dialog can exist, but have to be ordered on top of each other with regard to priority -->
						<span id="dialog52" class="formDialogText">Message can only contain a maximum of 50 symbols</span>
					</div>
				</div>
			</div>
			<div class='inputwrapper'> <!-- Since this element only contains a checkbox, it does not need an error message -->
				<span class="italic">Read Only:</span>
				<input type="checkbox" name='readonly' id='readonly' title='Disables uploads/submits. Useful for active backup servers.'/>
			</div>	
    		</div>
    		<div class="formFooter"> 
    			<input id='submitMotd' class='submit-button' type='button' value='Save' title='Save changes' onclick='updateSettings();'/>
    		</div>
    	</div>
</div>
<!-- Edit Server Settings END -->
```

# Error handling conventions
## First line error messages
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/cd4d4c4e-420f-45b6-a15f-35fe3bf0845c" alt="Standard looking error response light 1" title="'editCourse' in courseed.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/9bd06911-0e97-4a7a-a5c6-0f99cbfa5000" alt="Standard looking error response light 2" title="'editSection' in sectioned.php">
<img align="left" width="49%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/b7d20e33-c963-4133-9b90-8b1f3ccec7ba" alt="Standard looking error response dark 1" title="'editCourse' in courseed.php">

### Errors
* When it comes to the popup forms in LenaSYS, there are three different lines of error prevention.

* The First and second line errors are the ones detected client-side.
<br> - The first line is the active detection that occur before a continue button has been pressed.
<br> - The second line checks a bit deeper in the client's local data for errors like duplicates before continuing to the server.

* Basic active error checking per keystroke should be available to swiftly communicate about present invalid data.
<br> - The save/submit/continue button should be faded out and be disabled if bad input is detected.

* Each error should be obvious and explained with a dialog element pointing at the specific input field it is referring to.
<br> - The dialog box should fade in, and the field should turn red.

* The error dialog should not block the view of other input fields irrelevant to the field with the error.
<br> - The main box currently does not show the error dialog outside itself, which means that the error dialog has to neatly fit inside.
<br> - The `dialogwrapper` class can be used to automatically align the dialog to the desired input.
<br> - If the input fields cover more than half the width, then the dialog should fit below, pushing other fields further down.
<br> - It should be possible to have multiple error messages for a single input field.

<br><br><br> 

| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Dialog wrapper | `dialogwrapper` | transparent | Aligns dialog message to input element |
| Input field neutral | `textinput` <br> `color-change-neutral` | ${\color{#fff}███}$ `#fff`, <br>${\color{#121212}███}$ `#121212` ||
| Input field error | `textinput` <br> `color-change-invalid` | ${\color{#ff5577}███}$ `#ff5577`|Border 2px ${\color{#e54}█}$`#e54` |
| Input field success | `textinput` <br> `color-change-valid` | ${\color{#fff}███}$ `#fff`, <br>${\color{#121212}███}$ `#121212` | Border 2px ${\color{#338833}█}$`#338833`|
| error dialog | `formDialog` `tooltipDugga` | ${\color{#000}███}$ `#000`,<br> ${\color{#fff}███}$ `#fff` | Contains an `::after` element that should point right at the input field |
| wide error dialog | `formDialogWide` | ${\color{#000}███}$ `#000`,<br> ${\color{#fff}███}$ `#fff` | Contains an `::after` that should point up at the row of input fields. |
| arrow | `formDialogText::after` | ${\color{#000}███}$ `#000`,<br> ${\color{#fff}███}$ `#fff` | Uses a 0px sized element with a 5px solid border with one side only visible to achieve a pointing arrow. |
### Reusable CSS classes and attributes
> `.formBody`, `.formFooter`, `.formDialog`, `.formDialogText`, `.formDialog .formDialogText::after`, `.formDialogWide`, `.formDialogWide .formDialogText::after`, `.formDialogSplitUp`, `.formDialogSplitDown`, `.formDialogTextHalfDownShift`, `.bg-color-change-invalid`, `.color-change-invalid`, `.color-change-valid`

> [!IMPORTANT]
> Note: when adding more visual functionality to the forms. Remember to make the CSS classes reusable as much as possible and to verify all forms when changing any of the existing reusable CSS classes. In cases where too specific style changes are needed, a `.[form_id]Dialog` class should be made, which also can be used to redefine child classes without conflict, for example `.formDialog .formDialogText::after` and `.formDialogWide .formDialogText::after` are completely different elements. The same solution can be used for the classes `.formBody` and `.formFooter` to new `.[form_id]formBody` and `.[form_id]formFooter` if wider changes are required.

### Code examples
An input field that needs error checking requires method calls to validate the form. Currently, `onkeyup`, `onchange`, or `onblur` are used as listeners to call methods. `onmousehover` is usable for the submit button if required. The form needs to be validated all at once to ensure that the submit button does not accidentally *enable* on a false positive. Usually, some input fields are connected and can conflict with each other.

```html
<input onkeyup="quickValidateForm('editSection', 'saveBtn')">...</input>
...
//case of a single input field in the form
<input class='textinput' onkeyup="validateMOTD('motd','dialog51', 'dialog52', 'submitMotd')" type='text' id='motd' [...]/>
```
`quickValidateForm` covers validation of the available information the client holds and is redundant with `validateForm`. Within `quickValidateForm`, each element has to return *true* for the button to retain its enabled state.
```javascript
//Example code cutouts. 
//In this case 'editSection' becomes formid and the 'saveBtn' becomes saveButton
//Each forms have a crucial Id to identify which fields should be present.
const formContainer = document.getElementById(formid); 
//All input types within the form with the class 'validate' can be queried into an array.
const inputs = formContainer.querySelectorAll("input.validate");
const saveButton = document.getElementById(submitButton);
inputs.forEach(input => {
		if(elementIsValid(input)) {
			numberOfValidInputs++;
		}
	});
//'disabled' is a tag that changes functionality and CSS properties
saveButton.disabled = numberOfValidInputs === inputs.length
```
Validation for text will be using RegEx or Regular Expressions. Each text input will have to be tested against regex using the `match` method which can be used as a boolean. Regex can become very complex depending on what rules you need for your texts. Would recommend this comprehensive [howto](https://www3.ntu.edu.sg/home/ehchua/programming/howto/Regexe.html).
```javascript
//Example code cutouts
// element = induvidual input fields

//RegEx dictionary
const regex = {
   coursename: /^[A-ZÅÄÖa-zåäö]+( ?(- ?)?[A-ZÅÄÖa-zåäö]+)*$/,
   coursecode: /^[a-zA-Z]{2}\d{3}[a-zA-Z]{1}$/,
   courseGitURL: /^(https?:\/\/)?(github)(\.com\/)([\w-]*\/)([\w-]+)$/
};
...
if (element.value.match(regex[element.name])) { /*[case 'valid' actions]*/ return true; }
else { /*[case 'invalid' actions]*/ return false;}

... // or something simple: 0-50 char limit.
if (element.value.match(/^.{0,50}$/) { /*[case 'valid' actions]*/ return true; }
else { /*[case 'invalid' actions]*/ return false;}
```
Each element should have a corresponding action when given bad data, which changes style by convention and brings up the correct dialog message.
Currently, the built-in jQuery methods `fadeIn()` and `fadeOut()` are used to animate the dialog elements appearing. The input elements can change their CSS through the method `classList.add("")` and `classList.remove("")` or, if necessary, be changed manually.
```javascript
//Example code cutouts

//Remove neutral tag when element is assessed.
element.classList.remove("color-change-neutral");
//Clear the animation que.
$(messageElement).stop(true, true);

//Case: Invalid
$(errorMsg).fadeIn();
element.classList.add("color-change-invalid");
element.classList.remove("color-change-valid");
//Case: Valid
$(errorMsg).fadeOut();
element.classList.remove("color-change-invalid");
element.classList.add("color-change-valid");
//Case: empty and optional
$(errorMsg).fadeOut();
element.classList.add("color-change-neutral");
element.classList.remove("color-change-invalid");
element.classList.remove("color-change-valid");
```

## Third line errors are the ones detected and returned by the server.
<img align="left" width="30%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/701e046f-1761-4ac7-b7bd-624e4a8a6b7b" alt="Server side error response light 1" title="'loginBox' in courseed.php">

### Error view
* Currently, the server-side errors are viewed under the footer.
* Most server errors are not caught before leaving or reloading the page, which means that there are usually no errors viewed under the footer.

| General name| classes | Hex Color light dark | other main visual elements |
|---|---|:---|---|
| Footer text | none | ${\color{#c75050}███}$ `#c75050`| |

<br><br><br>

## Currently known popup forms on LenaSYS
Last assessment:  (2024-05-22)
| Name| file| id | status |
|---|---|---|---|
| login | courseed.php | loginBox | 👍 |
| logout | navheader.php | logoutBox | 👍 |
| Edit server settings | courseed.php | editSettings | 👍 |
| Edit course | courseed.php | editCourse | 👍 |
| New course | courseed.php | newCourse | 👍 |
| Edit section | sectioned.php | editSection | Student Feedback Question missing error handling |
| New course version | sectioned.php | newCourseVersion | 👍 |
| Edit course version | sectioned.php | editCourseVersion | 👍 |
| Github Moment | sectioned.php | gitHubBox| 👍 |
| Choose Template | sectioned.php | gitHubTemplate| No fade in function. |
| Edit dugga | duggaed.php | editDugga | Dark mode is not fully implemented |
| Create User | accessed.php | createUser | slight visual adjustments needed, Button does not get disabled on error |
| Add User | accessed.php | addUser | slight visual adjustments needed, Button does not get disabled on error |
| Remove User | accessed.php | removeUser | No first-line/active validation present |
| Choose Template | codeviewer.php | chooseTemplateContainer | 👍 |
| Add file | fileed.php | addFile| No first-line/active validation present |