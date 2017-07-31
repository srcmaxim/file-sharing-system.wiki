# Architectural requirements

- The logic of the application must be implemented at the service level, with the possibility of its
Use through other interfaces, for example, web-services.
- The application must correctly handle errors (entering incorrect data, filling in
Mandatory fields)
- All errors must be logged to the file using any popular logging tool (Java
Logging, Log4J, Commons Loggins, etc.). Using output to a standard output stream with
Using System.out / err is not allowed.
- Application design - HTML content should be such that at the next stage it is possible
Change the design of the site using only. Css files. It is not allowed to specify style attributes in
HTML. Also it is not allowed to use Java code in JSP files.
- Database: MySQL (version to choose from).
- The database should be supplied in the form of a set of sql scripts and should contain full sql scripts,
Which create a database and all its objects from scratch.
- Web-server: TomCat (version to choose from)
- Used APIs and libraries: JDK (current version), any Maps API (Google, Yandex, etc.)
- Using Struts, Spring MVC or any other MVC framework is welcome.
- Eclipse IDE or IntelliJ IDEA development environment.
- The application should be supplied as a zip file, which contains all the source code
Applications, forms, resources, configuration files, libraries (except those that
Are present in the application server'e) and so on. Source codes and other files (except .class) can
Be obtained in the form of an archive using the function "Export project" in Eclipse IDE or IntelliJ IDEA.
- Also, the archive should include a web application in the form of a web module (WAR file), so that its
Could be deployed to the application server without assembly.
- A short description of the changes to the application configuration should be attached to the zip supply file
Server'a, DB, the systems that need to be done to install the current version of the web
Application.