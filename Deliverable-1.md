## Introduction 
### Purpose
Tutorly is set for development because we, as students at EAFIT University, find it difficult to find and access class materials for some courses, especially the most difficult ones. Cases like Students not knowing if the subject has a tutor, Seeing none or inconsistent schedules for tutoring hours, searching, and not finding good exercises to practice before an exam are problems students fight each semester.

We, as a team, intend to develop an app that will help these fellow students in their university journey and give people in EAFIT a space where they can help themselves and others.

### Product Overview

#### Product perspective
The service will be connected to a computational intelligence API to help the user resolve math operations. It will also have a connection to the Cloudinary API to manage all the files uploaded to the app.

#### Product functions
Tutorly will allow the Eafit students to see in one unique place all the schedules and useful information of all the monitors of Eafit University. The app will also provide them the option to upload and search for academic material from previous semesters, such as exams, workshops and guides.

#### User characteristics
Tutorly will be an exclusive app for EAFIT members, from students to professors of all semesters and careers. To use it won't be necessary to have any educational level or experience in any job. However, to use certain functions of Tutorly, the user will have to be a professor or a tutor from the university.

#### Limitations
There is information that would be very useful to us to include in the app; however, it won't be possible because there is some data that is exclusive to the University and any other user can't use it.
Also, are many technologies and services that could improve the functionalities of the app, but we don't have the capacity to pay them, so we won't be able to use those resources. Another limitation is that the app won't have a good security system to store the information from the users securely.

### Definitions
- **EAFIT:** (Escuela de Administración, Finanzas e Instituto Tecnológico).
- **Academic materials:** Elements that are delivered by the teacher and/or the tutor to the students; They may be tests, books, exercises, or other kinds of resources.
- **Student:** A person studying for some kind of degree at a university.
- **Tutor:** A person who could be a teacher or another student, teaching something to a small group of students.
- **Undergraduate degrees:** Courses provided by the EAFIT University from the different schools: Administration, Science and Engineering, Arts and Humanities, Law and Economy and Finance.

## References
### Description of the problems

In Tutorly, we meant to help solve two big problems students find when pursuing an undergraduate program at EAFIT University: The lack of information and media to know when and where the students can access tutoring lessons for each course and the amount of effort a student puts into searching the web for exercises and tests that could help him in an exam usually resulting in him not finding anything helpful. Both of the problems represent a big step back for most of the students entering University life. A service like this could help new students settle in more quickly while giving more advanced students a way to ease the study burden.

### User survey results 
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

**¿When you go to a tutoring session, do you find that it served you?**

- Yes 48,4%
- No 3,2%
- Sometimes 48,4%

## Specific requirements
### Functional requirements

**FR1**: If the user is registered and wants to publish a post then, the System shall provide the user with the ability to fill out the post form, the body should be below 300 characters. **(Must)**

**FR2**: If the user is registered and wants to publish a file then, the System shall provide the user with the ability to upload the file, if and only if the size of the file is less than the maximum required. Storing the information in the database in less than 10 seconds. **(Must)**

**FR3**: If the user wants to search for information then, the System shall provide the user with the ability to search for the query. The system will Retrieve from the Database and Show the related file to the query in the UI. **(Must)**

**FR4**: If the user is registered and wants to delete a post then, the System shall provide the user with the ability to delete the post, if and only if the user is the owner of the post. All the files and information related to the post will be erased from the database **(Must)**

**FR5**: As soon as the user clicks on a post, the system shall be able to fetch the media from the storage API. **(Must)**

**FR6**: If the user is registered and wants to update a file then, the System shall provide the user with the ability to change the information inside the post, if and only if the user is the owner of the post. All the files and information related to the post will be updated. **(Must)**

**FR7**: If the user isn't registered in the app then, the System shall provide the user with the ability to register, If and only if the client has a EAFIT email. The obligatory information asked will be; Email and password. Additionally if the user is a teacher or tutor the from will include a contact number, designated office and schedule. **(Must)**

**FR8**: If the user isn't registered in the app, then the system shall provide the user with the ability to see all the posts. The unregistered user can only see other posts and download files. **(Must)**

**FR9**: While the user is logged in, the System shall provide the user with the ability to see his personal panel. The personal panel should have username, picture, description and related posts. Also if the user is a teacher or tutor the personal panel should include contact information, schedule and office. **(Must)**

**FR10**: If the user is registered then, the System Shall provide the user with the ability to login. If and only if the user still exists inside the database. **(Must)**

**FR11**: As soon as the user click a filter-button, the System should provide the user with the ability to see all related filtered posts. **(Should)**

**FR12**: The System should provide the user with the ability to see the most searched tags. **(Should)**

**FR13**: The system should provide the user with the ability to download files, if and only if the format of the file is compatible with downloading**(Should)**

**FR14**: If the user is logged in to the app, then the system should provide the user with the ability to vote on the posts. Each user can vote only once for each post, whether they upvote or downvote. **(Should)**

**FR15**: If the user is registered in the app then, the System should provide the user with the ability to join a group. If and only if the group exists. The groups are the undergraduate degree courses. **(Should)**

**FR16**: While the user is in the process of registering, the System could provide the user with the ability to link his social media accounts. **(Could)**

**FR17**: If the user is logged in, then the System could provide the user with the ability to mark as saved posts in his own account. **(Could)**

**FR18**: The math solver computational intelligence could be able to resolve math operations from the math solver computational intelligence API, if and only if the API is responding**(Could)**

**FR19**: If the user searches for another profile then, the System could provide the user with the ability to see the personal panel of the searched profile. If and only if the account exists on the system. **(Could)**

**FR20**: The system could provide the user with the ability to switch between light and dark modes. The button will be located on the home page. **(Could)**

**FR21**: If the user is logged in then the system shall provide the user with the ability to write comments inside a post. **Shall**

**FR22**: The system shall provide the user with the ability to see the details of a post when clicking on it. **Shall**

**FR23**: If the user is logged in then, the System should provide the user with the ability to use full functionalities of the app, this functionalities are: Create posts, read posts, update posts, delete posts, comment inside posts, join groups, access to monitors and other profiles personal panels. 

### Usability requirements

**UR1**: The user will know if he/she is registered/log-in in the app with some message on the page.

**UR2**: The service will allow to write and upload posts in less than 10 seconds.

**UR3**: If a user uploads a post, the system should save it so other users will have that post available almost immediately. 

**UR4**: The web browser will remember the last theme picked by the user inside the service (White or Dark).

**UR5**: the user will have accessibilities settings; like changing information inside his personal panel, deleting his account and seeing the marked posts the user has. 

### Performance requirements

**PR1**: The system will have 1,000,000 free requests and up to 3.2 million seconds of compute time per month, due to restrictions of the deployment service.

**PR2**: The system will support images no bigger than 10MB, due to max file size inside Cloudinary API.

**PR3**: The system should take less than 5 seconds to upload a post and redirect to the main posts page.

**PR4**: The database Will have 512 MB of database storage.

**PR5**: The error rate of the app should be less than 4%, considering the quantity of users active.

### Logical database requirements

**LDR1**: While the user is using the service, the posts are going to have a high frequency of usage.

**LDR2**: When making a comment and/or uploading a post, the body should have a 300-character limit.

**LDR3**: The user should only have an image as their profile picture, the image can be changed in the future if the user wants.

**LDR4**: When the user is making a post, the file, if it has one, will have a size limit.

**LDR5**: The system should verify the EAFIT domain in the user email. 

## Video
https://youtu.be/pJiAsAwAYPY