# IT PAT - Specification Document
## Student Support 
## 1. Problem summary

![magic](https://mg.battlegroundps.org/wp-content/uploads/sites/19/2020/09/Student-Support.jpg)


### 1.1 What is the purpose of the project?

The purpose of this project is to help the Reddam House College students in the management of their stress, time, mental wellbeing and assist students in hearing their voices. The purpose of this project is to create a safe environment for students whether they are in need of help or simply want to add their thoughts. Students are able to ask for help through the app. The system will make it easy for the members of the student support portfolio to see and tend to an individual's problem and assist as soon as possible.

### 1.2 A summary of all the functions of the project

> There are two parts to this programme: Administrator and Student. The Student Support Council members will manage the administration. This side of the program will have a section in which the messages from the students will be received and another where the messages are sent from the admin to the student. The students will have three sections: profile, message and history. The profile section will allow students to edit their profile. The message section will allow the students to classify and write their messages. The history section will display the messages sent from and to the admins.


### 1.3 A description of the target user groups

> This application is targeted towards the college students(Grade 8 to Grade 11) of Reddam House Ballito. One student support member will be in charge of each class.

<½ - 1 page>

***


## 2. Motivation and Research
### 2.1. Existing solution

There are no exact apps that offer the same/similar.

References:

### 2.2. How my project will differ from the current available programs

My struggle for time management and stress guided me into choosing the Student support portfolio. I wanted to be able to help students have a voice and a safe place in which they are heard. This app will be able to voice concerns regarding the students to the administration who will then be able to take it up to a person of authority. As a member of the student support council at Reddam house Ballito, I am responsible for the support provided to the students. I thought the application would be of incredible help to our group in hearing the students’ problems. This app will hopefully lighten the pressure of school for the students so that Reddam can be a safe and healthy environment for them and their peers.




<+- 1 page>
## 3. Specifications of program functionality


### 3.1. AdminUI specifications

<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>

> Manages messages sent by admin and students
Able to send emails out to students
 

### 3.2. StudentUI specifications

<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>


3.2.1. LogInUI specifications
<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>
> Must be able to check if username and password correspond 


3.2.2. SignUpUI specifications

<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>
> Must be able to add new students and check validity of email(reddam.house) and grade


3.2.3. ProfileUI specifications

<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>

Must display current user’s information(profile)
Users must be able to edit their profile


3.2.4. MessagesUI specifications
 
<Write a bulleted list of what this section of the program is responsible for. Each item listed here will probably become a function.>
Students can send messages to the admin
https://netcorecloud.com/tutorials/send-email-in-java-using-gmail-smtp/

3.2.5. HistoryUI specifications
 

Display messages sent to and from the students

***

## 4. Specifications of interface

### 4.1. Theme

<Describe any colour scheme or palette or types of background images, keep it to 2 main colours and an accent colour. Add the hex codes here.>

Candy theme:
(#e89cac or (232,156,172));(#7ca6b4 or(124,166,180)); (#ffd7a5 or (255,215,165))


### 4.2. Font

<Define the font and size for the following: Title, heading 1, heading 2, heading 3, normal text>


### 4.3. UI Component

~Student~

### 4.3.1. LogInUI specifications

<Write a bulleted list of the main UI components, input components and sections that you will need on each screen (make sure to think of the type of the data entered)>
Text fields for input( username + password)
logInButton : check if username and password correspond/exist
signUpButton : takes user to signUpUI 

### 4.3.2. signUpUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)>
Text fields(name, surname, grade, email,username, password)
AddButton: adds all data in textfield to database

### 4.3.3. ProfileUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)>
Display information about user profile in text fields
saveButton: Updates the information of the user profile

### 4.3.4. MessagesUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)>
[Help] 
Button radio group: topic of help
Text area
SaveButton: saves all information written in the text area to the database


### 4.3.5. HistoryUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)>
Displays all messages sent from and received by the students and admin

~Administrator ~

### 4.3.6. MessagesUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)

Text-areas are available for the administrator to send replies to the students
sendButton: saves data in text area to the database


### 4.3.7. ChatUI specifications

<Write a bulleted list of all the UI components and input components that you will need on each screen (make sure to think of the type of the data entered)
All past “messages” are seen in the text area


##5. Specifications of help

<In the form of tooltips or a help screen, what 3 or so techniques will you use to give assist the user when they are stuck>

There will be data validation/ types stated under data inputs
There will be a general help page(screen) that states how the app itself works
On each little screen, there will be a help label that will enable the users to click on it to reveal how that specific page functions.

##6. Specifications of permanent data storage

<Write a short description of what data needs to be stored in permanent storage. This should describe WHAT data needs to be stored not necessarily the EXACT layout in permanent storage and not what type of permanent storage will be used (don’t mention database/text files).>

Student
Name - the full name of the student.
Grade - the grade and class the student is in.
Email - the student’s @reddam.house email address
Username - the student’s username
Password - the student’s password

Admin

Admin - name of the administrator 
Username - the username of the admin
Password - the password of the admin

Messages

AdminSent - messages sent by the admin
AdminReceived - messages received from the students
StudentSent - messages sent to the admin
StudentReceived - messages received from the admin

##7. Hardware and software requirements

###7.1 Programmer Requirements

###7.1.1 Software
Windows 7 Professional (and later versions) Operating System
Java 15 or later versions
Netbeans 12 or later versions
Google Docs
MySQL (get the proper name and version)
Java MySQL Connector (get the proper name)
###7.1.2 Hardware
Processor: Intel ® CoreTM i3 – 3520M CPU @ 2.90GHz
RAM: 8.00 GB
Hard disk Space: Minimum 2 GB

###7.2 User Requirements
###7.2.1 Software
Windows 7 Professional (and later versions) Operating System
Java 15 or later versions
Netbeans 12 or later versions
###7.2.2 Hardware
Processor: 1.90GHz or faster
RAM: minimum 4.00 GB
Hard disk Space: Minimum 50 MB


