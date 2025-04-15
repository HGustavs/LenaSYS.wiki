## Disclaimer!!!! Denna guide antar att GIT redan är installerat.

Installera mjukvarupaketet (hjälper till att sätta upp en lokal webbserver 
på din dator genom att installera olika paket som behövs, i det här fallet 
**Apache** (webbserver), **MySQL** (databas) och **PHP** (serversideskriptning)).

Jag använde XAMPP: [XAMPP](https://www.apachefriends.org/download.html)
***

Jag valde att installera programmet i “C:\”.  
Kör igenom installationen.  
När den är klar: **kör/öppna XAMPP som adminstratör**


![image](https://github.com/user-attachments/assets/1d1232c7-ba57-41eb-aa45-6c38efc6a89d)


XAMPP vid första körningen:


![image](https://github.com/user-attachments/assets/d3b485a0-de13-4581-8059-6b47d0150a01)


För mig var inte Apache eller MySQL service installerad för XAMPP än, så 
fick trycka på “X” under kolumnen “Service” för båda och välja därefter
“Yes” för att installera, detta alltså både för Apache och MySQL.


![image](https://github.com/user-attachments/assets/096f679f-d4a3-4951-b802-a1d2ab6f995a)


Efter det: välj **Config** och sedan **PHP** (php.ini). 
(Configuration Settings-filen **php.ini** går också att hitta i "C:\xampp\php\php.ini".)


![image](https://github.com/user-attachments/assets/a58e16b3-4937-45d0-9fbe-edeaa9f5db93)


php.ini kommer öppnas med Notepad, används [ctrl + f] för att söka i 
filen, sök på “upload_max_filesize”, säkerställ att dess värde är 128M. Om 
det står något annat värde, exempelvis 40M, ändra det till 128M.


![image](https://github.com/user-attachments/assets/b573d1c2-a5cc-48ca-a573-db82451dbcfa)
***


Sök därefter “extension=php_”


![image](https://github.com/user-attachments/assets/c60e7697-b1aa-4c5d-9909-2fcae72afbf0)


för att hitta ett passande ställe att lägga till dessa 4 drivers: 
php_pdo.dll 
php_pdo_mysql.dll 
php_pdo_odbc.dll 
php_pdo_sqlite.dll 


Lägg till dem som extension:


![image](https://github.com/user-attachments/assets/c37b7a43-b643-49e2-9001-6e711c2c1ac1)


Spara med [ctrl + s]
***


Stoppa MySQL och Apache, och gå ur XAMPP med Quit.


![image](https://github.com/user-attachments/assets/38130467-4947-4f56-958e-3a88af52059d)


Start up XAMPP (återigen som administratör) och starta Apache och MySQL.


![image](https://github.com/user-attachments/assets/f9de1089-7ac9-4f5a-8f1d-03d762fd8c74)
***


Klona ner Git-repot i mappen **htdocs** (hittas på stället du ladda ner XAMPP till, ex "C:\xampp\htdocs"). Jag använder Windows PowerShell, men 
går även att göra med Github Desktop. Se bara till att repot hamnar i rätt 
mapp.


![image](https://github.com/user-attachments/assets/a3acfa28-19f9-4ef4-9ee4-f5daea250b96)


Testa nu om det går att gå in på [phpmyadmin](http://localhost/phpmyadmin/) i din webbläsare.

Funkar inte? Kolla igenom tidigare steg.
I vissa fall så kan det bero på vilken port man har satt (om någon är satt)
exempel är att ens port är 8080 då måste man skriva localhost:8080/ i url:en istället för bara localhost/.

Funkar? Bra! Gå in på [install.php](http://localhost/LenaSYS/install/install.php) och följ stegen nedan.
***

**Steg 1** 
Här skapar du en ny användare med valfritt password och valfritt 
namn på databas. Hostname är localhost. Du behöver inte klicka i fältet om 
Distribuerade miljön.


![image](https://github.com/user-attachments/assets/0d8cb3b9-4a53-4cc7-9508-912274339ae8)


**Steg 2**
root user = root, lämna password tom.


![image](https://github.com/user-attachments/assets/44275b17-2f64-4408-bec3-bf88a81068cf)

**Steg 3** 
Nu lägger vi till testdata i vår databas. Allt ska vara iklickat.


![image](https://github.com/user-attachments/assets/f3fa8a28-d783-44ca-aa8d-a19098a34988)

**Steg 4** 
Klicka inte in något här, då vi inte ska skriva över en redan existerande databas, vi har skapat en ny.


![image](https://github.com/user-attachments/assets/3d885317-5725-41ce-90df-f1beb3957a6d)

**Steg 5** 
Klicka “Install!"


![image](https://github.com/user-attachments/assets/534c55e8-cf50-48f0-bad4-05daf5eb2481)

**Steg 6**
Förhoppningsvis kommer allt gå bra och nästa steg ser ut såhär:


![image](https://github.com/user-attachments/assets/ba1c9fe2-66f9-4133-83bb-e0e0e7a0065b)
***

Om installationen inte är 100% kommer den antagligen ge dig errors, läs av 
error-meddelandet och kolla om det finns lösningar i [guiden](https://github.com/HGustavs/LenaSYS?tab=readme-ov-file#11-handling-possible-remaining-errors) under sektion 11.

Men förhoppningsvis har du inte fel och du kommer till [LenaSYS](localhost/LenaSYS/DuggaSys/courseed.php) som är 
kopplad till din nyskapade databas när du trycker på:


![image](https://github.com/user-attachments/assets/9ccf92a5-d96d-4352-9f07-9bd22d56e0bc)
***

Såhär ser en LenaSYS webbsida ut som lyckats få med testdata:


![image](https://github.com/user-attachments/assets/2b14ea21-b4f0-4266-9557-cd175298f599)


Nu borde allt fungera som det ska 

Bra Jobbat!

![Happy Stitch](https://github.com/user-attachments/assets/02ca3bb5-d997-48b4-9e34-d9cbe335e80d)


