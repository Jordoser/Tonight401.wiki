# Tonight Group - End of Sprint Checklist
##Release Plan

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
R23 | As a user, I want to be able to select a specific location from venue's that have more then one location. (ie. Hudsons, Brewhouse, etc...) | 5 | Medium | 5
R24 | As a bar owner, I want to be able to sort through the comments on my venue wall multiple ways (date, votes, etc.) | 3 | Low | 5
R25 | As a future developer, I want to have JUnit testing implemented to ensure application functionality | 5 | Medium | 5
_Above changes in_ ***bold***  

###User stories left to implement
ID | User Story | Reason Left | Story Points | Priority | Iteration
--- | --------- |---------| ---------------- | -------- | -------------
R26 | As a user, and want to be able to post video's to a venue's wall | Restrictive database size meant loading a storing videos would be difficult| 5 | Low | 6
R27 | As a bar owner, I want to be able to upload a photo background for my venue's wall | Was given to us during last sprint by clients. Would be difficult to implement with time given.| 5 | Low | 6
<br>
<br>


##Meeting Minutes
### Meeting 10 
Client Meeting    
Mar 27, 2015

The day before the meeting, our client informed us that he couldn't make the meeting. We would be meeting with another member of the scout group: Kyle.

Bugs we ran into while demoing the app  
- Venue page refreshing before posting to Parse is complete  
- Pictures posted sideways bug?  
- Another possible bug - bar name appearing improperly? (Can't replicate at the moment)  

Things that should be done for the end of sprint 5  
- Refine GPS location data  
- Implement Video playing at low quality  
- Add sorting to bar owner app  
- Increase usability of name change button and refresh typing prompt  
- Sort by number of upvotes but display both numbers of upvotes and downvotes  
- Create user story for JUnit testing  


Planning on meeting with client early next week to finalize our last sprint.

### Meeting 11 
Replacement Client Meeting    
Mar 31, 2015

- UI makeover to be done by graphic designer  
- continue with the UI design for votes: display both numbers  
- pictures to be uploaded from bar owner app for background on venue walls  
- video to be finished  
- colours are fine for now: looking for complete makeover once app is handed off  
- loading more comments bug – app may crash if reach end of comment list?  
- images scaling bug? Check to see what is causing large white space under pictures produced by phones  
- in comments scale pictures to fit width of screen  
- photo posting is crashing app on the phone  
- Discussed the way that the app runs, and displays information  
	- Clients wanted a better background on how android app function  
- Will put up APACHE licensing for application 

## Burndown Info
###Release Burndown Chart
![Burndown Data](https://cloud.githubusercontent.com/assets/5530116/7093411/3293cd1c-df76-11e4-8b60-cee1e5425575.png)
![Burndown Chart](https://docs.google.com/spreadsheets/d/1zV5s9e5v7Jt9Ip8Y9YMfhBt1QSOqStE3uFNh7FNql5I/pubchart?oid=250221175&format=image)

###Iteration Burndown Chart
![Iteration 5 Burndown Hours](https://cloud.githubusercontent.com/assets/5530116/7093240/94c91142-df74-11e4-82c0-fd83b1d31da4.png)
![Iteration 5 Burndown Chart](https://docs.google.com/spreadsheets/d/1zV5s9e5v7Jt9Ip8Y9YMfhBt1QSOqStE3uFNh7FNql5I/pubchart?oid=589532651&format=image)

## Requirements Document
### Project Overview
Even though there are many online services that can detail the popularity of any location, it is difficult to figure out if a venue’s culture and services are right for you.  The project aims to create an application which allows users to find more information of the services of a venue such as the venues specials and hours for the week. The app will also allow users to interact with others locally, using bars and venues as “hubs” on an anonymous board. This app is primarily intended for adults between the ages of 18-33 that go to bars and nightclubs. Bar owners will apply and receive confirmation that their bars are listed in the application through communication with the admin (the client). This application is to be built for phones running Android 4.2 or higher (and later iOS/iPhones) where the user can use the application to view the services of a venue or interact with those in a local area of the venue. There will also be a web dashboard that allows the admin to post and modify the details for each bar that will be listed in the app.

### Planning

###### Story map
[Larger version](https://docs.google.com/drawings/d/1gvIvi7rD1k35kEW492OmLFlkRliooyck8c3jF1qCwZQ/pub?w=1655&h=2052)
![Story map](https://camo.githubusercontent.com/c6357820b87b39c948690044910c69362ed4f790/68747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f316776497669377244316b33356b45573439324f6d4c466c6b526c696f6f79636b3863336a46317143775a512f7075623f773d3136353526683d32303532)

![Sample  storyboard1](http://i.imgur.com/IahaRx2.jpg?1)
![Sample  storyboard2](http://i.imgur.com/LtH2HIS.jpg?1)
![Sample  storyboard3](http://i.imgur.com/5v7kH6M.jpg?1)
![Sample  storyboard4](http://i.imgur.com/4FFh6ET.jpg?1)

![Sample Animated Storyboard](http://i.imgur.com/dgEDSaI.gif)

##### Web Dashboard

![Web Dashboard](https://farm8.staticflickr.com/7317/16444738902_9633850c69_h.jpg)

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

##Architecture
![](https://cloud.githubusercontent.com/assets/6363392/7055363/0fa9dec6-de00-11e4-9321-29717c6f633d.png)
![](https://cloud.githubusercontent.com/assets/6363392/6835432/589701d2-d300-11e4-8f3c-745f0a131b35.png)
![](https://farm8.staticflickr.com/7680/17099371181_ec639602c8_o.jpg)

This app can be built by cloning this repository and loading it into Android Studio. The APK will be created from the sources there. For further development, this repository should be forked and the forked repository can then be loaded into Android Studio.

##Acceptance Tests

ID  | R01
--- | ---
**Description** | As a user, I want to be able to view the list of venues located in any part of the city.
**Setup** | 1. Add bar name Knoxvilles's into database, 2. Add bar name Hudson's into database
**Instructions** | 1. Open the app on an Android device, 2. Open the navigation drawer on the left side after the splash screen ends
**Expected Results** | Knoxville's and Hudson's should be listed in the navigation drawer

ID  | R02
--- | ---
**Description** | As a user, I want to see the details of a venue, including drink specials, location and hours of operation.
**Setup** | 1. Go to Parse, 2. Go to the Venue table, 3. Change Knoxville's drink specials, location, and hours of operation
**Instructions** | 1. Go to Knoxville's wall in the Tonight app
**Expected Results** | On the wall, the drink specials, locations and hours of operation should reflect what has been inputted into Parse.

ID  | R03
--- | ---
**Description** |  As a user, I want to post comments to the anonymous board for a specific venue.
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment
**Expected Results** | The comment should be displayed on the wall.

ID  | R04
--- | ---
**Description** | As a user, I want to be able to change my name whenever I want.
**Setup** | 1. Open the Tonight app
**Instructions** |  1. Click the change name button, 2. Enter the name "George", 3. Post a new comment to Hudson's wall
**Expected Results** | The new comment posted on Hudson's wall should have the name George attached.

ID  | R05
--- | ---
**Description** | Create interface for the user to upload photos or videos to comments
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment and press the button to attach an image.
**Expected Results** | The camera app should open to allow the user to take a picture to be attached.

ID  | R05
--- | ---
**Description** | Force limitations on videos and images being uploaded
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment and press the button to attach an image.
**Expected Results** | The image attached should be resized to be under 640 pixels in width.

ID  | R06
--- | ---
**Description** | Display the chosen name of the user when posting comments to the wall
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment
**Expected Results** | The name on the the newly posted comment should display as the name entered at the top of the comment activity.

ID  | R07
--- | ---
**Description** | Display the time of the comments, when they were posted to the wall
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment
**Expected Results** | The time of the newly posted comment should display "0 seconds ago". Time of post for any other comments should reflect their time of post as well.

ID  | R08
--- | ---
**Description** | Create Like and Dislike Buttons on comments on venue and main walls.
**Setup** | 1. Go to Knoxville's venue wall, 2. Create a new comment on the wall
**Instructions** | 1. Open the Tonight app, 2. Go to Knoxville's wall
**Expected Results** | A like and dislike button, represented by triangles pointing up and down, should appear on the bottom of each post.

ID  | R08
--- | ---
**Description** | Add incremental like and dislike functionality to the buttons.
**Setup** | 1. Go to Knoxville's venue wall, 2. Create a new comment on the wall
**Instructions** | 1. Open the Tonight app, 2. Go to Knoxville's wall, 3. Press the like button, 4. Press the dislike button
**Expected Results** | After step 3, the amount of likes should increment by one. After step 4, the amount of likes should decrease by one.

ID  | R08
--- | ---
**Description** | Clicking the like or dislike button will refresh the comment to display the current liked value.
**Setup** | 1. Go to Knoxville's venue wall, 2. Create a new comment on the wall
**Instructions** | 1. Open the Tonight app, 2. Go to Knoxville's wall, 3. Press the like button, 4. Press the dislike button
**Expected Results** | After step 3, the amount of likes should increment by one. After step 4, the amount of likes should decrease by one.

ID  | R09
--- | ---
**Description** | Create adapter for displaying comments on the main wall
**Setup** | 1. Go to the "Hudson's" venue page, 2. Create 10 new comments on the wall
**Instructions** | 1. Open the Tonight app, 2. Go to the main wall, 3. Go to the Whyte wall
**Expected Results** | The 10 comments should appear on both the main wall and the Whyte wall.

ID  | R09
--- | ---
**Description** | Display comments on the main wall sorted by number of likes
**Setup** | 1. Go to the "Hudson's" venue page, 2. Create 10 new comments on the wall, 3. Go to the Parse Dashboard, 4. Give one comment 1 like
**Instructions** | 1. Open the Tonight app, 2. Go to the main wall
**Expected Results** | The comment with 1 like should appear above the rest of the comment.

ID  | R10
--- | ---
**Description** | As an admin, I want to add new venues to the database using a dashboard through a web browser.
**Setup** | 1. Log into Parse account
**Instructions** | 1. Go to Venue object, 2. Click the + Row button, 3. Add a bar name into the barName column
**Expected Results** | Parse should return "New row created". This new bar will be displayed in the navigation drawer in the Android app.

ID  | R11
--- | ---
**Description** | As an admin, I want to edit a venue’s information using a dashboard through a web browser.
**Setup** | 1. Log into Parse account, 2. Create a new bar with the bar name of "Hudson's"
**Instructions** | 1. Go to Venue object, 2.Change the bar name of "Hudson's" to "Knoxville's"
**Expected Results** | Hudson's should no longer exist in the navigation drawer in the Android app. Knoxville should exist instead.

ID  | R12
--- | ---
**Description** | As an admin, I want to delete a venue from the database using a dashboard through a web browser.
**Setup** | 1. Log into Parse account, 2. Create a new bar with the bar name of "The Rack"
**Instructions** | 1. Go to Venue object, 2. Click the checkmark next to the entry with the bar name of "The Rack", 3. Click the "- Row" button.
**Expected Results** | The entry with "The Rack" should no longer exist. This should be reflected in the Android app, where there will no longer be a bar with the name "The Rack".

ID  | R13
--- | ---
**Description** | Be able to delete posts from my wall as a bar owner
**Setup** | 1. Log into Parse account, 2. Create user with access to "The Rack" 3. Create comment on wall for "The Rack"
**Instructions** | 1. Open Bar owner app 2. Log-in with credentials for "The Rack" 3. Press delete post button
**Expected Results** | The comment should no longer be in the database

ID  | R14
--- | ---
**Description** | Only have photo and video button appear if at bar location
**Setup** | 1. Grab current GPS location and Log into Parse account  2. Set a bar's GPS to your current location
**Instructions** | 1. Open app and attempt to comment on that bar's wall. 2. Attempt to comment on another bar's wall.
**Expected Results** | The buttons to post photo's and video's should appear for the bar who's GPS coordinates you change, but not the other bar's.

ID  | R15
--- | ---
**Description** | Ensure that photos may only be uploaded from the moment, not from the users library.
**Setup** | N/A
**Instructions** | 1. Go to Knoxville's wall, 2. Create a new comment, 3. Before submitting the comment, attach a photo to the comment using the button next to submit
**Expected Results** | The app should redirect the user to the camera app rather than a selection dialog to choose what photo to upload. The user is then able to either take a photo or video from their camera.

ID  | R16
--- | ---
**Description** | Be able to refresh the main/venue wall of comments by scrolling all the way up.
**Setup** | 1. Go to Knoxville's wall, 2. Create a new comment on that wall
**Instructions** | 1. From a different device, create a new comment on Knoxville's wall, 2. From the first device, scroll all the way up until a refresh indicator appears.
**Expected Results** | The new comment from the second device should appear on the comment list on the first device.

ID  | R17
--- | ---
**Description** | Enable GPS data recognition and store GPS location data on device.
**Setup** | 1. Enable GPS on the device
**Instructions** | 1. Open the Tonight app, 2. Go to Knoxville's wall, 3. Post a new comment
**Expected Results** | An indicator should appear on the status bar indicating that the GPS location is being accessed.

ID  | R18
--- | ---
**Description** | As a user, I want to see the ten most recent comments on a venue wall.
**Setup** | 1. Go to Knoxville's wall, 2. Make ten new comments on Knoxville's wall
**Instructions** | 1. Load Knoxville's wall
**Expected Results** | Knoxville's wall should display the ten new comments that have been just created, in descending order based on time created.

ID  | R19
--- | ---
**Description** | As a user, I want to see the ten most recent comments on a venue wall.
**Setup** | 1. Go to Knoxville's wall, 2. Make at least 21 comments on Knoxville's wall
**Instructions** | 1. Load Knoxville's wall 2. Scroll down to bottom of comments and press load more button.
**Expected Results** | The next ten comments will load but it will not load any more past that.

ID  | R20
--- | ---
**Description** | Check for internet connection upon opening the app, and exit when no connection detected
**Setup** | N/A
**Instructions** | 1. Turn on your phone's internet connection, 2. Open the Tonight app, 3. Close the Tonight app, 4. Turn off your phone's internet connection, 5. Open the Tonight app
**Expected Results** | The splash screen should transition to the main activity/main wall if there is an internet connection, and exit when there is no internet connection.

ID  | R21
--- | ---
**Description** | Create separate app for bar owners that allows login and display's their walls.
**Setup** | 1. Go to the Parse database, 2. Create a new user with the username "knoxville_admin" and give it a pointer to Knoxville's
**Instructions** | 1. From the admin app, login with the username "knoxville_admin"
**Expected Results** | The app should allow access, and allow the user to edit details for their given bar.

ID  | R22
--- | ---
**Description** | Create a new activity for the user to comment from.
**Setup** | N/A
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's venue wall, 3. Attempt to create a new comment
**Expected Results** | By attempting to create a new comment, the user should be brought to a new activity for typing text instead of being an inline text view.

ID  | R23
--- | ---
**Description** | Create sub-drawers for the bars that have more than one location.
**Setup** | 1. Go to the Parse dashboard, 2. Create multiple "Hudson's", one at Whyte and one at South.
**Instructions** | 1. Open the Tonight app, 2. From the side drawer, press on the "Hudson's" option
**Expected Results** | A sub-drawer should appear under the Hudson's option, listing both Whyte and South as options.

ID  | R24
--- | ---
**Description** | Create ability of sorting of comments in secondary app for bar owners	
**Setup** | 1. Go to the Parse dashboard, 2. Create a new user with the name knoxville_admin, and password of "knoxville" and associate it with Knoxville's bar ID.
**Instructions** | 1. Open the Tonight Bar Owner app, 2. Login as knoxville_admin, 3. Click the spinner to choose to sort by likes, 4. Use the spinner to sort by dislikes, 5. Use the spinner to sort by most recent
**Expected Results** | The comments in the list should then be sorted in the order that was selected in the spinner.

ID  | R25
--- | ---
**Description** | Create JUnit tests for application classes
**Setup** | N/A
**Instructions** | 1. Run the JUnit tests
**Expected Results** | All tests should pass


ID  | R26
--- | ---
**Description** | Allow uploading and viewing of videos to a venue page
**Setup** | N/A
**Instructions** | 1. Go to Knoxville's bar page, 2. Create a new comment, 3. Choose to take a video, 4. Post the comment
**Expected Results** | The video should be a part of the newly posted comment, and should be viewable by tapping the video.


ID  | R27
--- | ---
**Description** | Allow bar owners to choose their own background for their own venue page from the bar owner app
**Setup** | N/A
**Instructions** | 1. Login as "knoxville_admin" with password "knoxville_admin", 2. Choose "Upload background", 3. Choose a picture
**Expected Results** | From the main Tonight app, the background for Knoxville should now be the newly uploaded picture.