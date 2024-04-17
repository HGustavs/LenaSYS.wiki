# GUI standard for form and error interaction.
## Standard looking popup form
<img align="left" src="https://github.com/HGustavs/LenaSYS/assets/102598258/7f55c249-d727-4c22-937e-d556451fb698" alt="Standard looking form"> 

* Is made of a header body and footer. 
  - Header only cointains title and exit button
  - The body contains all the fillable form elements
  - The footer contains the main submit/continue/cancel buttons.

* Uses the class `inputwrapper` for each new element to the body.
  - Each element should contain a short text based explanation either as a span or inside the input element
  - Each element that can be wrong should include a error popup.

* Have a fixed minimal width of 200px and should not exceed 80% of vertical screenspace.

* Pressing outside the box, on the full red X square or on a custom cancel button closes the popup form.

| General name| classes | Color light dark | hex light,dark | Note |
|---|---|---|---|---|
| Container background | `loginBoxContainer` | $${\color{#00000099}███}$$ | #00000099 ||
| Main box | `loginBox` `DarkModeBackgrounds` `DarkModeText` | $${\color{#ccc}███}$$ $${\color{#121212}███}$$ | --color-background-2 #ccc, --color-background: #121212| Uses border and shadow |
| Box Header | `loginBoxheader` | $${\color{#614875}███}$$ $${\color{#432a5a}███}$$ | --color-primary: #614875,#432a5a ||
| Exit | `cursorPointer` (`loginBoxheader` div) | $${\color{#c75050}███}$$ | #c75050 ||
| Main button| `submit-button` | $${\color{#614875}███}$$ $${\color{#432a5a}███}$$ | --color-primary: #614875,#432a5a ||

# Error handling standards
## Standard looking error messages
<img align="left" src="https://github.com/HGustavs/LenaSYS/assets/102598258/eb514b39-ae41-448d-bebe-f2e56d28bfe2" alt="Standard looking error response">

* Uses the class `inputwrapper` for each new element to the form.

* Have a fixed minimal width of 200px and should not exceed 80% of vertical screenspace.

* 

* 
