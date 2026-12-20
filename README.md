# home
a "home" application for MyInfoServer based on Apache Tomcat.

Put the home.war file into Apache Tomcat webapps folder.

Access the app using <localhost>/home/.

It will show the list of applications deployed on Apache Tomcat 11.0.30.

Context of this application is using 'privileged="true"' attribute. This allows home application to interact with Tomcat and see the list of Tomcat applications.

Requirements:
* Java 21
* Apache Tomcat 11.0.30
