
|**ID**       |**UC-01**|
|--------------|---------------------------------------|
|**Use Case Name**       |Add a problem|
|**Participating Actors**|Patient      |
|**Goal**  |The user wants to add a new problem|
|**Trigger**| User presses the "+" button|
|**Pre-condition**| Patient must have a login         |
|**Post-condition**| Patient can view, edit, and delete the problem when viewing the problem. The patient can also add records to the problem when viewing the problem|
|**Basic Flow**:| |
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
|**Related Artifacts:**| US 01.01.01, US 01.01.02, US 01.01.03|

|**ID**|**UC-02**|
|----------------------|------------------------------|
|**Use Case Name**|Browse problems|
|**Participating Actors**|Patient|
|**Goal**|The user wants to view a list of their problems. The view should include the titles, dates and number of records of the problems|
|**Trigger**| User presses the "Browse Problems" button|
|**Pre-condition**| There are problems|
|**Post-condition**| N/A|
|**Basic Flow:**| |
|1.| User selects the "Browse Problems" button|
|2.| List of problems is shown. 
|**Exceptions**| |
|2.1| There are no problems shown.|
|2.2| The applications shows an empty string with "No problems to show" text?|
|**Related Artifacts:**| US 01.02.01|

|**ID**| **UC-03**|
|------------|---------------------|
|**Use Case Name**|Edit existing problem|
|**Participating Actors**|Patient|
|**Goal**|User wants to detail of existing problem|
|**Trigger**| User presses the problem they want to view details about|
|**Pre-condition**|A problem must exist|
|**Post-condition**|The added record must be associated with the selected problem. Care-providers can view the record|
|**Basic Flow:**| |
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
|**Related Artifacts:**|US 01.03.01, US 01.01.02, US 01.01.03, US 01.02.01,US 01.01.01|

|**ID**|**UC-04**|
|----------|-----------------|
|**Use Case Name**|Delete a problem|
|**Participating Actors**|Patient|
|**Goal**|The user wants to delete a problem|
|**Trigger**| User presses the "Delete" button|
|**Pre-condition**|The user has selected the problem for viewing|
|**Post-condition**|The problem is no longer shown in the "Browse Problems" page|
|**Basic Flow:**| |
|1.| The user selects the "Delete" button
|2.| The user is taken back to the "Browse Problems" page and the deleted problem is no longer there|
|**Related Artifacts:**|US 01.04.01, US 01.02.01, US 01.03.01|

|**ID**|**UC-05**|
|-----------------|----------------|
|**Use Case Name**|Add a record to a problem|
|**Participating Actors**|Patient|
|**Goal**|The user would like to add a photograph, location or comment to an existing problem|
|**Trigger**| User presses the "Add a record" button|
|**Pre-condition**|The user has selected a problem for viewing|
|**Post-condition**|The added record is saved and associated with the selected problem|
|**Basic Flow:**||
|1.| The User selects the "Add a record" button"|
|2.| The User is presented the new record screen|
|3.| The User can select from adding an image, location, or comment.|
|4.| Depending on selection, the user will be prompted to take an image, select one from the gallery, or add a location from the map, or a text comment.|
|5.| The User will add the data they wish to add.|
|6.| The User presses save, and the record is saved.|
|**Related Artifacts:**|US 01.05.01|

|**ID**|**UC-06**|
|-------------------|----------------------|
|**Use Case Name**|Create a profile|
|**Participating Actors**|Patient|
|**Goal**|The patient needs to create a profile with a unique user and contact information| 
|**Trigger**| User presses the "Create Account" button|
|**Pre-condition**|Patient must be able to open the application|
|**Post-condition**|Patient can create problems, edit and add records using the specified user id|
|**Basic Flow:**||
|1.|User inputs a user ID|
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
|**Related Artifacts:**|US 03.01.01, US 03.01.02, US 03.01.03|

|**ID**|**UC-07**|
|-------------------|----------------------|
|**Use Case Name**|Edit Contact Information|
|**Participating Actors**|Patient|
|**Goal**|The patient needs to edit his/her contact information in his/her profile| 
|**Trigger**| User presses the "Edit Profile" button|
|**Pre-condition**|Patient is viewing his/her profile|
|**Post-condition**|Patient's profile is updated with the new contact information|
|**Basic Flow:**||
|1.|User selects the "Edit Profile" button|
|2.|User is taken to an Edit Profile screen|
|3.|User is changes either the email address or phone number|
|4.|User selects the "Save Profile" button|
|5.|The contact information is updated and saved|
|**Exceptions**||
|4.1|One of the fields (user ID, email address or phone number) is blank|
|4.1.2|The empty field is highlighted in red and the profile is not saved|
|**Related Artifacts:**|US 03.01.01, US 03.01.02, US 03.01.03, US 03.02.01|

|**ID**|**UC-08**|
|-------------|-------------|
|**Use Case Name**|View profile|
|**Participating Actors**|Care provider or Patient|
|**Goal**| User would like to view a profile|
|**Trigger**| User presses on a displayed user id|
|**Post-condition**|The user is taken back to the previous page|
|**Basic Flow:**| |
|1.|User clicks on the shown user ID
|2.|User is taken to a page which shows the contact information (email address and phone number) of the user ID. 
|3.|User selects "Back" button.
|**Related Artifacts:**|US 03.03.01|

|**ID**|**UC-09**|
|-------------|-------------|
|**Use Case Name**|View patients|
|**Participating Actors**|Care provider|
|**Goal**|The care provider wants to view a list of his/her assigned patients|
|**Trigger**| User presses the "View Assigned Patients" button|
|**Pre-condition**|User has assigned patients|
|**Post-condition**|N/A|
|**Basic Flow:**| |
|1.|User selects "View Assigned Patients" button|
|2.|List of assigned patients is shown|
|**Exceptions:**||
|2.1| There are no patients to show|
|2.2| The applications shows an empty string with "No patients to show" text|
|**Related Artifacts:**|US 06.01.01|

|**ID**|**UC-10**|
|-------------|-------------|
|**Use Case Name**|Add patients|
|**Participating Actors**|Care provider|
|**Goal**| The care provider wants to add an assigned patient|
|**Trigger**| User presses the "+" button|
|**Pre-condition**|User has the patient's userid|
|**Post-condition**|User can browse the patients problems and add comments to the problem|
|**Basic Flow:**| |
|1.| User inputs the user ID of the patient|
|2.| System checks if the user ID is valid|
|3.| User selects "Add" button|
|**Exception:**||
|2.1| The user ID inputted is invalid|
|2.1.2| The application shows an error message. It then returns to 1.|
|**Related Artifacts:**|US 06.01.01, US 07.01.01|

|**ID**|**UC-11**|
|-------------|-------------|
|**Use Case Name**|Browse problems of a patient|
|**Participating Actors**|Care provider|
|**Goal**|The care provider would like to look at the problems of the specified patient|
|**Trigger**| User presses on one of the listed patients|
|**Pre-condition**|User must be looking at the list of assigned patients|
|**Post-condition**|N/A|
|**Basic Flow:**| |
|1.|User selects a patient|
|2.|List of the select patient's problems is shown|
|**Related Artifacts:**|US 06.01.01, US 07.01.02|

|**ID**|**UC-12**|
|-------------|-------------|
|**Use Case Name**|Add comments to problem|
|**Participating Actors**|Care Provider|
|**Goal**|The care provider wants to add a comment to a patient's problem|
|**Trigger**| User presses the on one of the listed problems|
|**Pre-condition**|User is viewing a patient|
|**Post-condition**|The comment is associated with the patient's problem. The patient should be able to view the comment when viewing the problem|
|**Basic Flow:**| |
|1.|The user selects a problem|
|2.|The application takes the user to a screen where all the record of the problem is shown|
|3.|The user adds a comment in the comment field|
|4.|The comment is then saved and associated with the selected problem.|
|**Related Artifacts:**|US 06.01.01, US 07.01.02, US 07.01.03|

|**ID**|**UC-13**|
|-------------|-------------|
|**Use Case Name**|Add a photograph to a record|
|**Participating Actors**|Patient, System Administrator|
|**Trigger**| User presses the "Add photograph" button|
|**Goal**|User would like to add a photograph to a record for a problem|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|The photograph is added to the record, and is available for viewing by the care provider and patient|
|**Basic Flow:**| |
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
|3.1.1| The user is shown their last picture as a guide.
|3.1.2| The user presses "ready".
|3.1.3| The camera opens and the user takes a picture
|3.2| The user chooses gallery
|3.2.2| The gallery opens.
|5.1| The photo exceeds 65536 bytes in size.
|5.1.2|Application shows an error message. Return to 3.
|**Related Artifacts:**|US 09.01.01, US 09.01.02, US 09.02.01, US 09.03.01, US 02.09.01|

|**ID**|**UC-14**|
|-------------|-------------|
|**Use Case Name**|Slideshow mode of photo records for a problem|
|**Participating Actors**|Patient, Care Provider|
|**Goal**|Slideshow mode for photos where the user can browse photos by clicking on the screen and 'animate changes'|
|**Trigger**|User presses "Slideshow" button|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|Returns user to the problem/record screen|
|**Basic Flow:**| |
|1.|The user selects the slideshow button|
|2.|The system checks if there are any photos to display|
|3.|The application displays the first photo in the gallery|
|4.|The user clicks the screen and skips to the next picture. This step repeats until all of the pictures in the gallery have been viewed|
|5.|The application returns user to problem screen once all of the pictures in the gallery have been viewed|
|**Exception:**||
|2.1| There are no pictures in the gallery
|2.1.2|The application shows error message saying there are no pictures to view|
|**Related Artifacts:**|US 02.10.01|

|**ID**|**UC-15**|
|-------------|-------------|
|**Use Case Name**|Add Geo Location on map of a record|
|**Participating Actors**|Patient, Care Provider|
|**Goal**|Patient will be able to pick a location on the map and add it to their record|
|**Trigger**|User presses "Add Geolocation" button|
|**Pre-condition**|The patient is viewing the problem (or record?)
|**Post-condition**|Adds Geo Location on map and returns user to the problem/record screen|
|**Basic Flow:**| |
|1.|The user navigates to specific problem|
|2.|The user clicks on the add Geo Location button|
|3.|Map opens up|
|4.|User can place a pin on the map of where they recorded the problem|
|5.|User can save selection and exit the map to return to the problem/record screen|
|**Exception:**||
|2.1| User already has picked a location for the record |
|2.1.2| Alert user and ask if they want to overwrite previous Geo Location with new location|
|**Related Artifacts:**|US 02.03.01, US 10.01.01, US 10.02.01|

|**ID**|**UC-16**|
|-------------|-------------|
|**Use Case Name**|View map of all records|
|**Participating Actors**|Patient, Care Provider|
|**Goal**|Allows user to be able to view a map of all the records with locations |
|**Trigger**|User presses the map icon|
|**Pre-condition**| The patient or care provider is on the patients profile
|**Post-condition**| User can see all locations on a map of the patients records|
|**Basic Flow:**| |
|1.|User clicks on map icon from users profile|
|2.|Map opens up and displays pins that user has placed|
|3.|User can exit from map and be taken back to the patients profile|
|**Exception:**||
|2.1| User has no internet |
|2.1.2| Alerts the user they cannot connect to the internet to display patients Geo Locations|
|3.1| Patient does not have any Geo Locations for any records |
|3.1.1| Alerts user that there are no Geo Locations to display |
|**Related Artifacts:**|US 02.03.01, US 10.01.01, US 10.02.01,US 10.03.01|

|**ID**|**UC-17**|
|-------------|-------------|
|**Use Case Name**|Search For Problems|
|**Participating Actors**|Patient|
|**Goal**|User would like to search his/her problems using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing his/her problems|
|**Post-condition**|Problems that match the set of specified keywords appear|
|**Basic Flow:**||
|1.| User presses the "Search" button on "Browse Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Problem Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Browse Problems" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Artifacts:**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-18**|
|-------------|-------------|
|**Use Case Name**|Search For Problems of a Patient|
|**Participating Actors**|Caregiver|
|**Goal**|User would like to search the patient's problems using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing the patient's problems|
|**Post-condition**|Problems that match the set of specified keywords appear|
|**Basic Flow:**||
|1.| User presses the "Search" button on "Browse Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Problem Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Browse Problems" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the patient.| 
|**Related Artifacts:**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-19**|
|-------------|-------------|
|**Title**|Search For Records|
|**Participating Actors**|Patient|
|**Goal**|User would like to search the records of a specific problem using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing the records of a problem|
|**Post-condition**|Records that match the set of specified keywords appear|
|**Basic Flow:**||
|1.| User presses the "Search" button on "Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Record Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Problem" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Artifacts:**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-20**|
|-------------|-------------|
|**Title**|Search For Records of a Patient|
|**Participating Actors**|Caregiver|
|**Goal**|User would like to search the records of a specific problem for a patient using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing the records of a problem for a patient|
|**Post-condition**|Records that match the set of specified keywords appear|
|**Basic Flow:**||
|1.| User presses the "Search" button on "Problems" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Record Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exists the alert dialog box|
|5.| The "Problem" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Browse Problems" page showing all the problems of the user. 
|**Related Artifacts:**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-21**|
|-------------|-------------|
|**Title**|Upload a Body Location Photograph|
|**Participating Actors**|Patient|
|**Goal**|User would like to upload a body location photograph|
|**Trigger**|User presses "Upload Body Location Photograph" link/button|
|**Pre-condition**|User is looking at his/her profile page|
|**Post-condition**|User has successfully uploaded a body location photograph to his/her profile|
|**Basic Flow:**||
|1.| User presses the "Upload Body Location Photograph|
|2.| System presents the user with two options: "Choose from Gallery" or "Take a New Picture"|
|3.| User chooses an option|
|4.| System presents the user with two options: "Is it a front body photograph" or "back body photograph"|
|5.| User chooses an option|
|6.| System uploads the photograph to the user's profile|
|7.| User can clearly see the newly uploaded body location photograph|
|**Exceptions**||
|3.1| User chooses "Choose from Gallery" option|
|3.1.1| Gallery opens|
|3.1.2| User chooses a picture and returns to step 4.|
|3.2| User chooses from "Take a New Picture"|
|3.2.1| System opens the camera|
|3.2.2| User takes a photograph and returns to step 4.|
|5.1| User chooses "Front Body Photograph" option|
|5.1.2| System associates the photograph with the front of the body|
|5.2| User chooses "Back Body Photograph" option|
|5.2.1| System associates the photograph with the back of the body|
|**Related Artifacts:**| US 11.01.01, 11.03.01|

|**ID**|**UC-22**|
|-------------|-------------|
|**Title**|Offline Behaviour of the App|
|**Participating Actors:**| Patient|
|**Goal**|User would like add or edit problems and records while they are off the network|
|**Trigger**|User has something to add/edit|
|**Pre-condition**|User is not connected to the network|
|**Post-condition**|The changes the user has made is synchronized once the user is reconnected to the network|
|**Basic Flow:**||
|1.|User selects a record to edit/delete or a problem to add|
|2.|System saves changes locally|
|3.|User is online|
|4.|System synchronizes changes|
|**Exceptions**|
|2.1|System is unable to save changes locally|
|2.1.1|System shows an error message "Unable to save"|
|4.1|System is unable to synchronize changes|
|4.1.1.| System shows synchronization failed|
|**Related Artifacts:**|US 08.01.01|

|**ID**|**UC-23**|
|-------------|-------------|
|**Title**|View Records|
|**Participating Actors:**| Patient or Care Provider|
|**Goal**|User would like to view records for a problem|
|**Trigger**|User goes to problem browser.|
|**Pre-condition**|User is logged in|
|**Post-condition**|N/A|
|**Basic Flow:**||
|1.|User is presented with a list of their problems by title|
|2.|User can click a problem to see a list of records|
|2.|User can click a record to see additional information|
|3.|User can see geo-location, body location, photo, timestamp.|
|**Related Artifacts:**|US 02.01.01, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01|

|ID       |UC-24|
|--------------|---------------------------------------|
|Use Case Name       |Add comments|
|Participating Actors|Care Provider     |
|Goal  |The care provider wants to add comment records to problems|
|Trigger| Care Provider presses the comment button|
|Pre-condition| Care provider is logged in and looking at a patient problem |
|Post-condition| N/A|
|Basic Flow:| |
|1.| User presses the "+ Add a record" button|
|2.| User adds a comment to the new record|
|Related Artifacts:| US 02.07.01|

|ID       |UC-25|
|--------------|---------------------------------------|
|Use Case Name       |Add Body Location Record|
|Participating Actors|Patient     |
|Goal  |The patient wants to add body-locations|
|Trigger| Patient adds a body location record|
|Pre-condition| Patient is logged in and looking at a record |
|Post-condition| N/A|
|Basic Flow:| |
|1.| User presses the "add a body location" button|
|2.| User is presented with a gallery of their body location images|
|3.| User selects an image|
|3.| User is presented with their image, and is able to tap to create a marker|
|4.| When the user has placed their marker, they press "Submit" and their body location is saved|
|Exceptions||
|2.1| User has no body location images|
|2.2| User is prompted to create a body location image.|
|Related Artifacts:| US 11.02.01, US 11.04.01|

|ID       |UC-26|
|--------------|---------------------------------------|
|Use Case Name       |Wow Factor - Advertisements|
|Participating Actors|Patient, Care Giver  |
|Goal  |Make money to support developers|
|Trigger| User clicks on an ad |
|Pre-condition| Patient or Care Giver is using the app |
|Post-condition| N/A|
|Basic Flow:| |
|1.| User presses clicks on an ad|
|2.| User is taken away from the app screen|
|3.| If user clicks back, they are taken back to screen they were on|
|Exceptions||
|1.0| User has no internet connection|
|1.1| Ads are not displayed|
|Related Artifacts:| Wow Factor |