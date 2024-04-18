# GUI standard for form and error interaction.
## Conventional looking popup form
<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/e94ee086-8b69-44e2-8bb3-036a545a10d3" alt="Standard looking form"> 

* Should be made of a header body and footer. 
<br> - Header only contains title and exit button.
<br> - The body contains all the fillable form elements.
<br> - The footer contains the main submit/continue/cancel buttons.

* Uses the class `inputwrapper` for each new element to the body.
<br> - Each element should contain a short text based explanation either as a span or inside the input element.
<br> - Each element that can be wrong should include an error dialog.

* Have a fixed minimal width of 200px and should not exceed 80% of vertical screenspace.

* Pressing outside the box, ESC button, on the full red X square or on a custom cancel button closes the popup form.

| General name| classes | Hex Color light dark | + |
|---|---|:---|---|
| Container background | `loginBoxContainer` | ${\color{#00000099}███}$ `#00000099` | transparent layer over the site |
| Main box | `loginBox` `DarkModeBackgrounds` `DarkModeText` | ${\color{#ccc}███}$ `--color-background-2` `#ccc`,<br>${\color{#121212}███}$ `--color-background` `#121212`| Border 2px, ${\color{#999}█}$`#999`; Shadow; padding 4px; |
| Box Header | `loginBoxheader` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` ||
| Exit | `cursorPointer` (`loginBoxheader` div) | ${\color{#c75050}███}$ `#c75050` ||
| Main button | `submit-button` | ${\color{#614875}███}$ `--color-primary` `#614875`,<br> ${\color{#432a5a}███}$ `--color-primary` `#432a5a` | has a `:disabled` extension with 0.3 opacity |
| Input field | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`,<br> ${\color{#000}███}$ `#000` | text color ${\color{#202020}█}$`#202020`, ${\color{#fff}█}$`#fff`



# Error handling standards
## Conventional looking error messages
<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/eb514b39-ae41-448d-bebe-f2e56d28bfe2" alt="Standard looking error response light 1">
<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/84320ae3-be1e-4bc5-a86d-e5ed50b9c118" alt="Standard looking error response light 2">
<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/78224ce0-b852-458c-9c74-0ed728916f84" alt="Standard looking error response light 3">

<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/2bcf8aaa-d22b-4d02-aace-458621b9e15e" alt="Standard looking error response dark">
<img align="left" width="50%" src="https://github.com/HGustavs/LenaSYS/assets/102598258/ef3b3d13-69d9-4c40-8d82-4e570db436ce" alt="Standard looking error response dark 2">

* Basic error checking per keystroke should be available to reduce giving the server obvious unnecessary bad data.
<br> - The save/submit/continue button should be faded out and be disabled if bad input is detected.

* Each error should be obvious and explained with a dialog element pointing at the specific input element it is referring.
<br> - The dialog box should fade in and the element should turn red.

* The error dialog should not block view other elements irrelevant of the field with the error.
<br> - The main box does not show the error dialog outside itself which means that the error dialog have to be fit inside.
<br> - If the input fields cover more than half the width, then the dialog should be put below the section.
<br> - It should be possible to have multiple error dialogs when required.

| General name| classes | Hex Color light dark | + |
|---|---|:---|---|
| Input field neutral | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`, <br>${\color{#000}███}$ `#000` ||
| Input field error | `textinput` (usually custom class per type) | ${\color{#ff5577}███}$ `#ff5577`|Border 2px ${\color{#e54}█}$`#e54` |
| Input field success | `textinput` (usually custom class per type) | ${\color{#fff}███}$ `#fff`, <br>${\color{#000}███}$ `#000` | Border 2px ${\color{#338833}█}$`#338833`|
| error dialog | `formDialog` | ${\color{#fff}███}$ `#fff`,<br> ${\color{#000}███}$ `#000` | contains an `::after` element that should be placed pointing at input field |
| arrow | `formDialog::after` | ${\color{#fff}███}$ `#fff`,<br> ${\color{#000}███}$ `#000` | should be placed next to error |