# contribution.js and contibution.php
## The purpose of both files together
These two files are intended to be used by writing the web address http://localhost/LenaSYS/DuggaSys/contribution.php for local testing. This requires having the DBF BGHdata_2021_05 or you can't use localhost. Or by using the web address http://project-g3.webug.his.se//DuggaSys/contribution.php for accessing the server version. This (of course) requires the server to be online (as of 2022-04-13 the server option does not work.). Contribution displays a bunch of graphs and data over who has contributed what to the code (as of 2022-04-13 this does not work and only reads a series of example values collected in 2019.). These graphs include a line chart, bar chart and graph (bar chart and graph currently don't work.). All of witch display how many comments, commits, issues and general contributions every week. One graph that displays the individual contributions of every gitHub account. One that displays the contributions of the entire group for the entire course, and one that currently (2022-04-13)does nothing. 

## Contents of contribution.php
Very simple html database storage. Very short.

## Contents of contribution.js
Uses lots and lots of "str += PHPCode" to meticulously write the php declarations for every graph and chart. 

### function returnedSection(data)
This function is the main function of the file and starts the rest of the file. It does two things, first some setup that is not entirely understood (update me). Secondly and more importantly it calls the main functions for creating the various graphs/diagrams.

It calls the following functions to draw graphs/diagrams:

renderCircleDiagram(data);

createAllRankTable(data);

createRankTable(data);

createGitHubcontributionTable(data);

toggleAfterLocalStorage(data);

createTimeSheetTable(data);

renderBarDiagram(data);

renderLineDiagram(data);

renderCircleDiagram(data);

renderCommits(data);

### function createGitHubcontributionTable(data)
This function renders the contribution table. Why it's named with GitHub is unknown it does not appear to be specifically related to GitHub. Can't find anything about it on GitHub so it seams we (previous class) made it. 

In order to modify what columns are in the table you must write a column name in "_tblhead: {}_" and in "_var colOrder = []_". Name in "_tblhead: {}_" can use space but "_var colOrder = []_" can't use space. The order that your name is placed in determines the order that it will have on the rendered graph. This will create a new column but every cell other than the header will be empty. The name in the header is the name you wrote in "_tblhead: {}_". In order to fill the cell you must edit renderCellForghContibTable(). More on this in function renderCellForghContibTable(col, celldata, cellid).

### function renderCellForghContibTable(col, celldata, cellid)
This function renders the individual cells in the Contribution table. It is called once for every cell in the contribution table (except headers) It uses a series of "_if else_" statements to determine what column the cell is in. Then these "_if else_" statements contain code that writes to the cell with a series of str php code. If you want to add columns to the contribution table first follow instructions in function createGitHubcontributionTable(data). Then write a new "_if else_" statement amongst the previous ones in renderCellForghContibTable it should read "_(col == "nameWritenIncolOrder")_". Then write what you want to be written in your cell as a str php statement.

### function getHolidays(date) 
This function returns a static list containing all holidays of the year from 2022 to 2025. It also has some holidays in 2019 purely for testing purposes. These should be kept for as long as the year in BGHdata_2021_05 is not altered. You need to manually edit the code to update the list after 2025 otherwise there will not be any more holidays. 

### function getMidsummer(date)
Parameter current date. return value the date of midsummer this year. Currently not used (as of 2022-04-19).

### function getAscensionDay(easterDate)
Parameter date of Easter this year. return value the date of ascension day this year. Currently not used (as of 2022-04-19).

### function getEasterMonday(easterDate)
Parameter date of Easter this year. return value the date of Easter Monday this year. Currently not used (as of 2022-04-19).

### function getGoodFriday(easterDate)
Parameter date of Easter this year. return value the date of good Friday this year. Currently not used (as of 2022-04-19).

### function getEaster(date)
Parameter the current date. return value the date of good Easter this year. Currently not used (as of 2022-04-19).



