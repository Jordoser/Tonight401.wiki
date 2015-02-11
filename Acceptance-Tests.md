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

ID  | R
--- | ---
**Description** | 
**Setup** | 
**Instructions** | 
**Expected Results** | 