## **Project Part 3 -- Release Date: Nov. 2, 2018**

|**Task**|**Description** |
|--------|-----------|
|Feedback | Address any TA feedback for storyboarding, use cases, glossary and release planning. |
|UML | Create a UML diagram for the major classes |
|Skeleton code | Create skeleton code for the major tasks |
|Testing | Create basic tests for the model classes |
|Initialize elasticSearch | Start on the elastic search functionality for the app. |

## **Project Part 4 -- Release Date: Nov. 20, 2018 **

**Legend**
* **HIGH: Use cases with a high priority are items that need to be done as soon as possible. These items correlate with the basic functionality of the app**

* **MEDIUM: Use cases with a medium priority are items that can be added after the app has basic functionality**

* **LOW: Use cases with a low priority are items that can be done last as we will need all of the prior use cases to be implemented for them to be added**

|**Task**|**Description**|**Priority**|**Associated Use Case**|
|--------|---------------|------------|-----------------------|
|Feedback| Address any TA feedback from the previous release date| High | -|
|Implement profile functionality| Implement the functionality that allows a user to create a profile, view a profile, and edit a profile| High | UC-06, UC-07, UC-08|
|Implement problem functionality| Implement the functionality that allows a user to create a problem, edit a problem and delete a problem | High |UC-01, UC-03, UC-04|
|Implement the record functionality| Implement the functionality that lets a user add a record to problem | High | UC-05|
|Browsing| Implement the browsing of patients, problems| High | UC-02, UC-11|
|Searching| Implement the searching functionality for problems, and records with elasticSearch| High| UC-17, UC-18, UC-19, UC-20|
|Photographs| Implement functionality that allows a user to add a photograph| Medium | UC-13, UC-21|
|Caregiver Functionality| Allow the caregiver to add patients| High| UC-10|
**All of these Uses cases will be done for the release of Project part 4 including having server connectivity working through elasticsearch. Everything not done for the release of part 4 will be done for part 5. Focusing on basic functionality with server. as the classes are implemented should also be developing more detailed tests to test new functionality of the classes**

|**Use Case**           |**Priority**                         |**Date Completed**         |
|-----------------------|-------------------------------------|---------------------------|
|**UC-12 (Add Comment to problem)** | **High**                | TBD                       |

**Programming Requirements**
1) The problem class will be fully implemented with using elastic search in order to store and access the various problems or a patient. This involves having the class be able to add, edit and delete problems correlating to a specific patient, keeping a record of all the problems that exist for a given patient, allowing care givers and patients to search for specific problem, and being able to display the problems to a list view in the specific ui.

2) user classes(patients and care giver) implemented. These classes are responsible for handling all 
user profile details. major components are that there is setters and getters for every  attribute, id, contact information, so on. For care givers it should have a collection of all their patients that can than be displayed in a list view. For patients they will also be able to find out who their care giver is within the class.

3) Implement the record class. This involves having ways to add edit and remove record as well as a searching method to find specific record that the user is looking for. records are linked to patients and can find records for a specific patient. Records contain geo locations, pictures and text witch are all their individual classes or interfaces that need to be implements.

4) All these classes have their own list versions, that act as controllers to modify the data that also need to implemented along with the classes themselves.

Response to feedback from part 3: N/A

## Project Part 5 -- Final Release
**The final release for LoggerDoc! All of these use cases are scheduled to be completed for the release of the app.
These are Use Cases that are not as important to the core functionality of the app so they can be dealt with later.**


|**Use Case**                         |**Priority**                      |**Date Completed**                |
|-------------------------------------|----------------------------------|----------------------------------|
|**UC-14 (Slideshow mode for photos)** |  **Low**                        | TBD                              | 
|**UC-15 (Add GeoLocation on map for a record)** |   **Low**             | TBD                              | 
|**UC-16 (View map of all records)** |                 **Low**           | TBD                              |
|**UC-22 (Offline Behaviour of the app)** |       **Low**                | TBD                              |
|**UC-26 (Wow Factor)**   |            **Low**                           | TBD                              |

Response to feedback from part 4: N/A