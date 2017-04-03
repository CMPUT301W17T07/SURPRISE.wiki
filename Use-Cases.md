# Use Cases
* [1. CreateAccount](#1-createaccount)
* [2. AddMood](#2-addmood)
* [3. EditMood](#3-editmood)
* [4. DeleteMood](#4-deletemood)
* [5. ViewMoodDetails](#5-viewmooddetails)
* [6. View Mood History](#6-view-mood-history)
* [7. Filter Mood History](#7-filter-mood-history)
* [8. Send A Follow Request](#8-send-a-follow-request)
* [9. Accept A Follow Request](#9-accept-a-follow-request)
* [10. View Followee’s Moods](#10-view-followees-moods)
* [11. Mood Graph](#11-mood-graph)
* [12. View User's Moods Map](#12-view-users-moods-map)
* [13. View Followee’s Moods Map](#13-view-followees-moods-map)
* [14. Update Offline Changes](#14-view-everyones-mood-map)
* [15. Search For Users](#15-search-for-users)
* [16. CreateNearbyMoodMap](#16-createnearbymoodmap)
* [17. Edit Profile](#17-edit-profile)



-----------------------------------------------------------------------


# 1. CreateAccount

| Use Case Name | CreateAccount |
| :----|:----|
| Participating Actors | User
| Goal | Create a new account (name and profile image for user)
| Trigger | When user open the app the first time 
|Precondition| No current user account made
|Postcondition| Get a new account
|Qualities|System responds in under 1s for create account
|Constraints|Must have a user name
|Exceptions|Can’t use taken usernames (must be unique to the database) <br/> 1.System displays an error <br/> 2.system returns to create account page				
|Includes| N/A 
|Extends|N/A
|Related Artifacts|N/A
|Notes|
|Open Issues|

|Basic Flow |User Intention|System Responsibility|
| :----|:----|:----|
|||Determine if user has already created account on device|
|||If no previous account on device, prompt user to create a new user name|
||Submit creative username (optionally submit profile picture as well)||
|||If username already exists, prompt user to pick a new username, else create new account with given username|

-----------------------------------------------------------------------


# 2. AddMood

| Use Case Name | AddMood |
| :----|:----|
| Participating Actors | User |
| Goal | Add a new mood|
| Trigger | User wants to add a new mood |
|Precondition|User wants to add a new mood|
|Postcondition|Add a new mood to mood history and update information in their Followers list|
|Qualities|System responds in under 1s for updating new mood|
|Constraints|Update new mood to database and show it in user list with satisfy format|
|Exceptions|Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format if mood constraints are not met <br/> - i.e. uploaded image is larger than size constraint|				
|Includes|CreateAccount |
|Extends|N/A|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----|:----|:----|
||User want to add a now mood||
|||Check that the user submits the mood|
||Write the information about the new mood (message, location,specific image to represent mood...)||
|||Update to user mood list and database|

-----------------------------------------------------------------------

# 3. EditMood

| Use Case Name | EditMood |
| :----|:----|
| Participating Actors | User |
| Goal | User want to change a old mood|
| Trigger | User wants to edit a mood |
|Precondition|There is an old mood|
|Postcondition|Update the new information|
|Qualities|System responds in under 1s for update new information|
|Constraints|1.There is an existing mood in the database <br/>2.Satisfy mood format|
|Exceptions|Can’t add to database <br/> 1. system displays an error (error) <br/> 2. asking user to change the format if mode constraints are not met <br/> - i.e. image is larger than size constraint|				
|Includes| CreateAccount |
|Extends|Add Mood|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----|:----|:----|
||User want to change an old mood||
|||System check the event|
||User edit the old mood||
|||System update the new information for this mood|

-----------------------------------------------------------------------

# 4. DeleteMood

|Use Case Name         |  DeleteMood       |
|:--------------------|:-------|
|Participating Actors  |       User  |
|Goal                  |    Remove a selected mood     |
|Trigger               |User wants to delete his or her mood|
|Precondition          |There is a selected mood|
|Postcondition         |      Remove this selected mood/ update mood history list   |
|Qualities             |System responds in under 1s for remove this mood|
|Constraints           |Update database after remove|
|Exceptions            |         |				
|Includes              | CreateAccount       |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|         |       User want to remove a mood        |                     |
|          |              |Checks the event|
|          |              |System remove this mood, update the mood history list and also update the database|

-----------------------------------------------------------------------

# 5. ViewMoodDetails

|Use Case Name         |View Mood Details|
|:--------------------|:-------|
|Participating Actors  |User         |
|Goal                  | Displays details of a selected mood        |
|Trigger               |   Click on desired mood      |
|Precondition          |  Mood is visible to the user       |
|Postcondition         |    Displays selected moods details     |
|Qualities             |   System responds in under one seconds for display mood details      |
|Constraints           |  Moods must exist       |
|Exceptions            |   Cannot view mood details <br/> 1. system displays an error    |				
|Includes              |     CreateAccount    |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |  Chooses what mood details to display            |                     |
|          |              |   Displays all details for the given mood                  |

-----------------------------------------------------------------------

# 6. View Mood History

|Use Case Name         |    View Mood History     |
|:--------------------|:-------|
|Participating Actors  |  User       |
|Goal                  | Display user's mood history        |
|Trigger               | User wants to check his or her mood history       |
|Precondition          | User wants to view the mood history        |
|Postcondition         | Display a list of the user's mood history        |
|Qualities             | System responds in under 1s for list user's mood history        |
|Constraints           | Connect to internet        |
|Exceptions            | Can’t connect to internet <br/> 1.system displays an error (can’t connect internet)<br/> 2.asking user to check internet        |				
|Includes              | CreateAccount        |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          | User want to view their mood history            |                     |
|          |              | Checks the event                     |
|          |              | System get the list of mood history and display on screen                    |


-----------------------------------------------------------------------

# 7. Filter Mood History

|Use Case Name         | Filter Mood History        |
|:--------------------|:-------|
|Participating Actors  | User        |
|Goal                  | Filter either the user's mood history or the user’s following list’s moods and display them on the screen        |
|Trigger               | User wants to filter moods        |
|Precondition          | User has a mood history        |
|Postcondition         | Display a filtered mood history        |
|Qualities             | System responds in under 1s for list a filtering user's mood history        |
|Constraints           | 1. Filter mood history based on requirements (date, mood, time etc.) <br/> 2. Device is connected to the internet      |
|Exceptions            | Can’t connect to internet <br/> 1.system displays an error (can’t connect internet)<br/> 2.asking user to check internet        |				
|Includes              | View mood history, CreateAccount        |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          | User want to view their filtered mood history             |                     |
|          |              | Checks the event              |
|          |              | System get the list of mood history after filtering and displays on screen|

-----------------------------------------------------------------------

# 8. Send A Follow Request

|Use Case Name         | Send A Follow Request        |
|:--------------------|:-------|
|Participating Actors  | User        |
|Goal                  | Sends a request to another user to allow following of their moods        |
|Trigger               | User searches for another user and sends request         |
|Precondition          | User has an account/ User wants to follow somebody        |
|Postcondition         | Requested user is prompted to either accept or decline follow request and a “pending request” notification is provided to them        |
|Qualities             | System responds in under 1s for send a follow request        |
|Constraints           | Username should exist in database <br/> User does not already follow the desired user        |
|Exceptions            | Requested user can not already be followed        |				
|Includes              | CreateAccount        |
|Extends               | N/A        |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          | Search for desired user by username             |                     |
|          |              | Display available users with given username                    |
|          | Choose wanted followee             |                     |
|          |              | Send request to chosen followee and display “pending request”                    |

-----------------------------------------------------------------------

# 9. Accept A Follow Request

|Use Case Name         | Accept A Follow Request        |
|:--------------------|:-------|
|Participating Actors  | User        |
|Goal                  | Accept a request from another user        |
|Trigger               | Accept request       |
|Precondition          | Another user sends the user a request       |
|Postcondition         | User accepts the request and gains a follower        |
|Qualities             | System responds in under 1s for accepting a request        |
|Constraints           | 1.Connected to internet <br/> 2. Cannot send more than one request at a time  <br/> 3. User attempting to follow the user cannot already follow them        |
|Exceptions            | Too many requests were sent <br/> Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet        |				
|Includes              |    CreateAccount     |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          | Get a request message             |                     |
|          |              |  Display request message                   |
|          | Click one accept or refuse             |                     |
|          |              | Add current user to other’s following list or refuse request                    |

-----------------------------------------------------------------------

# 10. View Followee’s Moods

|Use Case Name         |View Followee’s Moods|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |User want to view their followee’s moods|
|Trigger               |Open the app or view homepage|
|Precondition          |User has an account and has followees|
|Postcondition         |View a list of moods from followees|
|Qualities             |System responds in under 1s for list of the followee’s mood|
|Constraints           |1.Connected to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet|				
|Includes              | CreateAccount, send a follow request|
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to view their followee’s mood, open the app visit homepage|                     |
|          |              |System checks the event of or user opens the app|
|          |              |Display user’s followee’s mood on home page|

-----------------------------------------------------------------------

# 11. Mood Graph

|Use Case Name         |Mood Graph|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |Show user’s most recent week of moods on a graph (line chart)|
|Trigger               |Users wants to view their moods from the most recent week on a graph|
|Precondition          |User has moods from most recent week to display|
|Postcondition         |Show user’s weekly moods on a graph|
|Qualities             |System responds in under 1s for generate the graph|
|Constraints           |1. Can connect to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet|				
|Includes              |      CreateAccount   |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 | Graph generates the average "mood score" for a user's moods in the most recent week. The mood score is calculated by averaging the mood values of feeling (for example: Happy:1, Sad: -1) <br/> Generate the graph based on score for each day in this week, and then connects points in a line graph       |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to view their weekly mood on a graph|                     |
|          |              |System Check the event|
|          || System generates user’s mood graph and displays it                     |

-----------------------------------------------------------------------

# 12. View User's Moods Map

|Use Case Name         |View User's Moods Map|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |Show user’s moods on a map|
|Trigger               |Users wants to display location based moods on map|
|Precondition          |User has location-based moods to display|
|Postcondition         |Show user’s moods on a map|
|Qualities             |System responds in under 1s for add location to an existing mood|
|Constraints           |User's device allows him or her to access their location / can connect to internet <br/> Displayed moods must have an embedded location|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/>   2.asking user to check internet <br/> <br/> Can’t get current location <br/>  1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |   CreateAccount      |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to view their own moods map|                     |
|          |              |System Check the event|
|          |User's chooses specific types of moods to display|                     |
|          |              |System display user’s mood map|

-----------------------------------------------------------------------

# 13. View Followee’s Moods Map

|Use Case Name         |View Followee’s Moods Map|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |Display user’s Followee’s moods map|
|Trigger               |User wants to display followee's moods map|
|Precondition          |User has followees and followees have location-based moods|
|Postcondition         |Display followee’s moods map on screen|
|Qualities             |System responds under one second for display followee’s moods map|
|Constraints           |User's device allows him or her to access their location/ can connect to internet <br/> User has a list of people that he or she follows <br/> Followees moods are location-based|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |    CreateAccount     |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to view their followee’s moods map |                     |
|          |              |System Check the event |
|          |User chooses to view their followee’s moods map|                     |
|          |              |System displays followee’s moods map|

-----------------------------------------------------------------------

# 14. Update Offline Changes

|Use Case Name         |Update Offline Changes|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |To make sure a user can add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.|
|Trigger               |When user is offline and wants to modify their moods  |
|Precondition          |User currently has offline status with changes/additions made|
|Postcondition         |Synchronizes all modifications with server|
|Qualities             |When use connect internet, mood change will update immediately|
|Constraints           |User can save offline data in phone (sufficient space is available)|
|Exceptions            |System do not have enough space for saving file <br/> 1.system show a message to remind people that need more space for saving offline data|				
|Includes              |       CreateAccount  |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User change mood when offline|                     |
|          |              |System check situation and know it is offline. Then save the data in phone |
|          |User connect with internet|                     |
|          |              |System update offline changes to online database|


-----------------------------------------------------------------------

# 15. Search For Users

|Use Case Name         |Search For Users|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |Search for a specific user by username|
|Trigger               |When user wants to search another user|
|Precondition          |User already exist in the database|
|Postcondition         |Finds the specific user with the searched characters  |
|Qualities             |System take 1s to find the person or people with the searched characters |
|Constraints           |The user should exist in our database <br/> The device should connect to internet |
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> Can’t use taken usernames (user do not exist in  database) <br/> 1.System displays an error <br/> 2.system ask user to input another user name|				
|Includes              |  CreateAccount       |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to search a specific user by name|                     |
|          |              |Get the input from user and check it is exist in database <br/> If exist, it will display in screen,else show an error|
|          |Find user or get a error message|                     |

-----------------------------------------------------------------------

# 16. CreateNearbyMoodMap

|Use Case Name         |CreateMoodMap|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |Generate a location based mood map based of recent moods within 5km|
|Trigger               |When the user wants to see a map of location based moods of nearby users|
|Precondition          |User is online and user allows app to use user’s current location|
|Postcondition         |Display location based moods based on user's selection|
|Qualities             |System take 1s to display nearby users|
|Constraints           |1.Connect to internet <br/> 2.allow app to get user’s current location <br/> 3.radius is 5km|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |   CreateAccount      |
|Extends               |Map|
|Related Artifacts     |         |
|Notes                 | As based on assignment requirement: "US 06.04.01 As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location."        |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User want to display their neighbors on map|                     |
|          |              |Go to map and show what user asked|
|          |Get information from map|                     |

-----------------------------------------------------------------------

# 17. Edit Profile

|Use Case Name         |Edit Profile|
|:--------------------|:-------|
|Participating Actors  |User|
|Goal                  |User changes profile information (username and profile picture)|
|Trigger               |When user edits their profile|
|Precondition          |User has an account|
|Postcondition         |Account information is changed (picture or/and username)|
|Qualities             |Take 1s to change profile and update to database|
|Constraints           |Updates satisfy photo size constraints and username is uinque|
|Exceptions            |Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format (photo size/username)|				
|Includes              |   CreateAccount      |
|Extends               |Create account|
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------|:------------|:-------------------|
|          |User wants to edit profile|                     |
|          |              |System shows user an edit profile screen|
|          |User chooses new profile picture or/and username |                     |
|          |              |System updates profile|