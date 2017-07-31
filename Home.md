# File sharing system

## 1. Description

Build web-application which allow user save files in a server, have the ability to download, listen, view and share files with other users.

## 2. Requirements

### 2.1 Main requirements

#### 2.1.1 Authentication:

Authentication users in the system.

#### 2.1.2 Support for the following user roles:

* Anonymous user;
* User;
* Administrator;

#### 2.1.3 Advance security implementation:

* The system administrator is set at the database level;
* Login for registered users (by unique combination of login / password);
* Anonymous user can:
   * Authenticate in the system;
* User can:
   * Create categories / subcategories for storing files (music, movies, etc.);
   * Upload any files to the server;
   * Upload any files from the server;
   * Have the ability to listen to audio files;
   * Have the ability to view a video file;
   * Have the opportunity to see the photo;
   * Provide access to the file to another user;
* When new user has registered, it automatically creates the folders "audio", "video" and "photo".
* The user can only access uploaded files by himself or by the ones to which other users have access.
* The administrator must have all the rights that any user + the opportunity to edit users;

### 2.2 Registration

Users can register in the system on the main page, go to the link "Registration" to access registration page. To register, the user enters the first name, last name, e-mail address, phone number, comment in free format, login, password, confirmation of the password (additional information is possible).
Confirm registration by clicking the link (the system automatically sends a letter with a link to the confirmation page of registration to the user's email address).
Accounts of users who did not confirm registration are deemed not to be activated and not have access to the system.

### 2.3 Authorization

Registered users of the system have the opportunity to log in to the main page using a special authorization form that contains two text fields to enter the user's login and password. Below the form is a link "Forgot password?", Leading to a password recovery form. To restore a forgotten password the user enters the e-mail address used during registration, after which the system automatically sends a letter with a password to the specified address.

### 2.4 Page Structure

Main page consist of:

* Logo;
* Top navigation menu;
* Form of interface language choice (EN \ RU);
* Footer;
* Authorization form / Exit link.

The design of the remaining pages of the system should be executed in a unified style.

### 2.5 Localization

The system should work correctly with Russian and English. Essential elements in the interface must be localized. The page header should have a trigger to change the interface language (RU \ EN links).

## 3. Architectural requirements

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

## 4. Stages of development

**Week** 1 
* Selection and coordination of development tools,
* Design of the system presented in UML
* Diagrams of use cases and classes,
* Creation of a conceptual and logical model of the base data, development of prototypes of interfaces.

**Week** 2 
* Creation of the main modules of the system (BLL, DAL, PL).
* Development of the main page.
* Development of a module for localization, registration and authorization.

**Week** 3 
* Development of the main functionality of the system.

**Week** 4 
* Defect management, testing, preparation
* Packaging with the application

## 5. Timeline and evaluation criteria

* The quality of the source code.
* The quality of the executable module.
* Compliance with the formulation of the task and other requirements.
* This task is designed for no more than not specified hours.