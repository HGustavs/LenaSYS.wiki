##  1. Uploading files
The uploading of files is managed through fileed.php wherein three uploading options are provided; _global_, _course local_ and _version specific_.  

![image](https://user-images.githubusercontent.com/81613484/163998841-95cb7529-1076-4f66-a113-022a8f17ebf6.png)
> Image 1: Demonstrates the file upload functionality on LenaSYS and the corresponding code block in fileed.php.


## 2. Database
The database contains a table named _filelink_ which holds all relevant meta-data for the file such as which course it is associated with through courseeed.php, which type of file it is (global, course local or version specific) and the size of the file. It should be noted that none of the file content is held within the database, the database is used to match the filename and check access to local files. 

![image](https://user-images.githubusercontent.com/81613484/164000659-1fd5b8bd-88b9-47ab-aac1-b9d920b34113.png)
> Image 2: Displays the table filelink which holds all relevant meta-data associated with the file.


## 3. Saved files
Files are saved to the database and a local folder.

![image](https://user-images.githubusercontent.com/81613484/164001698-6e17d1d7-4e8f-4ea4-82b6-1349f4f34fa1.png)
> Image 3: Exhibits the local files.

![image](https://user-images.githubusercontent.com/81613484/163999420-d48a2e08-0c53-4ffb-99cb-51d55ae43c03.png)
> Image 4: Exhibits the local folder named _global_.

The locally saved files end up in the `/LenaSYS/courses` folders. These folders contain further folders matching the course ID in the database.

![image](https://user-images.githubusercontent.com/81613484/164001517-e6a095df-963a-47c5-b697-9617314a6b8a.png)
> Image 5: Shows the matching course ID in the database. 

### 3.1 Local files
The current local machine contains files from courses _1_, _2 _and _global_, as seen in image 3.  The folder _global_ will always be fetched from regardless of where the editing is performed (see image 4). As long as the flag, _"isGlobal"_, is set it will automatically be saved in the _global_ folder. If a course does not have a folder before adding a new file to that given course, a local map will be created as well. 

If a _version specific_ course is added, a sub-folder will be created in the course folder, fetched from the coursekeys table.

![image](https://user-images.githubusercontent.com/81613484/164007286-07bfd42e-f068-4e1d-9fbe-2a12cddfde69.png)
> Image 6: Showcases the coursekey table.

![image](https://user-images.githubusercontent.com/81613484/164007420-bbd9ac4b-8924-4862-ac8b-9f1f4154b6f2.png)
> Image 7: Demonstrates through the file path that a new course folder and a version specific folder has been created. 

## 4. Fetching files
When fetching files, a relative local path would be enough, but a SQL query to the database should be made to check permission in terms of course ID and if it is version specific or if it exists at all.


## 5. Deleting files
Deleting files from the fileed.php site works as intended in the database resulting in entries removed from the filelink table. However, it does not delete them from the local machines since JavaScript does not allow it because of security reasons. It should therefor be considered to move these files to a different location to prevent filling up the folder with unwanted older files.


***

_**This wiki refers to the uploading of files into the database and was created through issue #11496.**_






