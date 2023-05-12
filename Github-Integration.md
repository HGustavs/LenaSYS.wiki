Link to the documentation template: [Template Markdown](https://github.com/HGustavs/LenaSYS/blob/g3-2023-v6/github_integration_doc_template.md)
*This link needs to be changed once the v6 branch has been merged into master!*

## Overview

lorem

## Contents

#### Integration
* [Create New Course](#create-new-course)
* [Refresh Github Repo in Course](#refresh-github-repo-in-course)
* [Update Github URL in Course](#update-github-url-in-course)
* Update moment
* Update code example

#### SQLite
* [Tables and columns](#tables-and-columns)

#### Markdown 
* 

***

## Integration

### Create New Course

When a new course is created with a github URL, the function fetchLatestCommit in courseed.js runs. 

#### fetchLatestCommit()

fetchLatestCommit takes the URL inserted by the user and sends it with a POST to gitcommitService.php. As an action it sends the value getCourseID. There are also error functions that will notify the user if the POST would be unsuccessful.

The URL is then sent to gitcommitService.php, which receives the URL and the action value to call the function getCourseID. 

#### getCourseID()

getCourseID starts by selecting the course id from the course that was recently created and added into the MySQL database. To find this the query uses the URL that was sent to gitcommitService.php. To make this query we have to bind the parameters (the URL). But because of the way the URL is handled in MySQL databases we first have to translate it by changing all the “/” signs to “& #47;” (without spaces). This way the query will be able to find a match in the database and select the requested course id. The course id is then saved in a variable.

It then checks if the course id is valid. If it is, it then sends the course id and the URL to the SQLite database with the function insertIntoSQLite. If both values are not valid, it will display error messages. 

#### insertIntoSQLite()

insertIntoSQLite takes the course id, URL and latest commit and inserts them into the table gitRepos in the SQLite database. If this fails an error message will be displayed.

It also calls the bfs function in FetchGithubRepo with the option parameter "REFRESH" to get all of the metadata for the course.

### Refresh Github Repo in Course

To refresh a course, you press the refresh button in the navbar at the top of a course page. On click, the function refreshGithubRepo runs in sectioned.js. This takes the course id and sends it to gitcommitService.php. If the POST fails, error messages are shown.

#### refreshGithubRepo()

In gitcommitService.php the function refreshGithubRepo (same name as the one in sectioned.js) is called. This function starts by selecting the last commit and the URL from table gitRepos in the SQLite database, using the course id. The commit and the URL are then saved as variables. If both of these are valid, the function [getCommit](#getcommit) is called, saving the latest commit made for that URL. Then the last commit (selected from the database) and the latest commit (taken from the github URL) are compared. If they are the same, the course does not need to be updated, and an alert is shown to the user.

If they are not the same, the latest commit is saved to gitRepos into the SQLite database, overwriting the previous last commit. Then the function bfs in FetchGithubRepo.php is called, with the option parameter "DOWNLOAD" to get the metadata and download all of the files for the course.

#### getCommit()

The getCommit function uses php DomDocument to get the file contents from the URL. It then looks through the entire file, searching for all elements that are of the type <a>. For each of these elements, it gets the class attribute and then compares it with a specified class name. **Note: If the HTML structure changes on github.com, this needs to be updated as well, or the code will break.** If there’s a match, it gets the href attribute and saves it as a variable. This is a link that contains the number of the latest commit made in the repo.

If the value is valid, a part of the link is replaced (using a regex) with nothing. This is because we only want to save the numbers and letters that represent the latest commit, not the rest of the link. This value is then returned.  

### Update Github URL in Course

To update a github URL, press the cogwheel icon next to the coursename on the homepage (courseed.php) and enter the new URL. 

When a course is updated with a new Github URL, through the edit course window, the function updateGithubRepo in courseed.js runs.

#### updateGithubRepo() <-- In courseed.js

updateGithubRepo takes the URL and the course id inserted by the user and sends it with a POST to gitcommitService.php. As an action it sends the value updateGithubRepo. There are also error functions that will notify the user if the POST would be unsuccessful.

The URL is then sent to gitcommitService.php, which receives the URL, the course id and the action value to call the function updateGithubRepo.

#### updateGithubRepo() <-- In gitcommitService.php

updateGithubRepo starts by calling the function [clearGitFiles](#cleargitfiles), to clear the gitFiles table in the SQLite database. updateGithubRepo then makes a UPDATE to the gitRepos table in SQLite, changing the last commit and the github URL to the ones sent from the update function in courseed.js.

If the UPDATE was successful, it calls the bfs function in FetchGithubRepo.php with the option parameter "REFRESH".

#### clearGitFiles()

clearGitFiles is run in the function [updateGithubRepo](#updategithubrepo----in-gitcommitservicephp) above, where it takes a course id as a parameter. It simply erases all of the metadata from the table gitFiles in the SQLite database for the row that matches the received course id. 

## SQLite

### Tables and Columns
In this picture every small circle is a coulmn and the big ones are tables:
![](https://user-images.githubusercontent.com/102599614/236859351-088624a4-bd36-4e12-8b5d-4635d922543e.png)

***

## Fetch

FetchGithubRepo.js and FetchGithubRepo.php is used to fetch data from github. The php file uses a github link to fetch the data. The link is then translated and split up in four parts, the fourth part is then used to create directory for the repo. We use a foreach loop to go through all the directories and files. We create new directories in the loop and store the files in the correct directory. Finally we insert the repo into the sqlite database.

## Database

In basic.php there is a function that creates a .db file and writes sqlite code in that same file. That sqlite is used for storing the information from the fetched github repo.
RegEx for markdown

We implemented regex for github markdown style in markdown.js.

## Frontend

We added refresh buttons to courses in sectioned.js. The buttons that are going to be used to re-download the github repo/github files but only the changes that don’t already exist.

## Create course

Added a field when creating a new course where you can add a github link in courseed.php. This link is then sent to FetchGithubRepo.php with the use of a function in courseed.js.
