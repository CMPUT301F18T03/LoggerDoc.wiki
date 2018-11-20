## **Project Part 3 -- Release Date: Nov. 2, 2018**

|**Task**|**Description** |
|--------|-----------|
|Feedback | Address any TA feedback for storyboarding, use cases, glossary and release planning. |
|UML | Create a UML diagram for the major classes |
|Skeleton code | Create skeleton code for the major tasks |
|Testing | Create basic tests for the model classes |
|Initialize elasticSearch | Start on the elastic search functionality for the app. |

## Project Part 4 -- Release Date: Nov. 20, 2018 

This release focuses on basic functionality with server and adding more functionality to the model classes. If new functionality is added, there will be more detailed test cases added. 

**Legend**
* **HIGH: Use cases with a high priority are items that need to be done as soon as possible. These items correlate with the basic functionality of the app**

* **MEDIUM: Use cases with a medium priority are items that can be added after the app has basic functionality**

* **LOW: Use cases with a low priority are items that can be done last as we will need all of the prior use cases to be implemented for them to be added**

|**Task**|**Description**|**Priority**|**Associated Use Case**|
|--------|---------------|------------|-----------------------|
|Feedback| Address any TA feedback from the previous release date| High | -|
|Implement profile functionality| Implement the functionality that allows a user to create a profile, view a profile, and edit a profile. User classes(patients and care giver) are to beimplemented. These classes are responsible for handling all user profile details.| High | UC-06, UC-07, UC-08|
|Implement problem functionality| The problem class will be fully implemented. This involves having the class be able to add, edit and delete problems correlating to a specific patient, and keeping a record of all the problems that exist for a given patient. | High |UC-01, UC-03, UC-04|
|Implement the add record functionality| Implement the record class. This involves having ways to add, edit and remove record. Records are linked to patients and can find records for a specific patient. Records contain geo locations, pictures and text.| High | UC-05|
|Browsing| Implement the browsing of patients, problems by displaying the problems/patients in a list view in the specific ui. | High | UC-02, UC-11|
|Photographs| Implement functionality that allows a user to add a photograph| Medium | UC-13, UC-21|
|Caregiver Functionality| Allow the caregiver to add patients| High | UC-10|
|Comment| Allow patients to a comment to a problem | High |UC-12| 

Note: All applicable classes have their own list versions, that act as controllers to modify the data that also need to implemented along with the classes themselves.

## Project Part 5 -- Release Date: December 3, 2018

**Legend**
* **HIGH: Use cases with a high priority are items that need to be done as soon as possible. These items correlate with the basic functionality of the app**

* **MEDIUM: Use cases with a medium priority are items that can be added after the app has basic functionality**

* **LOW: Use cases with a low priority are items that can be done last as we will need all of the prior use cases to be implemented for them to be added**

|**Task**|**Description**|**Priority**|**Associated Use Case**|
|--------|---------------|------------|-----------------------|
|Feedback| Address any TA feedback from the previous release date| High | - |
|Implement slideshow| Implement slideshow functionality for the user| Low | UC-14 |
|Implement geolocation| Create a map view that will show all geolocations recorded | Low | UC-15, UC-16 |
|Implement offline behaviour| Implement functionality that will update information a user added while he/she was offline | Low | UC-22 |
|Implement view, edit record functionality|This involves having ways to edit and remove record. Also implement body-locations for this problem.| High | UC-05|
|Searching| Implement the searching functionality for problems, and records with elasticSearch| High| UC-17, UC-18, UC-19, UC-20|
|Comment| Allow caregivers add a comment to a problem | High |UC-12| 
|Implement Wow Factor | Implement advertising throughout the app | Low | - |