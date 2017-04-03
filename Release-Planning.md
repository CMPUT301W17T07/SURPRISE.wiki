## Release Plan

##### Table of Contents
* [ Major use cases for Project Part 4](#major-use-cases-for-project-part-4)  
* [ Use cases to be deferred for Project Part 5](#use-cases-to-be-deferred-for-project-part-5)   
* [ Part 5 Completed](#part-5-completed)

This is our tentative release plan for the Moody application. We have divided up the use cases we devised for our application, and assigned them to either project part 4 or 5 based on their value to the core functionality. The use cases and user interface screens are numbered accordingly to how they are listed on the use cases/user interface pages.

If major hiccups arise during development the functionality of project part 5 will be scaled back to focus exclusively on the requirements explicitly requested for the assignment.

## Major use cases for Project Part 4 
March 13th - 

Initial plan presented first. Completed work presented next.

#### Initial Plan

Note: Plan to test out synching of information from offline to online during part 4 and complete it early in part 5. Social situation implementation detailed in user interface screen 5 will be scaled back for project part 4 (the ability to tag users within a mood). For project part 4, we will focus on implementing the simpler social situation scenario outlined in the assignment (indicating whether the user is: alone, with someone else, in a crowd, etc.).

| Use Case Name | Relevant User Interface Screens | Internal Deadlines|
| :----|:----|:----|
|1. Create Account |   1 | March 4 
|2. Add Mood |  4, 5  |March 4 
|3. Edit Mood  | 8| March 10 
|4. Delete Mood  | 7| March 4 
|5. View Mood Details | 3 | March 6 
|6. View Mood History  | 6| March 6 
|8. Send a Follow Request | 15|  March 10 
|9. Accept a Follow Request | 9| March 10 
|10. View Followee's Moods | 2  | March 10 
|15. Search for Users  | 15 | March 8 

#### Update (Completion of Part 4)

|Use Case Name | Relevant User Interface Screens | Internal Deadlines | Completed User Stories|
| :----|:----|:----|:----|
|1. Create Account |   1 | March 4 | 03.01.01
|2. Add Mood |  4, 5  |March 4 | 01.01.01, 01.02.01, 02.01.01, 02.02.01, 02.03.01, 02.04.01
|3. Edit Mood  | 8| March 10 | 01.05.01
|4. Delete Mood  | 7| March 4 | 01.06.01
|5. View Mood Details | 3 | March 6 | US 01.04.01
|6. View Mood History  | 6| March 6 | US 01.03.01, 04.01.01
|7. Filter Mood History  | 13, 14 | March 20 | 04.03.01, 04.04.01
|15. Search for Users  | 15 | March 8| N/A

##### User Stories: 14/26 Completed for Project Part 4

## Use cases to be deferred for Project Part 5
APRIL 3 -

##### Updated (Release plan for part 5 updated after completion of project part 4)

| Use Case Name | Relevant User Interface Screens | Internal Deadlines | Priority | User Stories to Complete|
| :----|:----|:----|:----|:----|
|7. Filter Mood History  | 13, 14 | March 22 | Medium | 04.02.01, 05.04.01, 05.05.01, 05.06.01
|8. Send a Follow Request | 15|  March 20 | High | 05.01.01
|9. Accept a Follow Request | 9| March 20 | High | 05.02.01
|10. View Followee's Moods | 2  | March 20 | High | 05.03.01
|11. Achievements | | April 1 | Low (Optional "WOW feature") | 
|12. View User's Moods Map  | 16, 17 |March 25| Medium | 06.01.01, 06.02.01
|13. View Followee's Moods Map  | 16, 17 | March 25| Medium |06.03.01
|14. Update Offline Changes  | | March 16 | High | 07.01.01
|16. CreateNearbyMoodMap   | 16, 17 | March 25 |Medium | 06.04.01
|17. Edit Profile  | 10 | April 1 | Low (optional feature) | 
|Additional UI Screens and Features (i.e. follower screen, following screen, social situation etc.) | 11, 12 | April 1| Low (optional feature) |  


## Part 5 Completed

| Use Case Name | Relevant User Interface Screens  | User Stories Completed|
| :----|:----|:----|
|7. Filter Mood History  | 13, 14  | 04.02.01, 05.04.01, 05.05.01, 05.06.01
|8. Send a Follow Request | 15| 05.01.01
|9. Accept a Follow Request | 9| 05.02.01
|10. View Followee's Moods | 2   05.03.01
|11. Achievements | | Low (Optional "WOW feature") | 
|12. View User's Moods Map  | 16, 17 | 06.01.01, 06.02.01
|13. View Followee's Moods Map  | 16, 17 |06.03.01
|14. Update Offline Changes  | | 07.01.01
|16. CreateNearbyMoodMap   | 16, 17 | 06.04.01
|17. Edit Profile  | 10 |  
|Additional UI Screens and Features (i.e. follower screen, following screen, social situation etc.) | 11, 12 | 

##### User Stories: 26/26 Completed for Project Part 4

##### Future Work

We completed all required user stories for our Moody application, but there is still a number of features that we would like to implement. In this section, we will discuss the future work that we would have liked to have accomplished had time permitted us to do so. 

* Profile pictures (allow users to select profile pictures, and have them displayed on their profile and to their followers)
* Viewing other user's profile pages
* Viewing User's Follower & Following Lists (nearly had implementation for all of this, but ran out of time to display to effectively display this data in the application)
* Restructure the way we handle calls to the server (Ideally, we'd like to minimize calls to the server when in online mode. Having the application make fewer calls to the server, and use offline storage more effectively)
* Allow the user to initiate calls to the server by scrolling up on timeline page 
* Have loading animations for server calls (loading wheel that is seen on many other applications)



