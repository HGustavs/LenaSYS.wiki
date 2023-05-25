Link to the documentation template: [Template Markdown](https://github.com/HGustavs/LenaSYS/blob/master/github_integration_doc_template.md)

## Overview

lorem

## Contents

#### Integration
* [Create New Course](#create-new-course)
* [Download Github Repo in Course](#download-github-repo-in-course)
* [Update Github URL in Course](#update-github-url-in-course)
* [Fetch Github Repo](#fetch-github-repo)
* Update moment
* [Create and Update Code-examples](#Create-and-Update-Code-examples-from-the-selected-Github-folder)

#### SQLite
* [Tables and columns](#tables-and-columns)

#### Markdown 
* 

***

## Integration

### Create New Course

When a new course is created with a github URL, the function fetchLatestCommit in courseed.js runs. 

#### fetchLatestCommit()

fetchLatestCommit takes the URL inserted by the user and sends it with a POST to gitcommitService.php. As an action it sends the value [getCourseID](#getcourseid). There are also error functions that will notify the user if the POST would be unsuccessful.

The URL is then sent to gitcommitService.php, which receives the URL and the action value to call the function [getCourseID](#getcourseid). 

#### getCourseID()

getCourseID starts by selecting the course id from the course that was recently created and added into the MySQL database. To find this the query uses the URL that was sent to gitcommitService.php. To make this query we have to bind the parameters (the URL). But because of the way the URL is handled in MySQL databases we first have to translate it by changing all the “/” signs to “& #47;” (without spaces). This way the query will be able to find a match in the database and select the requested course id. The course id is then saved in a variable.

It then checks if the course id is valid. If it is, it then sends the course id and the URL to the SQLite database with the function [insertIntoSQLite](#insertintosqlite). If both values are not valid, it will display error messages. 

#### insertIntoSQLite()

insertIntoSQLite takes the course id, URL and latest commit and inserts them into the table gitRepos in the SQLite database. If this fails an error message will be displayed.

It also calls the bfs function in gitfetchService with the option parameter "REFRESH" to get all of the metadata for the course.

### Download Github Repo in Course
> *Note: All the functions in this are called "refresh" instead of download because the functionality was changed partway through the process.*

To refresh a course, you press the refresh button in the navbar at the top of a course page (or in the hamburger menu). On click, the function refreshGithubRepo runs in sectioned.js. This takes the course id and the current user and sends it to gitcommitService.php. If the POST fails, error messages are shown.

#### refreshCheck()

refreshCheck in gitcommitService.php starts by defining two deadlines in seconds, one short (5 minutes) and one long (10 minutes). **Note: The global variables for these deadlines are located at the top of the gitcommitService.php file.** It then selects the time the course last got updated from the MySQL database, by using the course ID. It takes the current time as a Unix timestamp and saves it as a variable, then uses the time returned from the database and converts that to a Unix timestamp as well. 

If the user received from sectioned.js is a superuser, it then takes the current time minus the updated time and checks if it's less than the short deadline. If it returns true, the user is notified that too little time has passed between downloads. Otherwise, the functions [newUpdateTime](#newupdatetime) and [refreshGithubRepo](#refreshgithubrepo) are called.

If the user isn't a superuser, it checks if the times are more than the long deadline instead. If this returns true, the functions [newUpdateTime](#newupdatetime) and [refreshGithubRepo](#refreshgithubrepo) are called. Otherwise, the user is notified that too little time has passed between downloads.

#### newUpdateTime()

newUpdateTime takes the current time and the course ID. It then translates the current time from a Unix timestamp into a date-time format ("Y-m-d H:i:s"). It then updates the MySQL database with the current time as the new updated time, for the current course.

#### refreshGithubRepo()

In gitcommitService.php the function refreshGithubRepo (same name as the one in sectioned.js) is called. This function starts by calling the function [clearGitFiles](#cleargitfiles), to clear the gitFiles table in the SQLite database. Then it selects the last commit and the URL from table gitRepos in the SQLite database, using the course id. The commit and the URL are then saved as variables. If both of these are valid, the function [getCommit](#getcommit) is called, saving the latest commit made for that URL. Then the last commit (selected from the database) and the latest commit (taken from the github URL) are compared. If they are the same, the course does not need to be updated, and an alert is shown to the user.

If they are not the same, the latest commit is saved to gitRepos into the SQLite database, overwriting the previous last commit. Then the function bfs in gitfetchService.php is called, with the option parameter "DOWNLOAD" to get the metadata and download all of the files for the course.

#### getCommit()

The getCommit function uses php DomDocument to get the file contents from the URL. It then looks through the entire file, searching for all elements that are of the type <a>. For each of these elements, it gets the class attribute and then compares it with a specified class name. **Note: If the HTML structure changes on github.com, this needs to be updated as well, or the code will break.** If there’s a match, it gets the href attribute and saves it as a variable. This is a link that contains the number of the latest commit made in the repo.

If the value is valid, a part of the link is replaced (using a regex) with nothing. This is because we only want to save the numbers and letters that represent the latest commit, not the rest of the link. This value is then returned.  

### Update Github URL in Course

To update a github URL, press the cogwheel icon next to the coursename on the homepage (courseed.php) and enter the new URL. 

When a course is updated with a new Github URL, through the edit course window, the function [updateGithubRepo](#updategithubrepo----in-courseedjs) in courseed.js runs.

#### updateGithubRepo() <-- In courseed.js

updateGithubRepo takes the URL and the course id inserted by the user and sends it with a POST to gitcommitService.php. As an action it sends the value "updateGithubRepo". There are also error functions that will notify the user if the POST would be unsuccessful.

The URL is then sent to gitcommitService.php, which receives the URL, the course id and the action value to call the function [updateGithubRepo](#updategithubrepo----in-gitcommitservicephp)(php).

#### updateGithubRepo() <-- In gitcommitService.php

updateGithubRepo starts by calling the function [clearGitFiles](#cleargitfiles), to clear the gitFiles table in the SQLite database. updateGithubRepo then makes a UPDATE to the gitRepos table in SQLite, changing the last commit and the github URL to the ones sent from the update function in courseed.js.

If the UPDATE was successful, it calls the bfs function in gitfetchService.php with the option parameter "REFRESH".

#### clearGitFiles()

clearGitFiles is run in the function [refreshGithubRepo](#refreshgithubrepo) and [updateGithubRepo](#updategithubrepo----in-gitcommitservicephp)(php), where it takes a course id as a parameter. It simply erases all of the metadata from the table gitFiles in the SQLite database for the row that matches the received course id. 

## SQLite

### Tables and Columns
In this picture every small circle is a coulmn and the big ones are tables:
![](https://user-images.githubusercontent.com/102599614/236859351-088624a4-bd36-4e12-8b5d-4635d922543e.png)

***

## Fetch Github Repo
> *Note: A lot of the references in issues and commentation mentions FetchGithubRepo.php, this was the first name of this file before refactoring was done.*

#### bfs()
bfs() is the primary function that traverses a given GitHub directory using the "Breadth-first search" algorithm. It takes in three different parameters, $url which is the url of the repository in question, $cid which is the course id and $opt which is used to send the parameter "REFRESH" or "DOWNLOAD" depending on what the current use is. Because this is ran against an API-URL, more on that within "getGitHubURL()", we are currently facing a barrier in place regarding how many calls we can do to the API before we get temporarily blocked, within this function exists a long commented out block regarding how to implement a user api key to bypass this barrier. This traversal is done via two arrays, one for URL:s that have been traversed and one for URL:s that are destined to be traversed. Within the actual traversal the underlying functions are called to handle their individual parts, be it downloading files to the web server or inserting the information to a relevant database table. 

#### getIndexFile()
In the beginning of the method bfs(), a function called getIndexFile() is called in order to search if a githubrepo contains a file called "index.txt" at the root of the repo.  The result is saved in a variable called "filesToIgnore". This is done by using curl to the URL of where the index-file should be placed and by checking that the HTTP response code is 200.  If the response code is 200, then the contents of the index-file is retrieved aswell. This file serves the same purpose as a .gitignore file. This file is meant to contain the names of files in the githubrepo, separated by a new line, which is to be filtered out of the download to LenaSys. This method returns an array containing the entries of the index file if it exists, otherwise it returns false. Further down in the method bfs(), depending on the value of the variable "filesToIgnore", it either only downloads files which are not listed in the index-file, otherwise it will simply download all the files in the githubrepo. In bfs(), each file fetched from the githubrepo is crossmatched with the entries of "filesToIgnore" using the php-method "in_array()".
Below is an example of how an index-file should look:

```
Example1.html
File_to_be_ignored.css
Foo.css
```

#### getGitHubURL()
getGitHubURL() uses the explode function to extract the username and repository from a normal GitHub URL, which looks like this _"https://github.com/{username}/{repository}"_ and translate it to an API-URL which looks like this _"https://api.github.com/repos/{username}/{repository}/contents/"_. This is done because the two different URLs is different in structure.

#### insertToFileLink()
insertToFileLink() is ran to feed the fetched data to the "fileLink" SQL table, with an ordinary $pdo we insert the "cid", "name", "path" and "size" data into the table. 

#### insertToMetaData()
insertToMetaData() is ran to feed the fetched data to the "gitFiles" SQLite table, with the same approach as "insertToFileLink()", but here we insert the "cid", "name", "type", "url", "download_url", "sha" and "path" into the table.

#### downloadToWebServer()
downloadToWebServer() is ran to download the individual files from the given GitHub repository to the webserver, here a path is created following the structure of _"LenaSYS/courses/{courseid}/Github/{filename}"_ and inserted here is each file and directory that was traversed within bfs()

## Database

In basic.php there is a function that creates a .db file and writes sqlite code in that same file. That sqlite is used for storing the information from the fetched github repo.
RegEx for markdown

We implemented regex for github markdown style in markdown.js.

## Frontend

We added refresh buttons to courses in sectioned.js. The buttons that are going to be used to re-download the github repo/github files but only the changes that don’t already exist.

## Create course

Added a field when creating a new course where you can add a github link in courseed.php. This link is then sent to gitfetchService.php with the use of a function in courseed.js.

## Linking directory to course moment

To link a chosen downloaded directory folder to the given moment within a course, a dropdown showing all directories within the _"courses/{courseid}/Github"_ path is done, this is fetched using the glob function within PHP and using the course id in the form of $cid that is retrieved via getOPG. After selecting the directory you wish to tie to the moment, a function is ran called "updateGithubDir()"

#### updateGithubDir() 
This function takes in three parameters, a $pdo to create a $query to the database, a $githubDir which is the selected directory to tie to the moment and $lid which is the unique value in the listentries table, where one $lid represents one entry within a course. It then inserts the value of $githubDir into the correct entry in the listentries table.

An issue arose with getting the correct listentries id ($lid) to send from the backend sectioned.js into the frontend sectioned.php, this is solved by having a function ran onClick on the button opening the dropdown to select a directory. This function looks like this

#### getLidFromButton()

This function takes in the $lid parameter as a value and simply puts that value into a hidden submit on the form with the dropdown, to hide the value but be able to use it when calling a $_POST which then sends the $lid into the updateGithubDir() function. 


####


## Create and Update Code-examples from the selected Github folder
### Triggered by the refresh button on moment and the automatic refresh
When the refresh button is pressed the onclick runs the function refreshMoment with a parameter of item['lid']
lid is the lisentriesid for the button.

#### refreshMoment(momentID) sectioned.js
This function calls the createExamples function and is a remenant from an earlier version and this is why createExamples instead could be moved to the onclick. We pass the momentID from the button and value true to the createExamples function.

#### createExamples(momentID, isManual) sectioned.js
This function uses ajax to make a post to sectionedservice.php to CREGITEX with the lid.
lid is the listentries id for that button where the refreshbutton was pressed so the CREGITEX knows wich button/moment was triggered to be updated.
The input parameter is used to tell if the createExamples were triggered manually or automatic and what lid to start the create/update of code-examples from.

#### CREGITEX sectionedservice.php
This will create a codeexample if there is no code example or update a code-example if there is.
An update is divided into three parts and compares what is in the webbserver for the selected moment with what the sqlite db has for information about the github repo.
1. Hide the code-example if all the files related to that code-example is deleted from github and the course is updated with the new github data.
2. Remove the box if a code-example has more than 2 files and one of those files are removed from the new github commit.
3. Add a box if a new file is added to the code-example from the new github commit.
