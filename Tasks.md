## Understanding the problematic

This project is focused on addressing a noticeable problem: Students at EAFIT University face difficulties accessing academic information and services provided by the institution. We confirmed this issue through a survey conducted among undergraduate students from the Economics and Innovation programs at EAFIT. The purpose of the survey was to determine if other students also encounter similar challenges and if a web service like the one planned to be developed would be useful for them.

The answers made us reaffirm our position about the problem, showing that more than 60% of the interviewees use the tutoring services the University provides, but 80.6% of them needed tutoring and fell into one of the following setbacks: They never even knew the course had those kinds of spaces, or if they went to the tutoring, the information that was provided wasn't enough. Leading to 90% of the interviewees answered that a place where you can upload, see, and use student materials from other students was a great idea. Especially for those students who had problems with the reunions or didn't even go to the lessons.
 
This app, if used correctly, can help students, tutors, and teachers communicate easily, do things faster, and increase student educational outcomes.

## Elevator pitch

Studying by yourself can be one of the most challenging things you do during your entire student career. You can get confused, not find any materials to practice, feel lost, and just when you decide to go and get help, notice that you know nothing about the course monitor.

With this said, We, as Tutorly developers and active students of EAFIT University, are working to make student life much easier by providing a way for us to share and help each other in the toughest years of our student careers. Maximizing how both academics and students interact, making it faster, simpler, and more efficient. We intend to help you make the most of all the resources we have as active members of the community, showing you that studying is better when you are not alone.
 
## Vision board

![image](https://github.com/mvillegas6/IntegratedProyect1/assets/140736839/3432c612-7165-4e34-b774-e8fdba7dce80)

[Vision board link](https://miro.com/app/board/uXjVMyJRp1w=/?share_link_id=23723942276)

## Domain model

![image](https://github.com/mvillegas6/IntegratedProyect1/assets/140736839/987f2055-6359-4315-af04-5ddd50c94360)

[Domain model link](https://miro.com/app/board/uXjVMwqVzX8=/)

## High level design

![image](https://github.com/mvillegas6/IntegratedProyect1/assets/140736839/6f2b08ec-5479-4246-ad26-82ae0e5d3b5e)

[High level designe link](https://miro.com/app/board/uXjVMvakEYs=/)

## Requirements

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

[RF_Template](https://docs.google.com/spreadsheets/d/1WuSqhg19-s0PL42vAgxiSu0pxXgQPLOy/edit?usp=sharing&ouid=103138899795953522470&rtpof=true&sd=true)