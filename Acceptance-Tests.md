# Sprint 1

ID  | R01
--- | ---
**Description** | As a user, I want to be able to view the list of venues located in any part of the city.
**Setup** | 1. Add bar name Knoxvilles's into database, 2. Add bar name Hudson's into database
**Instructions** | 1. Open the app on an Android device, 2. Open the navigation drawer on the left side after the splash screen ends
**Expected Results** | Knoxville's and Hudson's should be listed in the navigation drawer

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

#Sprint 2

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

ID  | R18
--- | ---
**Description** | As a user, I want to see the ten most recent comments on a venue wall.
**Setup** | 1. Go to Knoxville's wall, 2. Make ten new comments on Knoxville's wall
**Instructions** | 1. Load Knoxville's wall
**Expected Results** | Knoxville's wall should display the ten new comments that have been just created, in descending order based on time created.

# Sprint 3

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
**Expected Results** | The image attached should be resized to be under 250x250 pixels and videos should be under 10 seconds.

ID  | R07
--- | ---
**Description** | Display the time of the comments, when they were posted to the wall
**Setup** | 1. Go to the Parse database, 2. Go to the Venue table, 3. Create a new bar named "Hudson's"
**Instructions** | 1. Open the Tonight app, 2. Go to Hudson's wall, 3. Post a new comment
**Expected Results** | The time of the newly posted comment should display "0 seconds ago". Time of post for any other comments should reflect their time of post as well.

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

ID  | R20
--- | ---
**Description** | Check for internet connection upon opening the app, and exit when no connection detected
**Setup** | N/A
**Instructions** | 1. Turn on your phone's internet connection, 2. Open the Tonight app, 3. Close the Tonight app, 4. Turn off your phone's internet connection, 5. Open the Tonight app
**Expected Results** | The splash screen should transition to the main activity/main wall if there is an internet connection, and exit when there is no internet connection.

# Sprint 4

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

# Sprint 5

ID  | R23
--- | ---
**Description** | Create sub-drawers for the bars that have more than one location.
**Setup** | 1. Go to the Parse dashboard, 2. Create multiple "Hudson's", one at Whyte and one at South.
**Instructions** | 1. Open the Tonight app, 2. From the side drawer, press on the "Hudson's" option
**Expected Results** | A sub-drawer should appear under the Hudson's option, listing both Whyte and South as options.

ID  | R05
--- | ---
**Description** | Create function to allow compression of video and uploading to Parse in comment
**Setup** | N/A
**Instructions** | 1. Open the Tonight app, 2. Go to Knoxville's wall, 3. Record a video to the maximum length and comment and post it to the wall
**Expected Results** | Parse should be able to accept the video, and going to the dashboard and opening the video from a computer should result in the same video that was recorded.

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