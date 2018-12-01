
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
|3.| User selects the start date and time|
|4.| User inputs brief description of the problem|
|5.| User selects "CREATE" button and the information is saved|
|6.| The application shows the problem in a list of problems|
|**Exceptions**||
|2.1| User inputs a title that is longer than 30 characters|
|2.1.1| An error message is shown and the user is returned to 2|
|4.1| User inputs a description that is longer than 300 characters|
|4.1.1|An error message is shown and the user is returned to 4|
|6.1| User leaves the title, start date and description empty|
|6.1.1| The application displays an error message|
|6.1.2| The application returns to 2|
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
|2.2| The application shows a blank screen with the add a problem button and search problems button|
|**Related Artifacts:**| US 01.02.01|

|**ID**| **UC-03**|
|------------|---------------------|
|**Use Case Name**|Edit existing problem|
|**Participating Actors**|Patient|
|**Goal**|User wants to edit the details of an existing problem|
|**Trigger**| User presses the problem they want to view details about|
|**Pre-condition**|A problem must exist|
|**Post-condition**|The added record must be associated with the selected problem. Care-providers can view the record|
|**Basic Flow:**| |
|1.|User selects the problem from the list in "Browse Problems"|
|2.|A view page with the problem details appear|
|3.|User clicks the edit button|
|4.|An edit page appears with the problem details|
|5.|User make a change to the title, start date or description|
|6.|User selects "Save" button|
|7.|The application returns to the view page of the problem.|
|**Exceptions**| |
|5.1|User leaves the title or description empty"|
|5.1.1|Red star is shown by the empty field and the changes are not saved. Return to 5|
|5.2|User edits the title and the input is more than 30 characters|
|5.2.1|Application shows an error message and returns to Step 5|
|5.3|User edits the description and the input is more than 300 characters|
|5.3.1|Application shows an error message and returns to Step 5|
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
|2.| Application shows dialog box asking the user to confirm the deletion|
|3.| The user is taken back to the "Browse Problems" page and the deleted problem is no longer there|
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
|2.| Application shows the new record screen|
|3.| User enters the title of the record|
|4.| The User can select from adding an image, location, body location  and/or comment.|
|5.| Depending on selection, the user will be prompted to take an image, select one from the gallery, or add a location from the map, or a text comment.|
|6.| The User will add the data they wish to add.|
|7.| The User presses save, and the record is saved.|
|**Exceptions:**||
|7.1| The title is blank|
|7.1.2| Application shows an error message. Return to 3.|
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
|2.|User inputs an email address|
|3.|User inputs a phone number|
|4.|User clicks either "Patient" or "Caregiver" button|
|5.|Application checks if the user ID is taken|
|6.|Applications creates the account|
|7.|User can log in to the application with their unique user ID|
|**Exceptions:**||
|1.1| User inputs a user ID that is shorter than 8 characters|
|1.1.2| The applications shows an error message and returns to 1|
|2.1| The user ID is taken. 
|2.1.2|The application shows an error message and returns to 1|
|5.1| One of the fields (user ID, email address or phone number) is blank|
|5.1.2|The application doesn't create the profile and returns to 1|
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
|3.|User is changes either the email address and/or phone number|
|4.|User selects the "Save Profile" button|
|5.|The contact information is updated and saved|
|**Exceptions**||
|4.1|One of the fields (email address or phone number) is blank|
|4.1.2|The empty field is indicated by a red star and the user returns to 3.|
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
|2.2| The applications shows an empty screen with the add patient button displayed|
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
|2.|List of the selected patient's problems is shown|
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
|2.|The application takes the user to a screen where the problem is shown|
|3.|The user clicks the "Add Comment" button|
|4.|Dialog is shown with a text field|
|5.|User enters the comment into the text field and clicks "SAVE"|
|4.|The comment is then saved with the date and is associated with the selected problem.|
|**Exception:**||
|2.1| User clicks "Cancel"|
|2.1.2| The application returns to the view problem page. 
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
|**Pre-condition**|The patient is creating a record on the "Add Record" page|
|**Post-condition**|Adds Geo Location on map and returns user to the problem/record screen|
|**Basic Flow:**| |
|1.|The user navigates to specific record|
|2.|The user clicks on the add Geo Location button|
|3.|Map opens up|
|4.|User can place a pin on the map of the desired location|
|5.|User can save selection and exit the map to return to the add record screen|
|6.|The application shows the coordinate on the screen.
|**Related Artifacts:**|US 02.03.01, US 10.01.01|

|**ID**|**UC-16**|
|-------------|-------------|
|**Use Case Name**|View map of all records|
|**Participating Actors**|Patient, Care Provider|
|**Goal**|Allows user to be able to view a map of all the records with locations |
|**Trigger**|User presses the map icon|
|**Pre-condition**| The patient or care provider is on the patient's homepage|
|**Post-condition**| User can see all locations on a map of the patients records|
|**Basic Flow:**| |
|1.|User clicks on "Problem Map" button from the home page|
|2.|Map opens up and displays pins that user has placed|
|3.|User can exit from map and be taken back to the homepage|
|**Exception:**||
|2.1| User has no internet |
|2.1.2| Alerts the user they cannot connect to the internet to display patients Geo Locations|
|3.1| Patient does not have any Geo Locations for any records |
|3.1.1| The application shows a map with no pins|
|**Related Artifacts:**|US 02.03.01, US 10.01.01, US 10.02.01,US 10.03.01|

|**ID**|**UC-17**|
|-------------|-------------|
|**Use Case Name**|Search For Problems|
|**Participating Actors**|Patient or Caregiver|
|**Goal**|User would like to search problems using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing problems|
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
|**Title**|Search For Records|
|**Participating Actors**|Patient or Caregiver|
|**Goal**|User would like to search the records of a specific problem using a set of specified keywords|
|**Trigger**|User presses "Search" button|
|**Pre-condition**|User is browsing the records of a problem|
|**Post-condition**|Records that match the set of specified keywords appear|
|**Basic Flow:**||
|1.| User presses the "Search" button on "Records" page.|
|2.| A search alert box appears|
|3.| User enters keywords into one or more of the three fields ("Record Keyword", "Geolocation Keyword", "BodyPart Keyword")|
|4.| User presses "Search" button which exits the alert dialog box|
|5.| The "Records" page shows the results of the search.|
|**Exceptions:**||
|4.1| All the fields are empty.
|4.1.1| The alert dialog exits to the previous "Records" page showing all the records of the problem.|
|**Related Artifacts:**| US 04.01.01, US 04.02.01, US 04.03.01|

|**ID**|**UC-19**|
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
|**Exceptions:**||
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

|**ID**|**UC-20**|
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
|**Exceptions:**|
|2.1|System is unable to save changes locally|
|2.1.1|System shows an error message "Unable to save"|
|4.1|System is unable to synchronize changes|
|4.1.1.| System shows synchronization failed|
|**Related Artifacts:**|US 08.01.01|

|**ID**|**UC-21**|
|-------------|-------------|
|**Title**|View Records|
|**Participating Actors:**| Patient or Care Provider|
|**Goal**|User would like to view details of a record for a problem|
|**Trigger**|User clicks "View Records".|
|**Pre-condition**|User is viewing the details of a problem|
|**Post-condition**|N/A|
|**Basic Flow:**||
|1.|User can clicks "View Records"|
|2.|The application shows a list of records|
|3.|User can click a record to see additional information|
|4.|User can see geo-location, body location, photo, timestamp.|
|**Exceptions**||
|2.1| There are no records to show|
|2.2| The applications shows an empty screen with the add record button displayed|
|**Related Artifacts:**|US 02.01.01, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01|

|**ID**|**UC-22**|
|--------------|---------------------------------------|
|**Use Case Name**       |Add Body Location Record|
|**Participating Actors**|Patient     |
|**Goal** |The patient wants to add body-locations|
|**Trigger**| Patient adds a body location record|
|**Pre-condition**| Patient is logged in and looking at a record |
|**Post-condition**| N/A|
|**Basic Flow:**| |
|1.| User presses the "add a body location" button|
|2.| User is presented with a gallery of their body location images|
|3.| User selects an image|
|3.| User is presented with their image, and is able to tap to create a marker|
|4.| When the user has placed their marker, they press "Submit" and their body location is saved|
|**Exceptions:**||
|2.1| User has no body location images|
|2.2| User is prompted to create a body location image.|
|**Related Artifacts:**| US 11.02.01, US 11.04.01|

|**ID**|**UC-23**|
|--------------|---------------------------------------|
|**Use Case Name**|Wow Factor - Advertisements|
|**Participating Actors**|Patient, Care Giver  |
|**Goal**|Make money to support developers|
|**Trigger**| User clicks on an ad |
|**Pre-condition**| Patient or Care Giver is using the app |
|**Post-condition**| N/A|
|**Basic Flow:**| |
|1.| User presses clicks on an ad|
|2.| User is taken away from the app screen|
|3.| If user clicks back, they are taken back to screen they were on|
|**Exceptions:**||
|1.0| User has no internet connection|
|1.1| Ads are not displayed|
|**Related Artifacts:**| Wow Factor |

|**ID**|**UC-24**|
|-------------|-------------|
|**Title**|Edit Records|
|**Participating Actors:**| Patient or Care Provider|
|**Goal**|User changes aspects of a record.|
|**Trigger**|User clicks "Edit".|
|**Pre-condition**|User is viewing the details of a record|
|**Post-condition**|N/A|
|**Basic Flow:**||
|1.|User can clicks "Edit"|
|2.|The application shows an edit page for the record|
|4.|User changes geo-location, body location, photo, and/or comment|
|5.|User clicks "SAVE"|
|**Exceptions**||
|4.1| User would like to change the geolocation|
|4.1.2| User selects the new geolocation on the map shown by using a long click|
|4.1.3| Application shows the marker in the new location|
|4.1.4| Go to 5|
|**Related Artifacts:**|US 02.01.01, US 02.03.01, US 02.04.01, US 02.05.01, US 02.06.01, US 02.08.01|

|**ID**       |**UC-025**|
|--------------|---------------------------------------|
|**Use Case Name**       |Log In With QR Code|
|**Participating Actors**|Patient or Care Provider      |
|**Goal**  |The user wants to use a QR Code to log into the app|
|**Trigger**| User presses the "Log In With QR Code" button|
|**Pre-condition**| User must be on the login page, must have a valid user QR code to scan         |
|**Post-condition**| The user is logged into the app and is viewing the home page|
|**Basic Flow**:| |
|1.| User selects the "Log In With QR Code" button|
|2.| Application shows the QR scanner camera|
|3.| User scans a QR code of the user they wish to log in as|
|4.| Application reads the QR code and logs the user into the app|
|**Exceptions**||
|3.1| User scans a QR code that is not the qr code for a user in the app|
|3.1.1| An error message is shown and the application returns to the login page|
|**Related Artifacts:**| US 03.07.01 |

|**ID**       |**UC-026**|
|--------------|---------------------------------------|
|**Use Case Name**       |Add Patient With QR Code|
|**Participating Actors**|Care Provider      |
|**Goal**  |The user wants to use a QR Code to add a patient to their patient list|
|**Trigger**| User presses the "Add with QR Code" button|
|**Pre-condition**| User must be on the Add Patient page and must have a valid patient qr code to scan|
|**Post-condition**| The patient is added to the caregivers list of patients|
|**Basic Flow**:| |
|1.| User selects the "Add with QR Code" button|
|2.| Application shows the QR scanner camera|
|3.| User scans a QR code of the user they wish to add|
|4.| Application reads the QR code and adds the user to their patient list|
|**Exceptions**||
|3.1| User scans a QR code that is not the qr code for a user in the app|
|3.1.1| An error message is shown and the application returns to the add patient page|
|**Related Artifacts:**| US 03.06.01 |

