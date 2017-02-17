left align | centered | right align
--- | :---: | ---:
*Italics* | `in a box` | **bold**
Example | of how | to do

-----------------------------------------------------------------------


# CreateAccount
| Use Case Name | CreateAccount |
| :----:|:----:|
| Participating Actors | User, system |
| Goal | Create a new account (name,images, birthday,description for himself/herself ...)|
| Trigger | When user open the app the first time |
|Precondition|No current user account made|
|Postcondition|Get a new account|
|Qualities|System responds in under 1s for create account|
|Constraints|Must have a user name|
|Exceptions|Can’t use taken usernames (must be unique to the database) <br/> 1.System displays an error <br/> 2.system returns to create account page|				
|Includes|N/A|
|Extends|N/A|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----:|:----:|:----:|
|||Determine if user has already created account on device|
|||If no previous account on device, prompt user to create a new user name|
||Submit creative username||
|||If username already exists, prompt user to pick a new username, else create new account with given username|

-----------------------------------------------------------------------


# AddMood
| Use Case Name | AddMood |
| :----:|:----:|
| Participating Actors | User |
| Goal | Add a new mood|
| Trigger | Click add button |
|Precondition|User want to add a new mood|
|Postcondition|Add a new mood to mood history and update information in their Followers list|
|Qualities|System responds in under 1s for updating new mood|
|Constraints|Update new mood to database and show it in user list with satisfy format|
|Exceptions|Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format|				
|Includes|Create account |
|Extends|N/A|
|Related Artifacts|N/A|
|Notes||
|Open Issues||

|Basic Flow |User Intention|System Responsibility|
| :----:|:----:|:----:|
||User want to add a now mood||
|||Check the event of click button|
||Write the information about the new mood (massage, location,specific image to represent mood...)||
|||Update to user mood list and database|

-----------------------------------------------------------------------

# EditMood
| Use Case Name | EditMood |
| :----:|:----:|
| Participating Actors | User |
| Goal | User want to change a old mood|
| Trigger | Click edit button |
|Precondition|There is an old mood|
|Postcondition|Update the new information|
|Qualities|System responds in under 1s for update new information|
|Constraints|Update the change for an exist mood to the database|
|Exceptions|Can’t add to database <br/> 1.system displays an error (format error) <br/> 2.asking user to change the format|				
|Includes|Create account |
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

# DeleteMood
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
|Includes              |         |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|      User want to remove a mood, click on remove button    |              |                     |
|          |              |Check the event of click remove button|
|          |              |System remove this mood, update the mood history list and also update the database|

-----------------------------------------------------------------------

# ViewMoodDetails
|Use Case Name         |View Mood Details|
|:--------------------:|:-------:|
|Participating Actors  |User         |
|Goal                  | Displays details of a selected mood        |
|Trigger               |   Click on wanted mood      |
|Precondition          |  Mood display must be present and have at least one mood in it       |
|Postcondition         |    Displays selected moods details     |
|Qualities             |   System responds in under one seconds for display mood details      |
|Constraints           |  Must have a mood       |
|Exceptions            |   Can’t connect to internet |
                       |    1.system displays an error (can’t connect internet) |
                       |    2.asking user to check internet      |				
|Includes              |         |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |  Chooses what mood details to display            |                     |
|          |              |   Displays all details for the given mood                  |
|          |              |                     |
|          |              |                     |

-----------------------------------------------------------------------

# MoodName
|Use Case Name         |         |
|:--------------------:|:-------:|
|Participating Actors  |         |
|Goal                  |         |
|Trigger               |         |
|Precondition          |         |
|Postcondition         |         |
|Qualities             |         |
|Constraints           |         |
|Exceptions            |         |				
|Includes              |         |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |              |                     |
|          |              |                     |
|          |              |                     |
|          |              |                     |

-----------------------------------------------------------------------

# MoodName
|Use Case Name         |         |
|:--------------------:|:-------:|
|Participating Actors  |         |
|Goal                  |         |
|Trigger               |         |
|Precondition          |         |
|Postcondition         |         |
|Qualities             |         |
|Constraints           |         |
|Exceptions            |         |				
|Includes              |         |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |              |                     |
|          |              |                     |
|          |              |                     |
|          |              |                     |

-----------------------------------------------------------------------

# MoodName
|Use Case Name         |         |
|:--------------------:|:-------:|
|Participating Actors  |         |
|Goal                  |         |
|Trigger               |         |
|Precondition          |         |
|Postcondition         |         |
|Qualities             |         |
|Constraints           |         |
|Exceptions            |         |				
|Includes              |         |
|Extends               |         |
|Related Artifacts     |         |
|Notes                 |         |
|Open Issues           |         |

|Basic Flow|User Intention|System Responsibility|
|:--------:|:------------:|:-------------------:|
|          |              |                     |
|          |              |                     |
|          |              |                     |
|          |              |                     |
