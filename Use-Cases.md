# useCaseTest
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
ws.Cell("a1").Value = "Merged Column(1) of Range (F2:G8)";
ws.Cell("a1").Style.Alignment.WrapText = true;
ws.Range("a1:b1").Column(1).Merge();