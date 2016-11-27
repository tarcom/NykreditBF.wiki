# Welcome to the Nykredit Bordfodbold App Wiki.

Jenkins here: http://35.164.183.35:8081/ (use user nykredit/nykredit)

BF app deployed here: http://35.164.183.35:8080/bf/

phpMyAdmin here: http://35.164.183.35/phpmyadmin/

Daniels TableSoccerREST: http://35.164.183.35:5050/api

--

Updated wiki 2016-10-15.

This wiki explains how to get this app started and how to develop on windows systems (almost same on linux). It is now possible to start the app and make it ready for deployment (make the .war file) using maven, as “someone just keeps complaining that the ‘old’ method was too…complicated”… :)

The latest commit restructures to correctly maven file structure, and is now using the light weight application server Jetty to easily compile and run the app directly from maven. 

You should now be able to clone the github (git) project to your machine, write “mvn package” and “mvn jetty:run” (and “mvn jetty:run-war”) and youre good to go.

In order to start development on the app, use intelliJ (community edition now works well) or eclipse. Build using maven, or setup youre IDE to build using maven.

After running “mvn jetty:run” goto localhost on port 8080 (http://localhost:8080/) and the app will be running.

Oh, it will give you some nullpointer exception at this point if you did not setup a database. Install mysql, import the /sql/nykreditbf.sql file. Make sure the db root user has no password (or change the passwd in java to match). You can still use the XAMPP explained below, and just run mysql from there.

If you want to deploy the BF App to tomcat, make the .war file using “mvn jetty:run-war”. Deploy to comcat in the tomcat web application manager http://localhost:8080/manager/


-------------------------------


Old version of wiki (kept as you may want to install tomcat etc. at some point.

Here's how you get started:


•	Download IntelliJ IDEA

•	Download GIT

•	Run IDEA, and checkout project: https://github.com/tarcom/NykreditBF

•	install XAMPP as default.

•	config tomcat, and add the gui user to user xml config file

•	start apache

•	start tomcat

•	start mysql (user root, no passwd)

•	goto http://localhost/phpmyadmin/

•	create db: NykreditBF (I think it is case sensitive)

•	import DB from /sql/nykreditbf.sql

•	goto http://localhost:8080/manager/html

•	deploy war file from /releases/NykreditBF_1.0.war

•	goto: http://localhost:8080/NykreditBF_1.0/ DONE.



To run tomcat from within intelliJ IDEA, make sure you have installed the ultimate IDEA version (not community) Stop the xampp tomcat Start tomcat from idea (allready configured to use artifact) Now you can see logs etc. withing idea. To redeploy changes, press the "update" button, and the application server will restart quickly to reflect latest changes
To run selenium tests, copy the /bin/chromedriver to somewhere you have a path to, or set one up (I used c:\windows\system32)

