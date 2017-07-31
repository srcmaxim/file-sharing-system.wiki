# Requirements

## 1 Main requirements

### 1.1 Authentication:

Authentication users in the system.

### 1.2 Support for the following user roles:

- Anonymous user;
- User;
- Administrator.

### 1.3 Advance security implementation:

The system administrator is set at the database level.
Login for registered users (by unique combination of login / password).

Anonymous user can:    
    * Authenticate in the system.

User can:    
    * Create categories / subcategories for storing files (music, movies, etc.);    
    * Upload any files to the server;    
    * Upload any files from the server;    
    * Have the ability to listen to audio files;    
    * Have the ability to view a video file;    
    * Have the opportunity to see the photo;    
    * Provide access to the file to another user.

When new user has registered, it automatically creates the folders "audio", "video" and "photo".
The user can only access uploaded files by himself or by the ones to which other users have access.
The administrator must have all the rights that any user + the opportunity to edit users.

## 2 Registration

Users can register in the system on the main page, go to the link "Registration" to access registration page. To register, the user enters the first name, last name, e-mail address, phone number, comment in free format, login, password, confirmation of the password (additional information is possible). Confirm registration by clicking the link (the system automatically sends a letter with a link to the confirmation page of registration to the user's email address). Accounts of users who did not confirm registration are deemed not to be activated and not have access to the system.

## 3 Authorization

Registered users of the system have the opportunity to log in to the main page using a special authorization form that contains two text fields to enter the user's login and password. Below the form is a link "Forgot password?", Leading to a password recovery form. To restore a forgotten password the user enters the e-mail address used during registration, after which the system automatically sends a letter with a password to the specified address.

## 4 Page Structure

Main page consist of:

* Logo;
* Top navigation menu;
* Form of interface language choice (EN \ RU);
* Footer;
* Authorization form / Exit link.
* The design of the remaining pages of the system should be executed in a unified style.

## 5 Localization

The system should work correctly with Russian and English. Essential elements in the interface must be localized. The page header should have a trigger to change the interface language (RU \ EN links).