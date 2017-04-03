## Response to TA Feedback - Project Part 2

#### Requirements Specification:

* fixed center alignment of use cases
* more explicitly addressed the size constraint of images in the use cases
    * previously we addressed the size constraint by stating the a mood would have to satisfy the outlined constraints for   being added or edited (image size, message character length, etc.)
* Use case 16 was re-written to better reflect assignment specifications
* Noted advice about qualities 


#### Release Planning

* Updated release plan to be more specific of which use cases, and user stories need to be completed when
* Plan to update release plan as we go along to include specific elements of each use case/user interface are being worked on/still need to be implemented

#### User Interface Mockup and Storyboard

* Noted that certain elements of UI and storyboard are beyond basic scope of assignment requirements (i.e. ability to view follower and follower lists and respective counts) and are considering them as additional features only to be implemented if time permits towards the end of project part 5

## Response to TA Feedback - Project Part 3

Restructured UML diagram and added notes to make it more clear.

Noted, comment about using Jest in more than one location, but and decided to use one ElasticController superclass that our other elastic controllers extend. Decided to have more than once elastic controller for clarity of use (i.e. one is for moods, and another is for users), after our discussion with you in the lab.

Fixed unusual model controller relationship between mood/user and the elastic controller (was an error that slipped past us in Part 3).

Adjusted relationship between MoodImage and Mood class to be composition. 

Decided against having emoji, as an inner class and are handling the problem differently now.

## Response to TA Feedback - Project Part 4

* Fixed table marking for use cases page.
* Updated UML class diagram to reflect the code.
* Added more comprehensive javadocs for our application




