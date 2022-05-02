# Description

The URL shortener, SH (Shorthand) is used to create shorter URL links for specific courses and assignments by using string identifiers that uniquely match with the course or assignment name. The shortened URL becomes more readable if the string identifier is chosen wisely, instead of long URLs for courses and assignments where too much information is detailed, shorter and more compact links can be used instead.

Course link example: https://project.webug.his.se/DuggaSys/sectioned.php?courseid=1894&coursevers=52432&embed

SH course link example: https://project.webug.his.se/sh/?c=demo

Assignment link example: http://project.webug.his.se/DuggaSys/showDugga.php?courseid=1894&cid=1894&coursevers=52432&did=13&moment=3002&embed

SH assignment link example: https://project.webug.his.se/sh?c=demo&a=3d

SH links use the URL parameters to determine if an SH link should represent a course or assignment. The keys “c” and “a” are used  to represent the string identifiers. When a SH URL is opened and only the key _“c”_ has a value, then the URL represents a **course**. If The SH URL has values for both the keys _“c”_ and _“a”_, then it is considered an **assignment** URL.

Different methods are executed depending on whether the link represents a course or an assignment, the methods **GetCourse** and **CourseAndAssignment** are used, respectively. The difference between the two methods is the number of parameters, SQL queries, returned data from queries and the returned URL.

The SH methods firstly look in a SQL table containing SH identifiers that are currently used. If the input parameters match with an entry in the table and course/assignment data matches, then the method will return the identified URL. If the parameters do not resemble the course/assignment name, the course/assignment data does not match with the SH entry or no SH identifier is found in the SQL table, then it will search the database containing course/assignment data for a new unique course/assignment to be linked with. If there is no matching course/assignment data or more than one resulted query, the method will return an error URL, and delete the SQL entry if there is a related SQL entry in the SH register.
A course/assignment can only be linked to a maximum of one SH URL, If another SH URL is attempted to be registered it will result in an error URL.

## Diagram of SH Methods
![SH Diagram drawio](https://user-images.githubusercontent.com/102609651/166217537-37630973-9a1e-43c3-9a2d-ce9adb67f149.png)

# Testing Instructions

http://project-g2.webug.his.se/install/install.php before testing to reset SQL table for SH URLs. If one of the testing steps is executed wrong then the whole testing procedure for either Course Testing or Assignment Testing, needs to be restarted from the beginning by reinstalling the database with http://project-g2.webug.his.se/install/install.php. FOLLOW EACH STEP CAREFULLY!

## Course Testing:
1.
Create new course

![image](https://user-images.githubusercontent.com/102609651/165761648-668d14e3-33ee-45be-988a-9c4325d33093.png)

Make it public

![image](https://user-images.githubusercontent.com/102609651/165761722-266dbbb2-447e-492b-94f6-d20e75591f00.png)

http://project-g2.webug.his.se/sh/?c=tt
Error 404 (SH identifier has no resembling query)

2. 
http://project-g2.webug.his.se/sh/?c=t
Error 404 (SH identifier is not unique)

3. 
http://project-g2.webug.his.se/sh/?c=testc
TestCourse (New SH identifier created)

4. 
http://project-g2.webug.his.se/sh/?c=testco 
Error 404 (SH identifier already exists)

5. 
http://project-g2.webug.his.se/sh/?c=testc
TestCourse (SH identifier found)

6. 
Change TestCourse name to ChangedCourse

http://project-g2.webug.his.se/sh/?c=testc
Error 404 (SH identifier has no resembling query)

7. 
http://project-g2.webug.his.se/sh/?c=change
ChangeCourse (New SH identifier created)

Create another new course and make it public

![image](https://user-images.githubusercontent.com/102609651/165761777-b2107c6a-c9f6-49b9-a71b-de5471e8e5a4.png)

Edit ChangedCourse name back to TestCourse

http://project-g2.webug.his.se/sh/?c=change
Changed (SH identifier updated)

8. 
Change TestCourse name to ChangedCourse

Create another new courses and make it public

![image](https://user-images.githubusercontent.com/102609651/165761826-f02611c6-6dd9-4f48-94b1-95138a0b0042.png)

Edit Changed name to AnotherCourse

http://project-g2.webug.his.se/sh/?c=change
Error 404 (SH identifier is not unique)

9. 
Edit AnotherCourse and ChangedNewCourse visibility to Hidden

http://project-g2.webug.his.se/sh/?c=change
ChangeCourse (New SH identifier created)

Edit ChangedCourse visibility to Hidden

http://project-g2.webug.his.se/sh/?c=change
Error 404 (SH identifier has no resembling query)

10. 
Edit ChangedCourse visibility to Public

http://project-g2.webug.his.se/sh/?c=change
ChangeCourse (New SH identifier created)

Change ChangedNewCourse visibility to Public

Edit ChangedCourse visibility to Hidden

http://project-g2.webug.his.se/sh/?c=change
ChangedNewCourse (SH identifier updated)

11. 
Edit ChangedCourse visibility to Public

Edit AnotherCourse name to Changed and visibility to Public

Edit ChangedNewCourse visibility to Hidden

http://project-g2.webug.his.se/sh/?c=change
Error 404 (SH identifier is not unique)

## Assignment Testing:
1.
Enter Demo-Course

Create new a new dugga (Test)

Edit the NewTest

![image](https://user-images.githubusercontent.com/102609651/165761909-506f70d4-63bb-490b-82c7-6dca3c3f1b63.png)

http://project-g2.webug.his.se/sh/?c=demo&a=tt
Error 404 (SH identifier has no resembling query)

2.
http://project-g2.webug.his.se/sh/?c=demo&a=t
Error 404 (SH identifier is not unique)

3.
http://project-g2.webug.his.se/sh/?c=demo&a=test
Test Assignment 1 (New SH identifier created)

4.
http://project-g2.webug.his.se/sh/?c=demo&a=test%20a
Error 404 (SH identifier already exists)

5.
http://project-g2.webug.his.se/sh/?c=demo&a=test
Test Assignment 1 (SH identifier found)

6.
Change Test Assignment 1 name to Changed Assignment 1

![image](https://user-images.githubusercontent.com/102609651/165761945-537fb544-e85f-4067-89a2-7cb5aab6128d.png)

http://project-g2.webug.his.se/sh/?c=demo&a=test
Error 404 (SH identifier has no resembling query)

7.
http://project-g2.webug.his.se/sh/?c=demo&a=change
Changed Assignment 1 (New SH identifier created)

Create another new assignment (Test)

Edit the NewTest name to Changed and visibility to Public

Change Changed Assignment 1 name back to Test Assignment 1

http://project-g2.webug.his.se/sh/?c=demo&a=change
Changed (SH identifier updated)

8.
Change Test Assignment 1 name to Changed Assignment 1

Create another new assignment (Test)

Edit the NewTest name to ChangedNewAssignment and visibility to Public

Edit Changed name to AnotherAssignment

http://project-g2.webug.his.se/sh/?c=demo&a=change
Error 404 (SH identifier is not unique)

9.
Edit AnotherAssignment and ChangedNewAssignment visibility to Hidden

http://project-g2.webug.his.se/sh/?c=demo&a=change
Changed Assignment 1 (New SH identifier created)

Edit Changed Assignment 1 visibility to Hidden

http://project-g2.webug.his.se/sh/?c=demo&a=change
Error 404 (SH identifier has no resembling query)

10.
Edit Changed Assignment 1 visibility to Public

http://project-g2.webug.his.se/sh/?c=demo&a=change
Changed Assignment 1 (New SH identifier created)

Change ChangedNewAssignment visibility to Public

Edit Changed Assignment 1 visibility to Hidden

http://project-g2.webug.his.se/sh/?c=demo&a=change
ChangedNewAssignment (SH identifier updated)

11.
Edit Changed Assignment 1 visibility to Public

Edit AnotherAssignment name to Changed and visibility to Public

Edit ChangedNewAssignment visibility to Hidden

http://project-g2.webug.his.se/sh/?c=demo&a=change
Error 404 (SH identifier is not unique)