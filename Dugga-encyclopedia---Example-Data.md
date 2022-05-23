## Duggas in lenasys
It is possible to check which template a dugga is using by clicking this link as a superuser in sectioned
![intro_link](https://user-images.githubusercontent.com/102533453/168567313-7ad21726-a8e3-4cc2-9bb2-3b8a974ad56b.png)

The templates column in duggaed shows which file a dugga is using.
![intro_duggaed](https://user-images.githubusercontent.com/102533453/168567330-590005ea-8f4e-471f-b662-5b666ef3cffc.png)

***

### List of duggas in _LenaSYS/DuggaSYS/templates_ used by Demo-Course / Webbutveckling - datorgrafik
1. 3d-dugga
2. bit-dugga
3. boxmodell
4. clipping_masking_dugga
5. color-dugga
6. contribution (embeded view of the contribution page)
7. curve-dugga 
8. daily-minutes
9. diagram_dugga (embeded view of the diagram page)
10. dugga1 
11. dugga2
12. dugga3
13. dugga4
14. dugga5
15. dugga6 (no javascript only html file)
16. feedback_dugga
17. generic_dugga_file_receive
18. group-assignment
19. html_css_dugga
20. html_css_dugga_light
21. kryss
22. placeholder_dugga
23. seminar_dugga
24. shapes_dugga
25. transforms-dugga
26. XMLAPI.report1
27. svg-dugga (see Revision 2)

### List of non dugga files in templates - used by Webbprogrammering of type "code"
1. exampledugga, exampledugga1, ...., exampledugga7(most likely the HTML5 example 1-8)
2. JavaScript_Ex1, JavaScript_Ex2, JavaScript_Ex3 
3. PHP-Ex1, PHP-Ex2, PHP-Ex3 
4. Shader_Ex1, Shader_Ex2

### List of duggas not in in use by any course
1. duggaTest (new file VT22)
2. new-assignment (new file VT22)
3. default.js (no real changes to file since 2014. not used anymore from what i can tell, was the js used if it failed to load the correct one)

***

## Dugga showcases
Many duggas are not completly unique. In the case that there are two duggas in one showcase it means that they most likely have a lot of code in common and one of them was created as a split of the other. They aren't exactly the same but for this showcase the functionality mentioned is the same for both of them.


### 3d-dugga & dugga5 (see Revision 2 for updates)
Images are taken from the Demo-Course, 3D Dugga which uses the 3d-dugga template
#### The dugga page view
![3d_dugga](https://user-images.githubusercontent.com/102533453/168563636-7fd16bd7-b6a9-49c0-b045-50bcb3e85b29.png)

Triangle tab.
![3d_dugga_tri](https://user-images.githubusercontent.com/102533453/168563645-5e6bd2a5-5bcf-472a-a020-9bbb99b6d5bc.png)

#### How the dugga can be used
As of writing i can't test the dugga since the box is always black and the console is displaying errors when trying to draw the shape.
#### Parameters
unknown - doesn't work

***

### bit-dugga & dugga1 
Images are taken from Webbutveckling - datorgrafik, Biträkningsdugga 1 which uses the dugga1 template
#### The dugga page view
![bit_page](https://user-images.githubusercontent.com/102533453/168571456-be7e7f50-ff75-43ce-8775-ebbb5ee42738.png)

Dropdown option
![bit_dropdown](https://user-images.githubusercontent.com/102533453/168571464-52e94c92-5f37-48ac-b2a3-3b69c7941941.png)

#### How the dugga can be used
It is possible to click the boxes to change the bits. clicking a 1 will turn it into a 0 and vice versa. The dropdown menu is the hexadecimal representation of the binary number so if you wrote binary 1111 that is hexadecimal F. 
#### Parameters
`INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (3,1,'{\"tal\":\"10\"}','{\"danswer\":\"00002 0 A\"}',NOW(),2);`
userAnswer like
`INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('78','2','1','3','2002',NULL,NULL,'2 97732 2002 01010101 5 5 1366 768 1349 662','2015-01-15 09:12:51',NULL,'97732',NULL,1,0,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','n4nPEAJs','UWbvbEQ','1','2');`
***

### boxmodell (see Revision 2 for updates)
Images are taken from Demo-Course, Boxmodell
#### The dugga page view
![box_page](https://user-images.githubusercontent.com/102533453/168573946-b09bf51c-f43f-402c-87c9-6f35e6fafc45.png)

#### How the dugga can be used
As of writing i can't test the dugga since the the page doesn't load in the elements and the console is displaying errors when trying to.
#### Parameters
unknown

***

### clipping_masking_dugga
Images are taken from Webbutveckling - datorgrafik, Clipping masking testdugga
#### The dugga page view
![clipping_page](https://user-images.githubusercontent.com/102533453/168575024-8343418c-e473-4c07-80fa-c9fbaa2cfcd1.png)

Dropdown selection
![clipping_drop](https://user-images.githubusercontent.com/102533453/168575477-abacd149-6c1f-4451-96cb-2ea2715e1ccd.png)

#### How the dugga can be used
It is possible to draw in the rityta by adding operations from the dropdown
#### Parameters
`INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (23,12,'{\"target\":\"test.png\"}', NOW(),2);`

***

### color-dugga & dugga2 
Images are taken from Webbutveckling - datorgrafik, Färgdugga 1 which uses the dugga2 template 
#### The dugga page view
![color_page](https://user-images.githubusercontent.com/102533453/168578643-3146af68-2497-41a3-af84-3c7a98dfd4bc.png)

Dropdown menu 
![color_dropdown](https://user-images.githubusercontent.com/102533453/168578691-6cba7a46-fd90-484b-896f-737238bae1f3.png)

#### How the dugga can be used
Just like the dropdown for bitdugga it is possible to 
#### Parameters
`INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (7,3,'{\"color\":\"red\",\"colorname\":\"Röd\"}','{Variant}',NOW(),2);`
userAnswer like `INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('72','2','3','7','2005',1,NULL,'2 97732 2005  0 4 0 4 0 0 1366 768 1349 662','2014-05-17 09:12:51','2014-05-18 09:12:51','97732',NULL,4,1,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','RiilHhra','bhjKKUx','3','2');`

***

### curve-dugga & dugga3
Images are taken from Webbutveckling - datorgrafik, linjedugga 2 which uses the dugga3 template 
#### The dugga page view
![curve_page](https://user-images.githubusercontent.com/102533453/168581345-afebb73c-6f20-4352-a788-aba3e14892cf.png)


#### How the dugga can be used
It is possible to draw curves which are either linear, quadratic or cubic. an anchor point can be used to determine the growth and endpoint of the curve. 
#### Parameters
`INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (14,6,'{\"linje\":\"10,30,81 10 20,81 65 10,63 20 30 75 35,19 30 60 75 70 50 35,19 100 10 85 95 45 50,19 40 40 50 40 15 55,63 10 60 10 50,81 20 30\"}','{Variant}',NOW(),2);`

***

### transforms-dugga & dugga4
Images are taken from Webbutveckling - datorgrafik, transformationsdugga 2 which uses the dugga4 template
#### The dugga page view
![transform_page](https://user-images.githubusercontent.com/102533453/168584212-d73cd3df-eb8e-416e-b570-0a4eb8457f09.png)

Dropdown menu
![transform_dropdown](https://user-images.githubusercontent.com/102533453/168584221-d6467632-50fa-4d42-a000-984e2128d6e1.png)

#### How the dugga can be used
It is possible to draw objects using the ritverkyg dropdown menu and adding different operations.
#### Parameters
`INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (15,7,'{\"variant\":\"40 13 7 20 0\"}','{Variant}',NOW(),2);`

***

### generic_dugga_file_receive
Images are taken from Webbutveckling - datorgrafik, Rapport inlämning
#### The dugga page view
![generic_page](https://user-images.githubusercontent.com/102533453/168586121-10e7e401-828c-4577-b993-0e18f88eddcf.png)

#### How the dugga can be used
It is possible to have different types of submissions inside this dugga such as text, pdf and zip. As a superuser it is possible to view student submissions and as a student it is possible make a submission.
#### Parameters
`INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (21,10,'{\"type\":\"md\",\"filelink\":\"minimikrav_m2.md\", \"submissions\":[{\"fieldname\":\"InlPHPDocument\",\"type\":\"pdf\",\"instruction\":\"Your report as a .pdf document.\"},{\"fieldname\":\"InlPHPZip\",\"type\":\"zip\", \"instruction\":\"Zip your project folder and submit the file here.\"}]}', NOW(),2);` 

userAnswer like `INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('13','2','10','21','2016',NULL,NULL,NULL,'2015-05-20 14:50:35',NULL,'97732',NULL,NULL,0,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','U2m95fJX','6j6JmEc','7','0');
INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('14','2','10','21','2016',NULL,NULL,'2 97732 3006 Submitted,T 0 1440 900 1440 738','2015-05-20 14:50:35',NULL,'97732',NULL,NULL,0,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','i4DbRocC','SamXJ4C','3','6');`

submission like `INSERT INTO submission (uid, cid, vers, did, seq, fieldnme, filepath, filename, extension, mime, kind, segment, hash, updtime)
VALUES (216,2,'97732',10,1,'InlPHPDocument','submissions/2/97732/10/Johansson_Maria_a99marjo/','Utbildningsplan_WEBUG','pdf','application/pdf',1,'2016','I1mZIB9O','2018-04-09 14:29:37');
INSERT INTO submission (uid, cid, vers, did, seq, fieldnme, filepath, filename, extension, mime, kind, segment, hash, updtime)
VALUES (216,2,'97732',10,1,'InlPHPZip','submissions/2/97732/10/Johansson_Maria_a99marjo/','coursesyspw.php4','zip','application/zip',1,'2016','EjfSUFBO','2018-04-09 14:29:37');`

IMPORTANT NOTE! The submission and userAnswer will only be linked if they have the same hash as each other. If they don't have the same hash it is impossible to pair them. This example is taken from the code and it does not work.

***

### kryss
Images are taken from Webbutveckling - datorgrafik, frågedugga 1
#### The dugga page view
![kryss_page](https://user-images.githubusercontent.com/102533453/168588257-33360c7a-630e-45cd-ac83-9dfb0fcb2a02.png)


#### How the dugga can be used
This dugga uses the radio input type in order to create a question where a user can pick one out of multiple options. 
#### Parameters
`INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (17,9,'{question\"One byte is equivalent to how many bits?: A\"4: B\"8: C\"16: D\"32}','B',NOW(),2);`
userAnswer like `INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('44','2','9','17','2014',NULL,NULL,'2 97732 2014 17 C,','2018-05-17 10:23:28',NULL,'97732',NULL,NULL,0,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','ZIMTvMH-','H9Fv5xI','3','10');
`

***

### Duggas without a dedicated write up
Not all duggas got a dedicated write up. This is mainly because they are missing functionality or they can't be clearly tested. The ones that could be tested is those belonging to this section of code in testdata.sql. There is another section of code for variants inside demoCourseData.sql which contain the rest of the variants. Those remaining variants mainly use placeholders since there isn't any functionality yet developed for them (not true see Revision 2 below). 
~~~
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (1,1,'{\"tal\":\"2\"}','{"danswer":\"00000010 0 2\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (2,1,'{\"tal\":\"5\"}','{\"danswer\":\"00000101 0 5\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (3,1,'{\"tal\":\"10\"}','{\"danswer\":\"00002 0 A\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (4,2,'{\"tal\":\"25\"}','{\"danswer\":\"00011001 1 9\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (5,2,'{\"tal\":\"87\"}','{\"danswer\":\"02111 5 7\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (6,2,'{\"tal\":\"192\"}','{\"danswer\":\"11000000 C 0\"}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (7,3,'{\"color\":\"red\",\"colorname\":\"Röd\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (8,3,'{\"color\":\"white\",\"colorname\":\"Vit\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (9,3,'{\"color\":\"black\",\"colorname\":\"Svart\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (10,4,'{\"color\":\"blue\",\"colorname\":\"Blå\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (11,4,'{\"color\":\"purple\",\"colorname\":\"Lila\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (12,4,'{\"color\":\"teal\",\"colorname\":\"Turkos (Teal)\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (13,5,'{\"linje\":\"10,30,19 20 40 20 50 30 50,81 65 50\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (14,6,'{\"linje\":\"10,30,81 10 20,81 65 10,63 20 30 75 35,19 30 60 75 70 50 35,19 100 10 85 95 45 50,19 40 40 50 40 15 55,63 10 60 10 50,81 20 30\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (15,7,'{\"variant\":\"40 13 7 20 0\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (16,8,'{\"variant\":\"26 38 33 43 17 5 23 26 30 40 0 17 5 13 22 1 27 11 7 17 22 2 27 26 16 8 13 22 2 27 15 10 19 23 0\"}','{Variant}',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (17,9,'{question\"One byte is equivalent to how many bits?: A\"4: B\"8: C\"16: D\"32}','B',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (18,9,'{question\"RGB and CMYK are abbreviations for what?: A\"Red, Green, Blue and Cyan Magenta, Yellow, Key (black): B\"Red, Grey, Black and Cyclone, Magenta, Yellow, Kayo: C\"Randy´s Green Brick and Cactus Magnolia Yronema Kalmia}','A',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (19,9,'{question\"Which of these are examples of actual shaders?: A\"B32shader, 554shader: B\"Context shaders, Shadow shaders and Block shaders: C\"Vertex shaders, Pixel shaders and Geometry shaders}','C',NOW(),2);
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (20,9,'{question\"Points, lines and curves are examples of geometrical...: A\"Primitives: B\"Substitutes: C\"Formations: D\"Partitions}','A',NOW(),2);
INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (21,10,'{\"type\":\"md\",\"filelink\":\"minimikrav_m2.md\", \"submissions\":[{\"fieldname\":\"InlPHPDocument\",\"type\":\"pdf\",\"instruction\":\"Your report as a .pdf document.\"},{\"fieldname\":\"InlPHPZip\",\"type\":\"zip\", \"instruction\":\"Zip your project folder and submit the file here.\"}]}', NOW(),2);
INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (22,11,'{\"instructions\" : \"Målet med denna duggan är att du skall skapa den html- och css-kod som krävs för att återskapa det du ser i target-fönstret.\", \"target\" : \"cssdugga-site-1.png\", \"target-text\" : \"1) Skall tåla att storleken på skärmen påverkas. 2) Sidan får inte bli mindre i x-led än att alla knappar,Sture 1-5, i #eilert syns. 3) Endast span-element i body skall användas, Inga andra placeholder-element ellerövriga container-element är tillåtna 4) Float får ej användas 5) html och css skall klara validering 6) Internal css style skall användas\"}', NOW(),2);
INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (23,12,'{\"target\":\"test.png\"}', NOW(),2);
~~~
#### The ones without a write up

* contribution - embeded view of the contribution page
* daily-minutes - no data or documentation, there has been talk about modifying it but the issue is currently in limbo
* diagram_dugga - embeded view of the diagram page
* dugga6 - no javascript only html file
* feedback_dugga - like generic_dugga_file_recieve but blank
* group-assignment - like generic_dugga_file_recieve but blank
* html_css_dugga - looks like it works but i am not sure how to test it
* html_css_dugga_light - same as the non _light version just different layout
* placeholder_dugga - nothing
* seminar_dugga - like generic_dugga_file_recieve
* shapes_dugga  - blank
* XMLAPI.report1 - like generic_dugga_file_recieve

### Revision 2
More duggas now function because they have parameters or that the errors preventing them executing were fixed.
Some duggas contain documentation in their javascript file in order to get the dugga to function properly. Here are some sql queries that will work for that dugga

#### 3d-dugga & dugga5
~~~
3d-dugga:
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (24,13,'{"vertice":[{"x":"200","y":"200","z":"0"},{"x":"-400","y":"-400","z":"0"},{"x":"400","y":"-400","z":"0"}],"triangles":["0,1,2"]}','{Variant}',NOW(),2);
dugga5:
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (37,26,'{"vertice":[{"x":"400","y":"0","z":"0"},{"x":"-400","y":"0","z":"0"},{"x":"400","y":"0","z":"0"},{"x":"400","y":"0","z":"-800"}],"triangles":["0,1,2","1,2,3"]}','{Variant}',NOW(),2);
~~~
dugga5:
![dugga5](https://user-images.githubusercontent.com/102533453/169813060-1bcd4582-6cd3-4a81-aca0-efef82039e90.png)
It is possible to click the canvas in order enable the animations.

***

#### boxmodell
~~~
INSERT INTO variant (vid,quizID,param,modified,creator) VALUES (26,15,'{"instructions":"Move and resize the box with id greger until it matches the required format.","query":"Make the greger-box 100px x 100px and with a 25px left side margin and 50px bottom padding"}',NOW(),2);
~~~
boxmodell:
![box_dugga](https://user-images.githubusercontent.com/102533453/169813671-f3b9a3df-1dfc-4da8-8934-c703c003b992.png)
The dugga previously did not work due to an error when trying to access an undefined variable. This dugga is still missing proper parameters and the ones in the javascript don't appear to be what is needed for the dugga to function.

***

#### svg-dugga
~~~
INSERT INTO variant (vid,quizID,param,variantanswer,modified,creator) VALUES (50,39,'{\"variant\":\"SVG-Dugga\"}','{Variant}',NOW(),2);

INSERT INTO userAnswer (aid,cid,quiz,variant,moment,grade,uid,useranswer,submitted,marked,vers,creator,score,timesGraded,timeUsed,totalTimeUsed,stepsUsed,totalStepsUsed,feedback,gradeExpire,gradeLastExported,seen_status,hash,password, timesSubmitted, timesAccessed) 
VALUES ('109','1894','39','50','3028',NULL,NULL,'1894 52432 3028 |#=#|<h3 style="font-family: Arial, Sans-Serif">Default userAnswer loaded</h3>\n<svg viewBox="0 0 225 150" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMin meet">\n   <rect x="0" y="0" width="225" height="150" fill="blue" />\n   <line x1="0" y1="75" x2="225" y2="75" stroke="yellow" stroke-width="15" />\n   <rect x="70" y="0" width="15" height="150" fill="yellow" />\n</svg> |#=#|Default svg. hash: 9988961D hashpw: b76870c9 |#=#|9988961D','2022-05-19 14:17:02',NULL,'52432',NULL,NULL,0,NULL,'0',NULL,'0',NULL,NULL,NULL,'0','9988961D','b76870c9','1','1');
~~~

svg-dugga
![svg_dugga](https://user-images.githubusercontent.com/102533453/169815052-f6441022-aed1-4f41-8332-a7b1b6695a81.png)

Dropdown menu
![svg_dropdown](https://user-images.githubusercontent.com/102533453/169815061-6d9510db-9a80-474c-ba61-8e0a2970339f.png)

The dropdown menu contains 8 default items created in the javascript file and if the user is a superuser or if they have submitted an answer there is also a 9th option with the name of the users hash. 

Important note is that the useranswer is devided in four parts with the string |#=#| this is used to seperate the different parts of the useranswer from each other. The first part is information added to the userAnswer in dugga.js which contain information like course id, course version and moment id and ends when the first |#=#| appears. The second part is the svg editor which starts at the first |#=#| character and ends at the second, the third part is the css editor and the final part is the name or hash of the submission. Thus the order is `[info] |#=#| [svg editor] |#=#| css editor |#=#| hash/name`. It would have been possible to use more conventional naming to devide the sections but using a certain identical string makes it possible to use the javascript split function to easily get the blocks without complicated regex.