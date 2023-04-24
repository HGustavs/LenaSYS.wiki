Issue was created to fill this with relevant documentation for github integration 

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