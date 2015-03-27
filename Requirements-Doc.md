# Requirements Document
## Tonight
### Project Overview
Even though there are many online services that can detail the popularity of any location, it is difficult to figure out if a venue’s culture and services are right for you.  The project aims to create an application which allows users to find more information of the services of a venue such as the venues specials and hours for the week. The app will also allow users to interact with others locally, using bars and venues as “hubs” on an anonymous board. This app is primarily intended for adults between the ages of 18-33 that go to bars and nightclubs. Bar owners will apply and receive confirmation that their bars are listed in the application through communication with the admin (the client). This application is to be built for phones running Android 4.2 or higher (and later iOS/iPhones) where the user can use the application to view the services of a venue or interact with those in a local area of the venue. There will also be a web dashboard that allows the admin to post and modify the details for each bar that will be listed in the app.

### Product Backlog
###### Release Plan

ID | User Story | Story Points | Priority | Iteration
--- | --------- | ---------------- | -------- | -------------
R01 | As a user, I want to be able to view the list of venues located in any part of the city. | 8 | High | 1
R02 | As a user, I want to see the details of a venue, including drink specials, location and hours of operation. | 3 | Medium | 2
R03 | As a user, I want to post comments to the anonymous board for a specific venue. | 5 | High | 2
R04 | As a user, I want to be able to change my name whenever I want. | 2 | Low | 2
R05 | As a user, I want to post photos and videos to the venue’s wall. | 8 | Medium | 3
R06 | As a user, I want my chosen name and current venue to be posted along with my comment/photo/video on the venue's wall. | 3 | Low | 3
R07 | As a user, I want my posts to be displayed with the time of the post. | 2 | Low | 3
R08 | As a user, I want to “like” or "dislike" a comment/photo/video that has been posted to a venue’s wall. | 3 | Medium | 4
R09 | As a user, I want to be able to view the most liked comments/photos/videos from all venues on a main wall. | 5 | Medium | 3
R10 | As an admin, I want to add new venues to the database using a dashboard through a web browser. | 5 | High | 1
R11 | As an admin, I want to edit a venue’s information using a dashboard through a web browser. | 1 | High | 1
R12 | As an admin, I want to delete a venue from the database using a dashboard through a web browser. | 1 | Low | 1
R13 | As a bar owner, I want to be able to hide selected posts on my own wall. | 8 | Low (Optional) | 5
R14 | As a user, I want to be able to post photos to a venue's wall only if I am at that venue's location. | 5 | Low (Optional) | 5
R15 | As a user, I want to be able to post photos only taken from the camera at the current moment. | 3 | Medium | 3
R16 | As a user, I want to be able to refresh a venue's wall to see new comments that may have been posted. | 2 | Low | 4
R17 | As a user, I want my phone's GPS to know which venue location I am at. | 3 | Medium | 4
R18 | As a user, I want to see the ten most recent comments on a venue wall. | 5 | Medium | 2
R19 | As a user, I want to be able to load older comments, the next ten most recent comments at a time. | 3 | Medium | 3
R20 | As a user, I want the app to close after 3 seconds on the splash screen and display a toast message when there is no internet connection to the Parse database. | 3 | Medium | 3
R21 | As a bar owner, I want to have a separate app to monitor my venue's wall. | 8 | Medium | 4
R22 | As a user, I want to be able to create a comment on a separate screen from the Venue wall | 5 | Medium | 4
R23 | As a user, I want to be able to select a specific location from venue's that have more then one location. (ie. Hudsons, Brewhouse, etc...) | 5 | Medium | ***5***
***R24*** | ***As a bar owner, I want to be able to sort through the comments on my venue wall multiple ways (date, votes, etc.)*** | ***3*** | ***Low*** | ***5***
***R25*** | ***As a future developer, I want to have JUnit testing implemented to ensure application functionality*** | ***5*** | ***Medium*** | ***5***
_Above changes in_ ***bold***

### Planning

###### Story map  
[Larger version](https://docs.google.com/drawings/d/1gvIvi7rD1k35kEW492OmLFlkRliooyck8c3jF1qCwZQ/pub?w=1655&h=2052)
![Story map] (https://docs.google.com/drawings/d/1gvIvi7rD1k35kEW492OmLFlkRliooyck8c3jF1qCwZQ/pub?w=1655&h=2052)
### Storyboarding 
![Sample  storyboard1] (http://i.imgur.com/IahaRx2.jpg?1)
![Sample  storyboard2] (http://i.imgur.com/LtH2HIS.jpg?1)
![Sample  storyboard3] (http://i.imgur.com/5v7kH6M.jpg?1)
![Sample  storyboard4] (http://i.imgur.com/4FFh6ET.jpg?1)

![Sample Animated Storyboard] (http://i.imgur.com/dgEDSaI.gif)

##### Web Dashboard

![Web Dashboard] (https://farm8.staticflickr.com/7317/16444738902_9633850c69_h.jpg)

### Project Glossary
Admin - The person managing the database of the application.  
App - Application, and in our context, for Android devices. The user can view and interact with the app.  
Service - In the context of a venue, a service is a non-material product that the venue offers. An example is tickets to an event.  
User - The person having installed and interacting with the application on their mobile device.  
Venue - a location where events occur and services are offered. In our context, this usually refers to bars and nightclubs.  
Main Wall - The wall that is displayed upon startup of the app that shows the top comments from all the venues.  
Venue Wall - The wall that is displayed when a specific venue is selected. It will display one top comment from the venue, followed by the ten most recent comments from that venue. Older comments can be loaded from that point.  
Liked Comments - The amount of likes vs. dislikes a comment received. Most liked comments become the most popular.


### Project Resources
http://circleapp.com/  - A design template  
https://play.google.com/store/apps/details?id=com.discovercircle10&hl=en - Android version of circleapp.com  
https://parse.com/products/core - Our database storage solution  