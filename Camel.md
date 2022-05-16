[Back to home...](https://github.com/cooper-ece-366/ali-husam-layth/wiki)

# Branches and Sprint Progress

[HUSAM-US-2](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-2)  
[HUSAM-US-3](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-3)  
[ALI-US-4](https://github.com/cooper-ece-366/ali-husam-layth/wiki/ALI-US-4)  
[LAYTH-US-5](https://github.com/cooper-ece-366/ali-husam-layth/wiki/LAYTH-US-5)  
[HUSAM-US-6](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-6)  
[HUSAM-US-7](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-7)  
[ALI-US-8](https://github.com/cooper-ece-366/ali-husam-layth/wiki/ALI-US-8)  
[HUSAM-US-9](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-9)  
[ALI-US-10](https://github.com/cooper-ece-366/ali-husam-layth/wiki/ALI-US-10)  
[LAYTH-US-11](https://github.com/cooper-ece-366/ali-husam-layth/wiki/LAYTH-US-11)  
[LAYTH-US-12](https://github.com/cooper-ece-366/ali-husam-layth/wiki/LAYTH-US-12)  
[LAYTH-US-13](https://github.com/cooper-ece-366/ali-husam-layth/wiki/LAYTH-US-13)  
[ALI-US-14](https://github.com/cooper-ece-366/ali-husam-layth/wiki/ALI-US-14)  
[ALI-US-15](https://github.com/cooper-ece-366/ali-husam-layth/wiki/ALI-US-15)  
[LAYTH-US-16](https://github.com/cooper-ece-366/ali-husam-layth/wiki/LAYTH-US-16)  
[HUSAM-US-17](https://github.com/cooper-ece-366/ali-husam-layth/wiki/HUSAM-US-17)  

# Sprint Reviews

A detailed recap of each sprint period and comments received is provided [here](https://github.com/cooper-ece-366/ali-husam-layth/wiki/sprint-recap). Assignments for each branch and comments after the review will be provided additionally 

# UML and Diagrams

<img width="828" alt="camel_diagram" src="https://user-images.githubusercontent.com/69914918/156073449-00e01029-9a0a-4029-b9ce-0f028aa0ee2e.png">

# UML Architecture

![arhcitecture](https://user-images.githubusercontent.com/54966136/168513235-85ba530a-6ddc-4549-abe9-4feeae59cb2e.jpg)

# Sequence Diagram

![sequenceDiagram](https://user-images.githubusercontent.com/54966136/168513241-effaf9ca-5d3e-4324-8f47-88d003b6f6bc.jpg)

# Class Hierarchy Diagram

![classHierarchy](https://user-images.githubusercontent.com/54966136/168513246-ee8b751d-059e-4183-84c5-394a5b8cf789.jpg)

Camel Initial Diagram

# Business Outcomes: 
Help Muslims find Halal food locations and Mosques nearby all in one place! 

## User Requirements
* (UR-1) Website to allow the searching of halal food locations. 
* (UR-2) Website to allow the searching of Mosque locations. 
* (UR-3) Give a unique and interesting user interface experience. 
* (UR-4) Reveal locations based off various metrics such as distance, ratings, and food types. 
* (UR-5) Visualization of the locations on a map. 
* (UR-6) Optional prayer page to give prayer timings as well as Athan timings of nearby Mosques etc.  
* (UR-7) Allow users to favorite different locations. 
* (UR-8) Personalized page for users favorited locations. 
* (UR-9) Give Qiblah direction as well as prayer timings given the users location. 

## System Requirements
* (SR-1) User will access the application via a browser and possibly a mobile app.
* (SR-2) The application will scrape the web for the necessary data.
* (SR-3) Database stores user information / utilize browser storage/cookies. 

## User Profiles
* System administrator
* User

## Functional Requirements
* (FR-1) Requirement: From UR-1 and UR-2, the user will utilize the searching functionality based off location to find desired resources. 
* (FR-2) Requirement: From UR-3, the user will be presented with a unique and Islamic design that will deepen their faith in Islam. 
* (FR-3) Requirement: From UR-4 and UR-5, leverage existing functionality to present user with plausible and relevant food locations on a map. 
* (FR-4) Requirement: From UR-6 and UR-9, webscrape data to give appropriate timings for prayers as well as Qiblah direction and present it to the user. 
* (FR-5) Requirement: From UR-7, based off user favorited locations curate a page for the user to have an all in one shabang.
* (FR-6) Requirement: From UR-1, the user will be presented with an operable webpage, to say the least. 

## Use Case
* (UC-1): From FR-6, the user will go to the address https://camelfinder.com, choose sign-up to create their account and register, or choose log-in.
* (UC-2): From FR-1, the user will input their location or have it auto-detected to begin their searching craze. 
* (UC-3): From FR-5, the user will favorite locations that tickles their pickle. 
* (UC-4): From FR-4, the user will navigate to a page to view prayer timings and the Qiblah location. 

## User Stories
* (US-1): From UC-1, purchase the domain name and configure domain name into cloud provider of choice.
* (US-2): From UC-2, set up application react front end and java server backend. Consider different techniques to retrieve relevant information on nearby places and stores
* (US-3): From UC-3, provide a mechanism that allows logged in users to save past restaurants, mosques and relevant information.  
* (US-4): Leverage past resources to gather nearby mosques. Display results on the react front end
* (US-5): Create a webscraper to gather islamic qiblah direction and prayer times data. Alternatively, search for a relevant API to do the same 
* (US-6): Set up JPA and Spring Boot backend to store favorited items by the user. Display the marked items on a user basis in the Profile page
* (US-7): Generalize location attributes to allow the user to see results based on their location. Further provide a means for the user to search for results based on any given location
* (US-8): Add user functionality to retrieve the maximum number of results. Combine java backend classes to reduce "cut and paste" coding - add additional member functions for next page logic
* (US-9): Offer users a social login system - secure the front end to only allow users to access items and results if they're a verified user! Upgrade the front end to class components in order to integrate with the social login system 
* (US-10): Provide users with a usable front end UI. Change the home page, coloring scheme, and create components to display the results on each page compactly 
* (US-11): Provide users with a map indicating the Qiblah directions on the prayer info page
* (US-12): Display a map on each page for users to visualize their distance to some of the restaurant and mosque options! 
* (US-13): Generalize location attribute in the athan and Islamic Finder API
* (US-14): Secure API Endpoints on the server and backend - verify that a bearer token is required! 
* (US-15): Create an algorithm to provide users with data based on past users and their location
* (US-16): Filter and reorder result items for users on the front end 
* (US-17): Create a resources page for other muslims to share their thoughts, relevant links and videos, and other islamic resources!
