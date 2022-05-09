This is documentation related to issue [New install script #12058](https://github.com/HGustavs/LenaSYS/issues/12058).


# Connections
> install.php links to both install_entry.js and install_defer.js.
> <br><br> install_entry.js
> <br><br> install_defer.js handles the navigation through the installation pages having control over things such as that the user can not go to the next step in the process if not all forced input fileds contains entered information.



# install.php

## cdirname
> **Use:** Creates a new path where all windows '\\' has been changed to unix '/'. Used to know where the file should be put and adds the value of variable $pulFileHere.
> <br><br>**Param:** <ul><li> `$path` holds a `String` with the path </li><li> and `$level` contains an `int` for how many levels the path has to lenasys. </li></ul>
> <br>**Returns:** The directory path of installation to be used.
> <br><br>**Example of use:**  `$putFileHere = cdirname(getcwd(), 2);`

## isPermissionsSat
> **Use:** Checks if permissions (file owner and group) have been specified / entered.
> <br><br>**Param:** `$crntFilePath` which contains the directory path.
> <br><br>**Returns:** `bool` which is false if directory could not be created or if the directory has been removed while true otherwise.
> <br><br>**Example of use:** `isPermissionsSat($putFileHere)`

## getUsername
> **Use:** Used to set value of `$username`.
> <br><br>**Param:** `$currentPath` is used to get username from the path.
> <br><br>**Returns:** A username or null.
> <br><br>**Example of use:** `$username = getUsername($putFileHere);`

## updateProgressBar
> **Use:** To update the progress bar for each sstep of installation completed.
> <br><br>**Param:** <ul><li> `$cSteps` holds the number of total steps to be completed </li><li> `$tSteps` holds the number of the completed steps </li></ul>
> <br>**Returns:** -
> <br><br>**Example of use:** `updateProgressBar($completedSteps, $totalSteps);`

## isAllCredentialsFilled
> **Use:** Checks if all credentials are filled out on the first page of the installer.
> <br><br>**Param:** -
> <br><br>**Returns:** `bool` which return false if information is missing and true in all other cases.
> <br><br>**Example of use:** `$isAllCredentialsFilled = isAllCredentialsFilled();`

## deleteUser
> **Use:** Deletes / overwrites a user from the mysql.user database if the user already exists.
> <br><br>**Param:** <ul><li> `$connection` contains the mysql host serverName, the root user and the root password </li><li> `$username` contains the username. </li></ul>
> <br>**Returns:** -
> <br><br>**Example of use:** `deleteUser($connection, $username);`

## deleteDatabase
> **Use:** Deletes / drop database to be able to overwrite the old one.
> <br><br>**Param:** <ul><li> `$connection` contains the mysql host serverName, the root user and the root password </li><li> `$databaseName` is the entered name of the database. </li></ul>
> <br>**Returns:** -
> <br><br>**Example of use:** `deleteDatabase($connection, $databaseName);`

## getInstallDirectory
> **Use:** Used to get the path and redirect the user to the installation.
> <br><br>**Param:** -
> <br><br>**Returns:** The path to the installation.
> <br><br>**Example of use:** `$lenaInstall = getInstallDirectory();`

## addTestData
> **Use:** Adds testdata from a specified file.
> <br><br>**Param:** <ul><li> `$file` contains the sql filename without the file ending (.sql) </li><li> `$connection` contains the mysql host serverName, the root user and the root password </li></ul>
> <br>**Returns:** - 
> <br><br>**Example of use:** `addTestData("testdata", $connection);`

## copyTestFiles
> **Use:** Used to copy test files.
> <br><br>**Param:** <ul><li> `$fromDir` contains the directory where the files are from </li><li> `$destDir` contains the destination directory </li></ul>
> <br>**Returns:** -
> <br><br>**Example of use:** `copyTestFiles("{$putFileHere}/install/courses/1/", "{$putFileHere}/courses/1/");`







# install_entry.js

## jsUpdateProgressBar
> **Use:** Updates the install progress bar
>
> **Params:** 
>
> * `tSteps` holds an `int` used to track the amount of total stepand
> * `cSteps` holds an `int` used to track the amount of steps completed
>
> **Returns:** -
>
> **Example of use:**  `jsUpdateProgressBar(totalSteps, completedSteps);`

## setPermissionModalText
> **Use:** Function to set the text of the permission-modal
>
> **Param:** 
>
> * `fOwner` holds an `String` which identifies the owner 
> * `fFilePath` holds an `String` which identifes the file path 
> *  `fOperatingSystem` holds a `String` which identifies the operative system
> 
> **Returns:** -
>
> **Example of use:**  `setPermissionModalText(fOwner, fFilePath, fOperatingSystem)`


## getPermissionModalText
> **Use:** Function to get o/s-specific text. Called by setPermissionModalText
>
> **Param:** 
>
> * `fOwner` holds an `String` which identifies the owner 
> * `fFilePath` holds an `String` which identifes the file path 
> *  `fOperatingSystem` holds a `String` which identifies the operative system
> 
> **Returns:** `permissionModalText` which conatians info which is shown in the "--READ THIS BEFORE YOU START--" box
>
> <img src="https://user-images.githubusercontent.com/81626616/167121567-2cc45a28-c190-4e38-b4eb-a4762f6ec6bd.png" width="523px"> <br>
> **Example of use:**  `setPermissionModalText(fOwner, fFilePath, fOperatingSystem);`

## setFirstPermissionText
> **Use:** Sets the the first text for permission-modal, called by getPermissionModalText() (using fp os not own)
>
> **Param:** 
>
> * `fFilePath` holds an `String` which identifes the file path 
> *  `fOperatingSystem` holds a `String` which identifies the operative system
> 
> **Returns:** `firstText` which conatians the first row of text in the "--READ THIS BEFORE YOU START--" box
> <img src="https://user-images.githubusercontent.com/81626616/167124675-9ce77940-c090-4d1d-b51e-a4a8573ae12a.png" width="523px"> <br>
> **Example of use:**  `setFirstPermissionText(fOperatingSystem)`

## setSecondPermissionText
> **Use:** Sets the the second text for permission-modal, called by getPermissionModalText() (using fp os not own)
>
> **Param:** 
>
> * `fFilePath` holds an `String` which identifes the file path 
> *  `fOperatingSystem` holds a `String` which identifies the operative system
> 
> **Returns:** `secondText` which conatians the last row of text in the "--READ THIS BEFORE YOU START--" box
> <img src="https://user-images.githubusercontent.com/81626616/167126383-d0322541-58d4-4b38-815d-75e4e3d260df.png" width="523px"> <br> 
> **Example of use:**  `setSecondPermissionText(fOperatingSystem, fFilePath)`

## selectText
> **Use:** Function to select and copy text inside code boxes at end of installation.
>
> **Param:** 
>
> * `containerid` holds an `String` which identifes the codebox used to copy code
> 
> **Returns:** -
>
> **Example of use:**  `selectText(containerid)`

## hideCopiedAgain
> **Use:** Hide 'copied' text, used by selectText()
>
> **Param:** 
>
> * `text` holds an `String` which identifes the codebox used to copy code
> 
> **Returns:** -
>
> **Example of use:**  `hideCopiedAgain(text)`

## toggleInstallationProgress
> **Use:** Hide 'copied' text, used by selectText()
>
> **Param:** -
> 
> **Returns:** -
>
> **Example of use:**  `toggleInstallationProgress()`


# install_defer.js
`install_defer.js` handles the navigation through the installation pages and what user integration leads to what information and steps. Controls things such as that the user can not go to the next step in the process if not all forced input fileds contains entered information.

## onclick (`showHideButton`)
> **Use:** Calls function `toggleInstallationProgress()` if button is clicked. See [LINK to `ìnstall_entry.js`] for more info.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (`btn`)
> **Use:** Used to show and hide te the permission button.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## haveRead
> **Use:** Used to set the value of variable `modalRead` and is called by function `getPermissionModalText`(in file install_entry.js; see [LINK to `ìnstall_entry.js`] for more info).
> <br><br>**Param:** `isTrue` return true if the parameter has been set to true in the call and vice versa.
> <br><br>**Returns:** -
> <br><br>**Example of use:** `haveRead(true)` (example from ìnstall_entry.js)

## focusTheRightBox
> **Use:** Ensures that the right html element is referenced when interacting with it (such as check boxes, input fileds, etc.).
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** `focusTheRightBox();`

## onclick (`leftArrow`)
> **Use:** Handles the left navigation arrow on all pages. The value of variable `leftArrow` is fetched from file `install.php` and is a `div` with an id called "leftArrow". When the `div` in file `install.php` is clicked the event is detected using the JS event handler "onclick" in file `install_defer.js`. The function sets a new value of variable `previousInputPage` (containing the page to be displayed) and calls the functions `updateInputPage` and `focusTheRightBox` (as long as it's *not* the first page of installation).
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** - (is a JS event handler)

## onclick (`rightArrow`)
> **Use:** Handles the right navigation arrow on all pages. The value of variable `rightArrow` is fetched from file `install.php` and is a `div` with an id called "rightArrow". When the `div` in file `install.php` is clicked the event is detected using the JS event handler "onclick" in file `install_defer.js`. The user is only sent to the next page if all forced fileds on the current page have been filled out. it's only the installations' first and second page that has forced fileds to be filled out and therefore only those two pages are checked before sending the user to the next page.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## ready > keydown
> **Use:** Allowing the user to submit form using the enter key.
> <br><br>**Param:** -
> <br><br>**Returns:** - 
> <br><br>**Example of use:** -

## document.addEventListener (`keyCode === 13`)
> **Use:** Allows user to navigate to the next page by pressing enter. If not all forced fileds are entered styling is applied to the elements missing information and the user is denied continuance.
> <br><br>**Param:** <ul><li>`"keydown"` is a string which states what event type to listen to, in this case "if key is pressed down"</li><li>`function(e)` receives a notification if the enter key is pressed down and allows the code for the specific event type to run.</li></ul>
> <br><br>**Returns:** -
> <br><br>**Example of use:** -

## updateInputPage
> **Use:** Swapping form / input page and hiding left or right arrow depending on which page the user is currently on. 
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** `updateInputPage()`

## hideInputPage
> **Use:** Used by function `updateInputPage` where its' purpose is to hide the current form / input page.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** `hideInputPage();`

## showInputPage
> **Use:** Used by function `updateInputPage` where its' purpose is to display a new page by sliding it in.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** `window.setTimeout(showInputPage,500);`

## onclick (`span`)
> **Use:** Closes the modal when the user clicks the `span`-element.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (`window`)
> **Use:** Closes any modal with class "modal" when the user clicks anywhere outside of the modal.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (`postInstallModalClose`) (?)
> **Use:** 
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (`postInstallModalClose`, `window`)
> **Use:** Closes the modal which shows after the installation when user clicks anywhere outside of the modal.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (`writeOver1`)
> **Use:** Runs function `focusTheRightBox` when the first box (box with id "writeOver1" in install.php) is checked.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)
<br> ![image](https://user-images.githubusercontent.com/81631818/167350444-8c2d6feb-d337-4fed-a0b1-ccfd437aa105.png)

## onclick (`writeOver2`)
> **Use:** Runs function `focusTheRightBox` when the second box (box with id "writeOver1" in install.php) is checked.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## fillDBchange
> **Use:** Hides the boxes to check when the "testdata" box (string displayed is next to this box is "Create new database.") is un-checked.
> <br><br>**Param:** `checkbox` is the "testdata box".
> <br><br>**Returns:** -
> <br><br>**Example of use:** -

## createDBchange
> **Use:** Shows the boxes to check when the "testdata" box (string displayed is next to this box is "Create new database.") is checked.
> <br><br>**Param:** `checkbox` is the "testdata box".
> <br><br>**Returns:** -
> <br><br>**Example of use:** -