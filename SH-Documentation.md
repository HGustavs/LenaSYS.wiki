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