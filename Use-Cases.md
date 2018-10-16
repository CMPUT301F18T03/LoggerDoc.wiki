
|**ID**       |**UC-01**|
|--------------|---------------------------------------|
|**Title**       |Add a problem|
|**Primary Actor**|Patient      |
|**Description**  |The user wants to add a new problem|
|**Pre-condition**| Patient must have a login         |
|**Post-condition**| Patient can view, edit, and delete the problem when viewing the problem. The patient can also add records to the problem when viewing the problem|
|**Flow**:| |
|1.| User selects the "+" button to create a problem|
|2.| User inputs the title of the problem|
|3.| User inputs the start date|
|4.| User inputs brief description of the problem|
|5.| User selects "CREATE" button and the information is saved"|
|6.| The application shows the problem in a list of problems?
|**Exceptions**||
|2.1| User inputs a title that is longer than 30 characters|
|2.1.1| The application needs to somehow restrict the user input beyond 30 characters|
|4.1| User inputs a description that is longer than 300 characters|
|4.1.1|The application needs to somehow restrict the user inputs beyond 300 characters|
|6.1| User leaves the title, start date and description empty|
|6.1.1| The application doesn't create problem. Should it display an error message?|
|6.1.2| The application should return to 2?|
|**Related Requirements**| US 01.01.01, US 01.01.02, US 01.01.03|

|**ID**|**UC-02**|
|----------------------|------------------------------|
|**Title**|Browse problems|
|**Primary Actor**|Patient|
|**Description**|The user wants to view a list of their problems. The view should include the titles, dates and number of records of the problems|
|**Pre-condition**| There are problems|
|**Post-condition**| N/A|
|**Flow:**| |
|1.| User selects the "Browse Problems" button|
|2.| List of problems is shown. 
|**Exceptions**| |
|2.1| There are no problems shown.|
|2.2| The applications shows an empty string with "No problems to show" text?|
|**Related Requirements**| US 01.02.01|

|**ID**| **UC-03**|
|------------|---------------------|
|**Title**|Edit existing problem|
|**Primary Actor**|Patient|
|**Description**|User wants to detail of existing problem|
|**Pre-condition**|A problem must exist|
|**Post-condition**|The added record must be associated with the selected problem. Care-providers can view the record|
|**Flow:**| |
|1.| User selects the problem from the list in "Browse Problems?"|
|2.|An edit page with the problem details appear|
|3.|User make a change to the title, start date or description|
|4.|User selects "Save" button|
|5.|The application shows the problem in the list from "Browse Problems?"|
|**Exceptions**| |
|3.1|User leaves the title, start date or description empty"|
|3.1.1|Field is highlighted in red and the changes are not saved|
|3.2|User edits the title and the input is more than 30 characters|
|3.2.1|Application shows an error message and restricts the user input|
|3.3|User edits the description and the input is more than 300 characters|
|3.3.1|Application shows an error message and restricts the user input|
|**Related Requirements**|US 01.03.01, US 01.01.02, US 01.01.03, US 01.02.01,US 01.01.01|

|**ID**|**UC-04**|
|----------|-----------------|
|**Title**|Delete a problem|
|**Primary Actor**|Patient|
|**Description**|The user wants to delete a problem|
|**Pre-condition**|The user has selected the problem for viewing|
|**Post-condition**|The problem is no longer shown in the "Browse Problems" page|
|**Flow:**| |
|1.| The user selects the "Delete" button
|2.| The user is taken back to the "Browse Problems" page and the deleted problem is no longer there|
|**Related Requirements**|US 01.04.01, US 01.02.01, US 01.03.01|

|**ID**|**UC-05**|
|-----------------|----------------|
|**Title**|Add a record to a problem|
|**Primary Actor**|Patient|
|**Description**|The user would like to add a photograph, location or comment to an existing problem|
|**Pre-condition**|The user has selected a problem for viewing|
|**Post-condition|The added record is saved and associated with the selected problem|
|**Flow:**||
|1.| The user selects the "Add a record" button"|
|2.| The user|
|**Related Requirements**|US 01.05.01|

|**ID**|**UC-06**|
|-------------------|----------------------|
|**Title**|Create a profile|
|**Primary Actor**|Patient|
|**Description**|The patient needs to create a profile with a unique user and contact information| 
|**Pre-condition**|Patient must be able to open the application|
|**Post-condition**|Patient can create problems, edit and add records using the specified user id|
|**Flow:**||
|1.|User creates a user ID|
|2.|Application checks if the user ID is taken|
|3.|User inputs an email address|
|4.|User inputs a phone number|
|5.|User clicks "Create profile" button|
|6.|User can log in to the application with their unique user ID|
|**Exceptions:**||
|1.1| User inputs a user ID that is shorter than 8 characters|
|1.1.2| The applications shows an error message and returns to 1|
|2.1| The user ID is taken. 
|2.1.2|The application shows an error message and returns to 1|
|5.1| One of the fields (user ID, email address or phone number) is blank|
|5.1.2|Field is highlighted in red and the profile is not created|
|**Related Requirements**|US 03.01.01, US 03.01.02, US 03.01.03|

|**ID**|**UC-07**|
|-------------------|----------------------|
|**Title**|Edit Contact Information|
|**Primary Actor**|Patient|
|**Description**|The patient needs to edit his/her contact information in his/her profile| 
|**Pre-condition**|Patient is viewing his/her profile|
|**Post-condition**|Patient's profile is updated with the new contact information|
|**Flow**||
|1.|User selects the "Edit Profile" button|
|2.|User is taken to an Edit Profile screen|
|3.|User is changes either the email address or phone number|
|4.|User selects the "Save Profile" button|
|5.|The contact information is updated and saved|
|**Exceptions**||
|4.1|One of the fields (user ID, email address or phone number) is blank|
|4.1.2|The empty field is highlighted in red and the profile is not saved|
|**Related Requirements**|US 03.01.01, US 03.01.02, US 03.01.03, US 03.02.01|

|**ID**|**UC-08**|
|-------------|-------------|
|**Title**|View profile|
|**Primary Actor**|Care provider or Patient|
|**Pre-condition**|A user ID must be shown|
|**Post-condition**|The user is taken back to the previous page|
|**Flow:**| |
|1.|User clicks on the shown user ID
|2.|User is taken to a page which shows the contact information (email address and phone number) of the user ID. 
|3.|User selects "Back" button.
|**Related Requirements**|US 03.03.01|

|**ID**|**UC-09**|
|-------------|-------------|
|**Title**|View patients|
|**Primary Actor**|Care provider|
|**Description**|The care provider wants to view a list of his/her assigned patients|
|**Pre-condition**|User has assigned patients|
|**Post-condition**|N/A|
|**Flow:**| |
|1.|User selects "View Assigned Patients" button?|
|2.|List of assigned patients is shown|
|**Exceptions:**||
|2.1| There are no patients to show|
|2.2| The applications shows an empty string with "No patients to show" text|
|**Related Requirements**|US 06.01.01|

|**ID**|**UC-10**|
|-------------|-------------|
|**Title**|Add patients|
|**Primary Actor**|Care provider|
|**Description**| The care provider wants to add an assigned patient|
|**Pre-condition**|User select the "+ patients" button|
|**Post-condition**|User can browse the patients problems and add comments to the problem|
|**Flow:**| |
|1.| User inputs the user ID of the patient|
|2.| System checks if the user ID is valid|
|3.| User selects "Add" button|
|**Exception:**||
|2.1| The user ID inputted is invalid|
|2.1.2| The application shows an error message. It then returns to 1.|
|**Related Requirements**|US 06.01.01, US 07.01.01|

|**ID**|**UC-11**|
|-------------|-------------|
|**Title**|Browse problems of a patient|
|**Primary Actor**|Care provider|
|**Description**|The care provider would like to look at the problems of the specified patient|
|**Pre-condition**|User must be looking at the list of assigned patients|
|**Post-condition**|N/A|
|**Flow:**| |
|1.|User selects a patient|
|2.|List of the select patient's problems is shown|
|**Related Requirements**|US 06.01.01, US 07.01.01|

|**ID**|**UC-12**|
|-------------|-------------|
|**Title**|Add comments to problem|
|**Primary Actor**|Care Provider|
|**Description**|The care provider wants to add a comment to a patient's problem|
|**Pre-condition**|User is viewing a patient|
|**Post-condition**|The comment is associated with the patient's problem. The patient should be able to view the comment when viewing the problem|
|**Flow:**| |
|1.|The user selects a problem|
|2.|The application takes the user to a screen where all the record of the problem is shown?
|3.|The user selects "Add a comment" button|
|4.|The user adds a comment|
|5.|The user presses "Save" button|
|6.|The comment is then saved and associated with the selected problem.|
|**Exception:**||
|5.1|The comment field is empty.
|5.1.2|The application asks if the user is sure they want to save an empty comment?|
|5.1.2.1|If the user selects yes, then go to 6.| 
|5.1.2.2|If the user selects no, then go to 4.|
|**Related Requirements**|US 06.01.01, US 07.01.01, US 07.01.01|

|**ID**|**UC-13**|
|-------------|-------------|
|**Title**|Add a photograph to a record|
|**Primary Actor**|Patient, System Adminstrator|
|**Description**|User would like to add a photograph to a record for a problem|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|The photograph is added to the record, and is available for viewing by the care provider and patient|
|**Flow:**| |
|1.|User selects to attach a picture|
|2.|System checks if the maximum number of photographs as already been uploaded|
|3.|Displays choice of taking photo or gallery|
|4.|User chooses photo|
|5.|System checks the size of the photo|
|6.|User adds the photo to the record|
|**Exception:**||
|2.1| The maximum number of photographs has already been uploaded. 
|2.1.2|Application shows error message|
|3.1| The user chooses to take a photo
|3.1.2| The camera opens and the user takes a picture
|3.2| The user chooses gallery
|3.2.2| The gallery opens.
|5.1| The photo exceeds 65536 bytes in size.
|5.1.2|Application shows an error message. Return to 3.
|**Related Requirements**|US 09.01.01, US 09.01.02, US 09.02.01, US 09.03.01|

|**ID**|**UC-14**|
|-------------|-------------|
|**Title**|Slideshow mode of photo records for a problem|
|**Primary Actor**|Patient, Care Provider|
|**Description**|Slideshow mode for photos where the user can browse photos by clicking on the screen and 'animate changes'|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|Returns user to the problem/record screen|
|**Flow:**| |
|1.|The user selects the slideshow button|
|2.|The system checks if there are any photos to display|
|3.|The application displays the first photo in the gallery|
|4.|The user clicks the screen and skips to the next picture. This step repeats until all of the pictures in the gallery have been viewed|
|5.|The application returns user to problem screen once all of the pictures in the gallery have been viewed|
|**Exception:**||
|2.1| There are no pictures in the gallery
|2.1.2|The application shows error message saying there are no pictures to view|
|**Related Requirements**|US 02.10.01|

|**ID**|**UC-15**|
|-------------|-------------|
|**Title**|Add Geo Location on map of a record|
|**Primary Actor**|Patient, Care Provider|
|**Description**|Patient will be able to pick a location on the map and add it to their record|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|Adds Geo Location on map and returns user to the problem/record screen|
|**Flow:**| |
|1.|The user navigates to specific problem|
|2.|The user clicks on the add Geo Location button|
|3.|Map opens up|
|4.|User can place a pin on the map of where they recorded the problem|
|5.|User can save selection and exit the map to return to the problem/record screen|
|**Exception:**||
|2.1| User already has picked a location for the record |
|2.1.2| Alert user and ask if they want to overwrite previous Geo Location with new location|
|**Related Requirements**|US 02.03.01, US 10.01.01, US 10.02.01|

|**ID**|**UC-16**|
|-------------|-------------|
|**Title**|View map of all records|
|**Primary Actor**|Patient, Care Provider|
|**Description**|Allows user to be able to view a map of all the records with locations |
|**Pre-condition**| The patient or care provider is on the patients profile
|**Post-condition**| User can see all locations on a map of the patients records|
|**Flow:**| |
|1.|User clicks on map icon from users profile|
|2.|Map opens up and displays pins that user has placed|
|3.|User can exit from map and be taken back to the patients profile|
|**Exception:**||
|2.1| User has no internet |
|2.1.2| Alerts the user they cannot connect to the internet to display patients Geo Locations|
|3.1| Patient does not have any Geo Locations for any records |
|3.1.1| Alerts user that there are no Geo Locations to display |
|**Related Requirements**|US 02.03.01, US 10.01.01, US 10.02.01,US 10.03.01|

|**ID**|**UC-16**|
|-------------|-------------|
|**Title**|Search For Problems|
|**Primary Actor**|Patient|
|**Description**|User would like to search his/her problems using a set of specified keywords|
|**Pre-condition**|User is browsing his/her problems|
|**Post-condition**|Problems that match the set of specified keywords appear|
|**Flow:**||
|1.| User presses the "Search" button on "Browse Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Problem Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Browse Problems" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Requirements**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-17**|
|-------------|-------------|
|**Title**|Search For Problems of a Patient|
|**Primary Actor**|Caregiver|
|**Description**|User would like to search the patient's problems using a set of specified keywords|
|**Pre-condition**|User is browsing the patient's problems|
|**Post-condition**|Problems that match the set of specified keywords appear|
|**Flow:**||
|1.| User presses the "Search" button on "Browse Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Problem Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Browse Problems" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the patient.| 
|**Related Requirements**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-18**|
|-------------|-------------|
|**Title**|Search For Records|
|**Primary Actor**|Patient|
|**Description**|User would like to search the records of a specific problem using a set of specified keywords|
|**Pre-condition**|User is browsing the records of a problem|
|**Post-condition**|Records that match the set of specified keywords appear|
|**Flow:**||
|1.| User presses the "Search" button on "Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Record Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Problem" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Requirements**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-19**|
|-------------|-------------|
|**Title**|Search For Records of a Patient|
|**Primary Actor**|Caregiver|
|**Description**|User would like to search the records of a specific problem for a patient using a set of specified keywords|
|**Pre-condition**|User is browsing the records of a problem for a patient|
|**Post-condition**|Records that match the set of specified keywords appear|
|**Flow:**||
|1.| User presses the "Search" button on "Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Record Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Problem" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Requirements**| US 04.01.01, US 04.02.01, US 04.03.01|
