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
* [11. Add Location To Existing Mood](#11-add-location-to-existing-mood)
* [12. View Your Moods Map](#view-your-moods-map)
* [13. View Followee’s Moods Map](#13-view-followees-moods-map)
* [14. View Everyone's Mood Map](#14-view-everyones-mood-map)
* [15. Update Offline Changes](#15-view-everyones-mood-map)
* [16. Search For Users](#16-search-for-users)
* [17. Show Nearby Users](#17-show-nearby-users)
* [18. Change Profile Picture](#18-change-profile-picture)



-----------------------------------------------------------------------


#1. CreateAccount
| Use Case Name | CreateAccount |
| :----:|:----:|
| Participating Actors | User|
| Goal | Create a new account (name,images, birthday,description for user)|
| Trigger | When user open the app the first time |
|Precondition|No current user account made|
|Postcondition|Get a new account|
|Qualities|System responds in under 1s for create account|
|Constraints|Must have a user name|
|Exceptions|Can’t use taken usernames (must be unique to the database) <br/> 1.System displays an error <br/> 2.system returns to create account page|				
|Includes| N/A |
|Extends|N/A|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----:|:----:|:----:|
|||Determine if user has already created account on device|
|||If no previous account on device, prompt user to create a new user name|
||Submit creative username (optionally submit profile picture as well)||
|||If username already exists, prompt user to pick a new username, else create new account with given username|

-----------------------------------------------------------------------


#2. AddMood
| Use Case Name | AddMood |
| :----:|:----:|
| Participating Actors | User |
| Goal | Add a new mood|
| Trigger | user wants to add a new mood |
|Precondition|user wants to add a new mood|
|Postcondition|Add a new mood to mood history and update information in their Followers list|
|Qualities|System responds in under 1s for updating new mood|
|Constraints|Update new mood to database and show it in user list with satisfy format|
|Exceptions|Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format|				
|Includes|CreateAccount |
|Extends|N/A|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----:|:----:|:----:|
||User want to add a now mood||
|||Check that the user submits the mood|
||Write the information about the new mood (message, location,specific image to represent mood...)||
|||Update to user mood list and database|

-----------------------------------------------------------------------

#3. EditMood
| Use Case Name | EditMood |
| :----:|:----:|
| Participating Actors | User |
| Goal | User want to change a old mood|
| Trigger | User wants to edit a mood |
|Precondition|There is an old mood|
|Postcondition|Update the new information|
|Qualities|System responds in under 1s for update new information|
|Constraints|1.There is an existing mood in the database <br/>2.Satifly mood format|
|Exceptions|Can’t add to database <br/> 1.system displays an error (error) <br/> 2.asking user to change the format|				
|Includes| CreateAccount |
|Extends|Add Mood|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----:|:----:|:----:|
||User want to change an old mood||
|||System check the event of click edit button|
||User edit the old mood||
|||System update the new information for this mood|

-----------------------------------------------------------------------

#4. DeleteMood
|Use Case Name         |  DeleteMood       |
|:--------------------:|:-------:|
|Participating Actors  |       User  |
|Goal                  |    Remove a selected mood     |
|Trigger               |User click on remove button|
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
|:--------:|:------------:|:-------------------:|
|         |       User want to remove a mood, click on remove button        |                     |
|          |              |Check the event of click remove button|
|          |              |System remove this mood, update the mood history list and also update the database|

-----------------------------------------------------------------------

#5. ViewMoodDetails
|Use Case Name         |View Mood Details|
|:--------------------:|:-------:|
|Participating Actors  |User         |
|Goal                  | Displays details of a selected mood        |
|Trigger               |   Click on wanted mood      |
|Precondition          |  Mood display must be present and have at least one mood in it       |
|Postcondition         |    Displays selected moods details     |
|Qualities             |   System responds in under one seconds for display mood details      |
|Constraints           |  Must have a mood       |
|Exceptions            |   Can’t connect to internet <br/> 1.system displays an error (can’t connect internet)<br/> 2.asking user to check internet      |				
|Includes              |     CreateAccount    |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |  Chooses what mood details to display            |                     |
|          |              |   Displays all details for the given mood                  |

-----------------------------------------------------------------------

#6. View Mood History
|Use Case Name         |    View Mood History     |
|:--------------------:|:-------:|
|Participating Actors  |  User       |
|Goal                  | Display all mood history        |
|Trigger               | User click on profile button        |
|Precondition          | User want to view the mood history        |
|Postcondition         | Display a list of history mood        |
|Qualities             | System responds in under 1s for list user's mood history        |
|Constraints           | Connect to internet        |
|Exceptions            | Can’t connect to internet <br/> 1.system displays an error (can’t connect internet)<br/> 2.asking user to check internet        |				
|Includes              | CreateAccount        |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          | User want to view their mood history, click on profile button             |                     |
|          |              | Check the event of click on profile button                    |
|          |              | System get the list of mood history and display on screen                    |

-----------------------------------------------------------------------

#7. Filter Mood History
|Use Case Name         | Filter Mood History        |
|:--------------------:|:-------:|
|Participating Actors  | User        |
|Goal                  | Filter either the user's mood history or the user’s following list’s moods and display them on the screen        |
|Trigger               | Click on Filter button        |
|Precondition          | User want to Filter and view their mood history        |
|Postcondition         | Display a filtering mood history        |
|Qualities             | System responds in under 1s for list a filtering user's mood history        |
|Constraints           | Filter mood history by requirement (date, mood, last week etc.)       |
|Exceptions            | Can’t connect to internet <br/> 1.system displays an error (can’t connect internet)<br/> 2.asking user to check internet        |				
|Includes              | View mood history, CreateAccount        |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          | User want to view their filtering mood history, click on filter button             |                     |
|          |              | Check the event of click on filter button                    |
|          |              | System get the list of mood history after filter and display on screen|

-----------------------------------------------------------------------

#8. Send A Follow Request
|Use Case Name         | Send A Follow Request        |
|:--------------------:|:-------:|
|Participating Actors  | User        |
|Goal                  | Sends a request to another user to allow following of moods        |
|Trigger               | Search for user or go through follower lists and request a follow        |
|Precondition          | User has an account/ User wants to follow somebody        |
|Postcondition         | Requested user is prompted to either accept or decline follow request and displays “pending request” for pending followee        |
|Qualities             | System responds in under 1s for send a follow request        |
|Constraints           | Username should exist in database <br/> Search user by username or people nearby        |
|Exceptions            | Requested user can not already be followed        |				
|Includes              | CreateAccount        |
|Extends               | N/A        |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          | Search for wanted user by username             |                     |
|          |              | Display available users with given pattern                    |
|          | Choose wanted followee             |                     |
|          |              | Send request to chosen followee and display “pending”                    |

-----------------------------------------------------------------------

#9. Accept A Follow Request
|Use Case Name         | Accept A Follow Request        |
|:--------------------:|:-------:|
|Participating Actors  | User        |
|Goal                  | Accept a request from another user        |
|Trigger               | Click on accept button        |
|Precondition          | Have an account and other people can see this account        |
|Postcondition         | Accept this request        |
|Qualities             | System responds in under 1s for accepting a request        |
|Constraints           | 1.Connect to internet <br/> 2.can not send more than one required at same time         |
|Exceptions            | Sent too many request <br/> Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet        |				
|Includes              |    CreateAccount     |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          | Get a request message             |                     |
|          |              |  Display request message                   |
|          | Click one accept or refuse             |                     |
|          |              | Add current user to other’s following list or refuse request                    |

-----------------------------------------------------------------------

#10. View Followee’s Moods
|Use Case Name         |View Followee’s Moods|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |User want to view their followee’s moods|
|Trigger               |Open the app or click on home button|
|Precondition          |User have an account and have followees|
|Postcondition         |View a list of moods form followee|
|Qualities             |System responds in under 1s for list the followee’s mood|
|Constraints           |1.Connect to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet|				
|Includes              | CreateAccount, send a follow request|
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to view their followee’s mood, open the app or click on home button|                     |
|          |              |System Check the event of click on home button or user just open the app|
|          |              |Display user’s followee’s mood on home page|

-----------------------------------------------------------------------

#11. Add Location To Existing Mood
|Use Case Name         |Add Location To Existing Mood|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Add location to existing mood|
|Trigger               |User click on edit button, choose add location|
|Precondition          |There is an existing mood|
|Postcondition         |Add location to this existing mood|
|Qualities             |System responds in under 1s for add location to an existing mood|
|Constraints           |Have GPS signal / can connect to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |      CreateAccount   |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User wants to add location to an existing mood, click on edit button|                     |
|          |              |System Check the event of click on edit button|
|          |User edit location|                     |
|          |              |System add location to this existing mood and save to database|

-----------------------------------------------------------------------

#12. View Your Moods Map
|Use Case Name         |View Your Moods Map|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Show all user’s mood in a map|
|Trigger               |Click on map button|
|Precondition          |Have an account / user wants to view their moods map|
|Postcondition         |Show user’s mood in a map|
|Qualities             |System responds in under 1s for add location to an existing mood|
|Constraints           |Have GPS signal / can connect to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/>   2.asking user to check internet <br/> <br/> Can’t get current location <br/>  1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |   CreateAccount      |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to view their own moods map and click on map button|                     |
|          |              |System Check the event of click on edit button|
|          |User choose to view himself|                     |
|          |              |System display user’s mood map|

-----------------------------------------------------------------------

#13. View Followee’s Moods Map
|Use Case Name         |View Followee’s Moods Map|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Display user’s Followee’s moods map|
|Trigger               |Click on map button|
|Precondition          |User has an account / User wants to view their followee’s moods map|
|Postcondition         |Display followee’s moods map on screen|
|Qualities             |System responds under one second for display followee’s moods map|
|Constraints           |Have GPS signal / can connect to internet|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |    CreateAccount     |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to view their followee’s moods map and click on map button|                     |
|          |              |System Check the event of click on map button|
|          |User choose to view their followee’s moods map|                     |
|          |              |System display followee’s moods map|

-----------------------------------------------------------------------

#14. View Everyone's Mood Map
|Use Case Name         |View Everyone's Mood Map|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Display everyone’s mood on map|
|Trigger               |User click on map button|
|Precondition          |User has an account / User want to view everyone’s mood map|
|Postcondition         |Display everyone’s mood map|
|Qualities             |System responds under one second for display everyone’s mood map|
|Constraints           |Only displays moods within a 5km radius of current location|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |     CreateAccount    |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to view everyone’s moods map within 5km and click on map button|                     |
|          |              |System Check the event of click on map button|
|          |User chooses view everyone|                     |
|          |              |System display everyone’s mood map|

-----------------------------------------------------------------------

#15. Update Offline Changes
|Use Case Name         |Update Offline Changes|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |To make sure user can change their mood offline|
|Trigger               |When use offline  |
|Precondition          |Current offline status with changes/additions made|
|Postcondition         |Puts all changes/additions online|
|Qualities             |When use connect internet, mood change will update immediately|
|Constraints           |User can save offline data in phone(enough space )|
|Exceptions            |System do not have enough space for saving file <br/> 1.system show a message to remind people that need more space for saving offline data|				
|Includes              |       CreateAccount  |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User change mood when offline|                     |
|          |              |System check situation and know it is offline. Then save the data in phone |
|          |User connect with internet|                     |
|          |              |System update offline changes to online database|


-----------------------------------------------------------------------

#16. Search For Users
|Use Case Name         |Search For Users|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Search for a specific user by username|
|Trigger               |When use want to search a user|
|Precondition          |User already exist in our database|
|Postcondition         |Find the specific user with name |
|Qualities             |System take 1s to find the person by name |
|Constraints           |The user should exist in our database <br/> The device should connect to internet |
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> Can’t use taken usernames (user do not exist in  database) <br/> 1.System displays an error <br/> 2.system ask user to input another user name|				
|Includes              |  CreateAccount       |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to search a specific user by name|                     |
|          |              |Get the input from user and check it is exist in database <br/> If exist, it will display in screen,else show an error|
|          |Find user or get a error message|                     |

-----------------------------------------------------------------------

#17. Show Nearby Users
|Use Case Name         |Show Nearby Users|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Get user mood and location from map|
|Trigger               |When user want to see their nearby user|
|Precondition          |Online and allow app to use user’s current location|
|Postcondition         |Display nearby users|
|Qualities             |System take 1s to display nearby users|
|Constraints           |1.Connect to internet <br/> 2.allow app to get user’s current location <br/> 3.radius is 5km|
|Exceptions            |Can’t connect to internet <br/> 1.system displays an error (can’t connect internet) <br/> 2.asking user to check internet <br/> <br/> Can’t get current location <br/> 1.system displays an error (can’t get current location) <br/> 2.asking user to check setting|				
|Includes              |   CreateAccount      |
|Extends               |Map|
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to display their neighbors on map|                     |
|          |              |Go to map and show what user asked|
|          |Get information from map|                     |

-----------------------------------------------------------------------

#18. Change Profile Picture
|Use Case Name         |Change Profile Picture|
|:--------------------:|:-------:|
|Participating Actors  |User|
|Goal                  |Change the Profile Picture for himself/herself|
|Trigger               |When user click their image|
|Precondition          |Have a profile picture but user want to change|
|Postcondition         |Change the picture|
|Qualities             |Take 1s to change picture and update to database|
|Constraints           |Update a satisfy format|
|Exceptions            |Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format|				
|Includes              |   CreateAccount      |
|Extends               |Create account|
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |User want to change picture|                     |
|          |              |System show an view let user change picture |
|          |User choose picture |                     |
|          |              |System update picture to database|
|          |User change the picture|                     |