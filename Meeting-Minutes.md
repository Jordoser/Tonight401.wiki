# Meeting Minutes
[Meeting 1 - 2015/01/16](#meeting-1)  
[Meeting 2 - 2015/01/23](#meeting-2)  
[Meeting 3 - 2015/01/30](#meeting-3)  
[Meeting 4 - 2015/02/06](#meeting-4)  
[Meeting 5 - 2015/02/13](#meeting-5)  
[Meeting 6 - 2015/02/27](#meeting-6)   
[Meeting 7 - 2015/03/06](#meeting-7)  
[Meeting 8 - 2015/03/13](#meeting-8)  
[Meeting 9 - 2015/03/20](#meeting-9)  
[Meeting 10 - 2015/03/27](#meeting-10)  
[Meeting 11 - 2015/03/31](#meeting-11)   
  
## Meeting 1
Client Meeting  
Jan 16, 2015

Nightlife app – cool/social media-ish

**- Discussed functionality with client**   

    food places? - low priority
    Information is the backbone  
    every club by location  
    specials, djs, type of music, cover  
    making money off buying tickets – pub crawls, entrance  
    chat wall – anonymous, per club, can only write if in area  
    common chat wall displaying popular  
    prototype to pitch to clients – Graphic design to come later 
 
    Design from an app called Circle  

**- Showed client picture mockup**  

    http://i.imgur.com/dgEDSaI.gif

**- Questions posed to client**  

   1. What versions of Android/iOS are we supporting?  
       _android to start_ 
   2. User Interface. Is there any specific color or design style the client wants?  
       _White/teal, designers to be brought in if app takes off_
   3. What structures do they already have, and what should we be responsible for? (ex. Databases, servers) 
       _No work has been started_  
   4. Specifics about the login/account system and how it should work  
       _no login – create own name on every post_  
   5. To what extent should we work on the dashboard for inputting information? (Should we include full UI or is a simple website “good enough”)  
       _functional over pretty_  
   6. How does a bar get their establishment listed in the app?  
       _Can send requests to be added, but can not sign up themselves_  
   7. When viewing venues in the city, do we integrate this with a map such as Google maps, or do we simply list the addresses?  
       _Maps – low priority more list of clubs to start with prototype_  
   8. Define the need for extensibility in the context of the app  
     _Quick – response time, Usability, Strong backbone – looking for Scalability_  
   9. How to display likes?
       _Looking at deletes instead of likes. Too many deletes will remove a comment (not a priority)/Reddit style voting_
   10. Security needs?  
       _Not right now_  
   11. Spontaneous username = no login page at all?  
       _No login, Users just type a display name (Later versions to add banning of users)_  
   12. Where are buttons for posting to bar page or comments?  
       _Input for comments remain at bottom of screen_  
   13. Will there be a special interface for bars to use and/or display?  
       _Website to display the feed for each bar_  
 
**- Questions for the future**  

    How can implement ticket buying functionality?  
    How do we track these purchases?  

## Meeting 2
Developer Meeting  
Jan 23, 2015

**- Finalized Requirements Documentation**  
    Changed some of the story point values for each of the user stories.  
    Added a couple of optional user stories.  

**- Began looking at classes required for app**  
![Classes](https://farm9.staticflickr.com/8566/16186830418_cff4b89485_b.jpg)

**- Future considerations**  
    Need to ask client how he would like user comments sorted

## Meeting 3
Client Meeting  
Jan 30, 2015

**-Showed Storyboards to client**  
    Wants to have web interface developed early  
    Using Parse for first iteration of placing data in database.  
    Own dashboard to come at later iteration  

**-Client went over User Stories**  
    Added user story – Only take photos in the moment, don't add pictures from stored photos on device

**-Formatting of Comments**  
    For individual Bars – most recent with best comment at top  
    Main wall - most popular comments from all bars come first  

**-Other Notes**  
    Proximity posting not important at current moment – hard for people to ask questions about bar scene from home  
    Will try to implement location feature but also have to ability to turn on and off from backend  

**-For future**  
    Will contact client once project reviews are done with other groups  
    Discuss any adjustments that may need to be made

## Meeting 4
Developer Meeting  
Feb 6, 2015

**-Reviewed Work Completed So Far**   
    Android sliding bar interface  
    Parse connectivity  

**-Preliminary Design of Database tables**  

| ![Tables](https://farm9.staticflickr.com/8597/16503406131_afb04c329d_h.jpg) | ![Tables](https://farm8.staticflickr.com/7427/16318861139_125aee9f0d_b.jpg) |  
|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|
**-Received feedback form TA**  
R01 isn't really a user story, it's more of a design decision.  

End of Sprint Checklist Info  
Architecture = UML Diagram  
Acceptance Tests, look for template online.  

## Meeting 5
Client Meeting  
Feb 13, 2015

-Live App Demo - Went well, client liked what he saw so far  

*Client comments*  
- Keep drawer loading from left. Start venue activity but transitioning from left through drawer  
- Concerns about being able to bring GUI designer in and how hard editing will be  
- Tell user no internet connection – shut down app  
- Loss of connection will not allow posting – notify user that post was not sent  
- test for connectivity before sending any post  

-next sprint will be brunt of work – most usability  
-Should be done early in sprint, may have time to work on extras before next client meeting  

## Meeting 6  
Client Meeting    
Feb 27, 2015  

Demoed app for client - Seemed happy at way things were flowing so far

*Client comments*  
- Reminder for placing picture at the top behind bar information display  
- info button to be placed in bar description block  
- With no internet connection – let user know and exit app <- new user requirement  

Discussed with clients some web based coding techniques and design philosophies

*Colors*  
White/Teal/Grey/Pink  
www.robinhood.com - as an example of colour schemes  
kayak app – as an example of functionality  
hex codes too come 

## Meeting 7  
Developer Meeting    
Mar 06, 2015 

Reviewed progress on current sprint.  
Slightly ahead of schedule for sprint.  

Tasks currently incomplete:
* uploading videos and photos 
* checking for internet connectivity 
* move username button from main screen to comment bar on venue screen
* display current username above post when posting 
* Enforce photo/video size limitations
* Create function to return venue name when given venue ID
* Reset text color bug <- for Jordan 

Make sure to upload both this weeks acceptance tests as well as next weeks at the end of this sprint

## Meeting 8  
Client Meeting    
Mar 13, 2015

Client did not show up for the meeting in eHub.  

A list of questions were sent to the client that we had regarding the app.  
- How would you like comments to physically appear within the app? Something along the lines of how twitter looks?  
_Wants comments to look facebook like_
- To show implementation of the GPS functionality, we thought that we could allow posts from anywhere but only allow photos/videos to be posted if you were at the venue. Is this a good idea?   
_Client thought this would be a great idea_ 
- To allow bar owners the ability to delete posts, we've thought about creating a second app that would be  specifically for them. Eventually, you could monetize this app and sell deletes for the bar owners.   
_Client thought this also would be excellent_
- How do we want to differentiate between bars that have the same name? (Hudson's, Brewhouse etc...) Three possible options:
    1. Subtext with location beside logo
    2. Color coordination between areas and venues
    3. Make a sub-menu when a venue is selected that has multiple locations

_Client agreed option #3 would be the cleanest_

Personally, the team believes that the third option would be the cleanest.

## Meeting 9  
Developer Meeting    
Mar 20, 2015

Discussed team progress 
- Secondary app is coming along, a little buggy at the moment
- Refresh likes is done
- Comment Activity is done functionality wise
- Geolocation for comment pictures should be done

Made mock-up for how we want voting to look (will be based on client approval)  
![Rating?](https://farm8.staticflickr.com/7586/16687310448_b06dd2727e_o.jpg)

Look at adding JUnit testing for source code - Helpful for future teams who want to work with code

## Meeting 10 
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

## Meeting 11 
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