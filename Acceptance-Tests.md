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

# Sprint 5

ID  | R
--- | ---
**Description** | 
**Setup** | 
**Instructions** | 
**Expected Results** | 