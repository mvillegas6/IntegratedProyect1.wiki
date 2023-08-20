## Introduction 
### Purpose
Tutorly is set for development because we, as students at EAFIT University, find it difficult to find and access class materials for some courses, especially the most difficult ones. Cases like Students not knowing if the subject has a tutor, Seeing none or inconsistent schedules for tutoring hours, searching, and not finding good exercises to practice before an exam are problems students fight each semester.

We, as a team, intend to develop an app that will help these fellow students in their university journey and give people in EAFIT a space where they can help themselves and others.

### Product Overview

#### Product perspective
The service will be connected to a computational intelligence API to help the user resolve math operations. It will also have a connection to the Cloudinary API to manage all the files that will be uploaded to the app.

#### Product functions
Tutorly will allow the Eafit students to see in one unique place all the schedules and useful information of all the monitors of Eafit University. Also will provide them the option to upload and search for academic material from previous semesters, such as exams, workshops, guides, etc to help them to prepare for their evaluations 

#### User characteristics
Tutorly will be an exclusive app for Eafit members, from students to professors of all semesters and careers. To use it won't be necessary to have any educational level or experience in any job. However, to use certain functions of Tutoly, the user will have to be a professor or a tutor from the university.

#### Limitations
There is information that would be very useful to us to include in the app, however, it won't be possible because there is some data that is exclusive to the University and any other user can't use it.
Also, are many technologies and services that could improve the functionalities of the app, but we don't have the capacity for paying for them, so we won't be able to use those technologies
Another limitation is that the app won't have a good security system to securely store the information from the users

### Definitions
- **EAFIT:** (Escuela de Administración, Finanzas e Instituto Tecnológico).
- **Academic materials:** Elements that are delivered by the teacher and/or the tutor to the students; They may be tests, books, exercises, or other kinds of resources.
- **Student:** A person who is studying for some kind of degree at a university.
- **Tutor:** A person, who could be a teacher or another student, teaching something to a small group of students.
- **Undergraduate degrees:** Courses provided by the EAFIT University from the different schools: Administration; Science and engineering; Arts and humanities; Law; Economy and finance.

## References
### Description of the problems

In Tutorly, we meant to help solve two big problems students find when pursuing an undergraduate program at EAFIT University: The lack of information and media to know when and where the students can access tutoring lessons for each course and the amount of effort a student puts into searching the web for exercises and tests that could help him in a exam usually resulting in him not finding anything helpful. Both of the problems represent a big step back for most of the students entering University life, and a service like this could help new students settle in more quickly while giving more advanced students a way to ease the study burden.

### User surveys results 
**¿Which university school does your undergraduate belong to?**
- Engineering 83,9%
- Economics 16,1%

**¿Do you regularly go to monitors of the courses you need?**
- Yes 67,7%
- No 32,3%

**¿Are there courses in which you have needed a monitor but did not know if there were or did not know their schedules?**
- Yes 80,6%
- No 19,4%

**¿Would you like to have a web service where you can quickly access study materials for your subjects and also get all the information about tutoring in your undergraduate program?**

- Yes 96,4%
- No 3,6%

**¿When you go to a tutoring session, do you find that it has served you?**

- Yes 48,4%
- No 3,2%
- Sometimes 48,4%

## Specific requirements
### Functional requirements

**FR1**: If the user is registered and wants to publish a post then, the System shall ask and save the post, if and only the body is below 300 characters. **(Must)**

**FR2**: If the user is registered and wants to publish a file then, the System shall ask and save the file, if and only if the size of file is less than the maximum required. Storing the information in the database in less than 10 seconds. **(Must)**

**FR3**: If the user wants to search information then, the System shall provide the user with the ability to type and search the query, if and only if the input isn't empty. the System will Retrieve from the Database and Show the related file to the query in the UI. **(Must)**

**FR4**: If the user is registered and wants to delete a file then, the System shall be able to delete from the database the post, if and only if the user is the owner of the post. All the files and information related to the post will be erased from the database. **(Must)**

**FR5**: As soon as a file is uploaded The System shall Be able to save the file information in the storage API from the user in System UI. **(Must)**

**FR6**: If the user is registered and wants to update a file then, the System shall be able to update from the database the post, if and only if the user is the owner of the post. All the files and information related to the post will be updated. **(Must)**

**FR7**: If the user isn't registered in the app then, the System shall provide the user with the ability to register, If and only if the client has a EAFIT email. The obligatory information asked will be; Email and password. Additionally if the user is a teacher or tutor will include a contact number, designated office and schedule. **(Must)**

**FR8**: If the user isn't registered in the app then the System shall be able to show from the database all the posts. The unregistered user can only see other posts and download files. **(Must)**

**FR9**: While the user is logged in the System shall be able to show the user it's personal panel. The personal panel should have username, picture, description and related posts. Also if the user is a teacher or tutor contact information. **(Must)**

**FR10**: If the user is registered then, the System Shall provide the user with the ability to login and access the functionalities if and only if the user still exists. The System should be able to retrieve user data from the Database to check if it's registered. **(Must)**

**FR11**: As soon as the user click the filter-button, the System should be able to filter from the database all the posts, If and only if the tag requested is in the post. **(Should)**

**FR12**: The System should provide the user with the ability to see the most searched tags. **(Should)**

**FR13**: The user should Be able to download from the system files, if and only if the format of the file is compatible with downloading. **(Should)**

**FR14**: If the user is logged in the app then, the System should provide the user with the ability to upvote or downvote the posts. **(Should)**

**FR15**: If the user is registered in the app then the System should provide the user with the ability to join a group if and only if the group exists. The groups are the undergraduate degrees courses. **(Should)**

**FR16**: While the user is registering the System could provide the user with the ability to link it's social media accounts. **(Could)**

**FR17**: If the user is logged in, then the System could provide the user with the ability to mark as saved posts in his own account. **(Could)**

**FR18**: The math solver computational intelligence API could provide the user with the ability to resolve math operations, if and only if the API is responding. **(Could)**

**FR19**: If the user searches for another profile then the System could be able to show the information from the database relative to that profile, if and only if the account already exists on the system. **(Could)**

**FR20**: The system could have a dark and light mode. **(Could)**

**FR21**: The system shall give the user the option to post comments inside a post. **Shall**

**FR22**: The system shall give the user the option to see the details of a post, when clicking on it. **Shall**

### Usability requirements

**UR1**: The user will know if he/she is registered/log-in in the app with some message on the page.

**UR2**: The service will allow to write and upload posts in less than 10 seconds.

**UR3**: If a user uploads a posts, other users will have that post available almost immediately. 

**UR4**: The web will remember the theme the user picked in the service (White or Dark).

**UR5**: the user will have accesibilities settings 

### Performance requirements

**PR1**: 1,000,000 free requests per month Up to 3.2 million seconds of compute time per month.

**PR2**: It will support images no bigger than 10MB.

**PR3**: Uploading a post and reading the posts from the database will take less than 10 seconds.

**PR4**: Will have 512 MB of database storage.

**PR5**: The error rate of the app will be less than 4%

### Logical database requirements

**LDR1**: While the user is using the service, the posts are going to have a high frequency of usage.

**LDR2**: Making a comment and/or uploading a post body will have a 300-character limit.

**LDR3**: The user will only be allowed to upload an image as their profile picture.

**LDR4**: When the user is making a post, the file, if it has one, will have a size limit.

**LDR5**: The system should verify the EAFIT domain in the user email. 

## Video
https://youtu.be/pJiAsAwAYPY