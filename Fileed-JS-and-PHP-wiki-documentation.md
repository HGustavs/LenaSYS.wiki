# Fileed.php 
**Fileed.php can be reached by pressing the show files icon on a course page (marked red) when logged in as a privileged user such as Toddler**
![Screenshot 2022-04-20 at 13-26-06 Webbprogrammering - DV12G](https://user-images.githubusercontent.com/102533453/164221017-2cb83c2f-956b-4198-b835-473335418b44.png)
Or by using the following link.
`http://localhost/lenasys/DuggaSys/fileed.php?courseid=1&coursename=Webbprogrammering&coursevers=45656`

***

## Important icons
![icons](https://user-images.githubusercontent.com/102533453/164217809-b8d916b9-c8d1-462a-b1eb-3e9dcc4a351d.png)

* Search can search for keywords in any of the tables such as name, extension and date.
* The download button is supposed to download all content into a zip file but it does not appear to work as of writing(2022-04-20).
* The sort buttons sort by file kind such as global, local and all files.
* The pen icon opens the text editor and markdown preview.
* The trashcan icon is the delete button.
***
## Landing page
![landingpage](https://user-images.githubusercontent.com/102533453/164217561-570d01fd-56bd-4224-aba9-5ca6a08b2c1a.png)
An example of what the landing page should look like. If the table is empty there might be a problem with the connection to the database in fileedservice.php
***
## Markdown editor - Pen icon
![editor_and_markdown](https://user-images.githubusercontent.com/102533453/164217738-13e75ff5-a507-4d3d-bf62-b22ddc6b881f.png)
The markdown editor does not work with html, css, js and php files. txt and md files are tested and working.
***
## File upload - Plus icon
![fabBtn](https://user-images.githubusercontent.com/102533453/164218177-2d993677-73cd-4614-b234-de071a0c9465.png)
The options are hidden untill the user hovers over the plus sign. It is possible to hide the plus sign by pressing left ctrl on the keyboard.
***
## File upload area
![upload](https://user-images.githubusercontent.com/102533453/164218137-0de6d203-af54-4aa6-8bdd-2f7babb1bf16.png)
After selecting an option it is possible to upload a file from the users pc to the server if the file has the correct file extension.
***
# Fileed.js
There are a lot of functions inside fileed.js which are responsible for the functionality of the webpage. Below is a list of some of the important functions inside the fileed.js file.


`function returnedFile(data)` - Renders the table, called by AJAXService returned

`function showLinkPopUp(fileKind)` - Is used by the “Add Link” option under the plus icon (fabBtn), used to upload files.

`function showFilePopUp(fileKind)` - Is used by all options except the “Add Link” option under the plus icon (fabBtn), used to upload files.

`function uploadFile(kind)` - Is used to upload a file to a specific place depending on the option selected.

`function close()` - There are multiple close functions which just make the element hidden.

`function validateDummyFile()` - Validates that the filename and extension is valid. used by fileed.php

`function validateForm()` - Validates the file that is going to be uploaded. used by fileed.php

`function renderCell(col, celldata, cellid)` - used to render the elements of a specific cell such as icons and data in fields. Is called by sortableTable.js which is itself made inside returnedFile.

`function preview()` - There are multiple preview functions which are responsible for showing certain elements such as images, code and files.

`function filter()` - There are various functions that in some way filter the data, most of these are properly documented and self explanatory in the code.

`function sort() `- There are multiple functions which sort data after a certain attribute in a column such as date.

`function search() `- There are multiple functions which search for a keyword and only display the matches to those keywords.
***
### File editor functions - markdown, preview file.

`function loadfile(fileUrl, fileNamez, fileKind)` - Is called by pressing the pen icon on a file which doesn’t support markdown (js, html, css, php)in fileed.php. The function uses the AJAXService to load the file.

`function returnFile(data)` - Is called after the AJAX, processes the data updates the Ace and calls editFile(data).

`function saveMarkdown()` - Is called by pressing the save button in the editor. The function saves the data in the editor to the server. 

`function loadPreview(fileUrl, fileName, fileKind)` - Is called when clicking the pen icon on a file that supports markdown (txt, md). Shows the markdown and text editor, calls AJAX to load the content of the file.

`function returnedPreview(data) `- Is called by AJAX, displays the document in the editor. calls updatePreview to update the window.

`function updatePreview(str)` - Is called every time a key is pressed in the input field, updates the preview.
***

This list and explanation of functions isn't extensive, some were skipped since they were quite small or trivial and some are not properly understood or in use thus not documented here.
