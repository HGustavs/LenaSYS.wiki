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

## onclick (no. 1)
> **Use:** Calls function `toggleInstallationProgress()` if button is clicked. See [LINK to `ìnstall_entry.js`] for more info.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## onclick (no. 2)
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
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:**

## onclick (no. 3)
> **Use:** Handles the left navigation arrow on all pages. The value of variable `leftArrow` is fetched from file `install.php` and is a `div` with an id called "leftArrow". When the `div` in file `install.php` is clicked the event is detected using the JS event handler "onclick" in file `install_defer.js`. The function sets a new value of variable `previousInputPage` (containing the page to be displayed) and calls the functions `updateInputPage` and `focusTheRightBox` (as long as it's *not* the first page of installation).
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:** - (is a JS event handler)

## onclick (no. 4)
> **Use:** Handles the right navigation arrow on all pages. The value of variable `rightArrow` is fetched from file `install.php` and is a `div` with an id called "rightArrow". When the `div` in file `install.php` is clicked the event is detected using the JS event handler "onclick" in file `install_defer.js`. The user is only sent to the next page if all forced fileds on the current page have been filled out. it's only the installations' first and second page that has forced fileds to be filled out and therefore only those two pages are checked before sending the user to the next page.
> <br><br>**Param:** -
> <br><br>**Returns:** -
> <br><br>**Example of use:**  - (is a JS event handler)

## ready
> **Use:** Allowing the user to submit using the enter key.
> <br><br>**Param:** -
> <br><br>**Returns:** - 
> <br><br>**Example of use:** -

## addEventListener (keydown)
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`

## updateInputPage
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`

## hideInputPage
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`

## showInputPage
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`

on clicks (should be documented?) -------

## fillDBchange
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`

## createDBchange
> **Use:** 
> <br><br>**Param:** `` text
> <br><br>**Returns:** 
> <br><br>**Example of use:** `ex`