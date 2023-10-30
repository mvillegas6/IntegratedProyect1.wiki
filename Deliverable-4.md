# 1. Project requirements

[List all functional requirements from Deliverable 1 and indicate which were developed and which were
not. If new requirements were defined in the development of the project, add them to this table as well.
The requirements must be written in the correct format.]

| Requirement identifier | Requirement | Developed (Yes / No) |
|---|---|---|
|  RF1 | If the user is registered and wants to publish a post then, the System shall provide the user with the ability to fill the post form, the body should be below 300 characters.  |  YES |
|  RF2 | If the user is registered and wants to publish a file then, the System shall provide the user with the ability to upload the file, if and only if the size of the file is less than the maximum required. Storing the information in the database in less than 10 seconds.| YES |
|  RF3 |  If the user wants to search for information then, the System shall provide the user with the ability to search for the query. The system will Retrieve from the Database and Show the related file to the query in the UI. | YES  |
|  RF4 |  If the user is registered and wants to delete a post then, the System shall provide the user with the ability to delete the post, if and only if the user is the owner of the post. All the files and information related to the post will be erased from the database |  YES |
|  RF5 | As soon as the user clicks on a post, the system shall be able to fetch the media from the storage API. |  YES |
|  RF6 | If the user is registered and wants to update a file then, the System shall provide the user with the ability to change the information inside the post, if and only if the user is the owner of the post. All the files and information related to the post will be updated. |  YES |
|  RF7 | If the user isn't registered in the app then, the System shall provide the user with the ability to register, If and only if the client has a EAFIT email. The obligatory information asked will be; Email and password. Additionally if the user is a teacher or tutor the from will include a contact number, designated office and schedule. |  YES |
|  RF8 | f the user isn't registered in the app, then the system shall provide the user with the ability to see all the posts. The unregistered user can only see other posts and download files. |  YES |
|  RF9 | While the user is logged in, the System shall provide the user with the ability to see his personal panel. The personal panel should have username, picture, description and related posts. Also if the user is a teacher or tutor the personal panel should include contact information, schedule and office. | YES |
|  RF10 |  If the user is registered then, the System Shall provide the user with the ability to login. If and only if the user still exists inside the database. | YES |
|  RF11 | As soon as the user click a filter-button, the System should provide the user with the ability to see all related filtered posts. | YES   |
|  RF12 | The System should provide the user with the ability to see the most searched tags. | NO |
|  RF13 | The system should provide the user with the ability to download files, if and only if the format of the file is compatible with downloading | YES |
|  RF14 | If the user is logged in to the app, then the system should provide the user with the ability to vote on the posts. Each user can vote only once for each post, whether they upvote or downvote. |  YES |
|  RF15 | If the user is registered in the app then, the System should provide the user with the ability to join a group. If and only if the group exists. The groups are the undergraduate degree courses. | YES |
|  RF16 |  While the user is in the process of registering, the System could provide the user with the ability to link his social media accounts. | NO |
|  RF17 | If the user is logged in, then the System could provide the user with the ability to mark as saved posts in his own account. | YES |
|  RF18 | The math solver computational intelligence could be able to resolve math operations from the math solver computational intelligence API, if and only if the API is responding | NO |
|  RF19 |  If the user searches for another profile then, the System could provide the user with the ability to see the personal panel of the searched profile. If and only if the account exists on the system. | NO |
|  RF20 | The system could provide the user with the ability to switch between light and dark modes. The button will be located on the home page. | NO |
|  RF21 | If the user is logged in then the system shall provide the user with the ability to write comments inside a post. | YES |
|  RF22 | The system shall provide the user with the ability to see the details of a post when clicking on it. | YES |
|  RF23 | If the user is logged in then, the System should provide the user with the ability to use full functionalities of the app, this functionalities are: Create posts, read posts, update posts, delete posts, comment inside posts, join groups, access to monitors and other profiles personal panels. | YES |

# 2. Poster

Make an infographic (in 1 page) of the Product/Service, which should contain the following parts:
1. Product Name
2. Authors + University
3. Problem it solves
4. Description of the product
5. Innovation, Differentiators, Product Benefits

# 3. System design

## 3.1. Data Model
[Present the Data Model of your product. A data model shows the logical structure of the data,
including the relationships between them, how they are stored and how they are accessed. All
this corresponds to the management of information in a permanent way (persistence). It is
suggested to make a standardized relational model.]

## 3.2. Implementation View
[Make a Component Diagram representing the software modules and their dependency
relationships. The diagram must represent all the methods of the class diagram. This diagram
must be made in a CASE tool and respect the rules of the graphical notation of UML.]

## 3.3. Deployment View
[Make a Deployment Diagram illustrating how the different elements of the system (physical
product, software, hardware, networks) are integrated to provide the required functionality. The
diagram should show the selected architecture. Include the technologies to be used, including
names and, if applicable, versions of those technologies. This diagram must be made in a CASE
tool and respect the rules of the graphical notation of UML.]

# 4. Usability analysis
[Perform a usability analysis of the solution. Capture information of users interacting with the solution
and fill in the following table.]

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|---|---|---|
| Error messages do not appear when the login is not successful. | Show error message telling there was a error with username or password. |   |
|  |   |   |
|   |   |   |

# 5. Repository
[In GitHub should be the repository with the commits of each of the members. In addition, each
commit must have descriptive and clear comments (indicating which requirement is being
developed).
In the README file indicate:
- The libraries that must be installed before running the program. The commands (with their
respective parameters, if required) to install the libraries.
- The commands (with their respective parameters, if required) to run the program.]

# 6. Video
Add the link to the video, ensuring access (YouTube, Vimeo).
All members must appear at some point in the video.
Length of the video: Between 00:04:00 and 00:05:00 minutes.
Video structure:
1. Pitch, presented by ONE of the members [00:01:00 minutes].
 Team members
 Project name
 Problem
 Solution
3. Evidence of the application's operation, highlighting the most important functionalities
[00:03:00 minutes].
4. Evidence of the Product Owner's and/or potential users' perceptions [00:01:00
minutes]

# 7. Project Management
## 7.1. Backlog
[Requirements in the requested structure and with acceptance criteria, updated status, tasks and
responsible individuals.]
## 7.2. Weekly Meetings
[Record weekly meetings (each student should answer: What did you do last week? What are you going to do this
week? Are there any obstacles in the way?). Meetings with the Product Owner must be recorded. Follow-up
activities with project managers should be participated in and recorded]
## 7.3. Retrospective
[Record Sprint Restrospective after the Sprint Review. Answer the questions: What should we continue to do (best
practices)? What should we start doing (process improvements)? What should we stop doing (process problems and
bottlenecks)?].

# 8. Sprint Review
[1. Pitch from a single team member.
2. Demo of functionality by member, they must be the most representative of the problem. Present the requirements
developed for this Sprint, remembering that they must be those of greatest value to the final product.]
Universidad EAFIT Página 5 / 5