# Storyboards

## UC-01: Add a problem
<img src="https://i.imgur.com/LROJnvg.png">

(1) User will click on add problem

(2) User will fill in problem title, pick a date and add a description

(3) User will click on create and the system saves the problem

(4) User is sent back to the browse problems screen and the new problem is added to problems list

## UC-02:  Browse Problems

<img src="https://i.imgur.com/9HpLzZo.png">

(1) User clicks where arrow point and browse problem ui appears

(2) This ui displays all problems or it displays a string saying "no problems to show"

## UC-03: Edit existing problems
<img src="https://imgur.com/9pieRMj.png">

(1) user select problem they wish to edit 

(2) the user clicks edit and input the edits they want to make

(3) if a valid input they will return to the browse page with their updates added

(4) Otherwise they will be shown an error message and highlight invalid fields in red.

## UC-04: Delete a problem

<img src="https://i.imgur.com/yZitJ16.png">

(1) User clicks browse problem and all problem are brought up

(2) Select desired problem to delete

(3) All field previously filled will be filled with the data there prior and clicking the delete button will delete the entry. The app returns to the browse data page and the entry clicked on will no longer be there.

## UC-05: Add a record to a problem

<img src="https://i.imgur.com/PLLhwhv.png">

(1) user clicks their user id

(2) from the user profile page they then click on the edit profile button

(3) when they edit the profile if they violate any constraint that specific field will be highlighted red and the user will be given an opportunity to fix the mistake

## UC-06: Create Profile

<img src="https://imgur.com/guwCLjI.png">

(1) user clicks create account

(2) user is brought to page where they can enter their information

(3) user enters info if correct they are brought back and prompted to log in

(3.5) if they enter invalid information or user id is used the app will highlight fields in red

## UC-07: Edit contact information

<img src="https://imgur.com/xqon8Nw.png">

(1) user clicks profile to view it

(2) user adds their changes

(3) if they are valid changes then the program saves and returns to the previous page

(4) highlights invalid fields in red and les user fix mistakes

## UC-08: View profile

<img src="https://i.imgur.com/V3ajGBo.png">

(1) User clicks the user id button and brings up the user profile activity.

(2)if the user clicks on the back button in the android ui it will return them to the home page. 

## UC-09: View patients

<img src="https://i.imgur.com/8kuha71.png">

(1)Care giver clicks on browse patients

(2)list of patients of that care giver are shown or if no patients are of this care giver print "No patients to show".

## UC-10: Add patients

<img src="https://i.imgur.com/synN6WK.png">

(1) Care giver clicks on browse patients

(2) user clicks add patient and brings them to an add patient activity.

(3) User now enters the patient id and clicks add the system now checks the user id exists.

## UC-11: Browse problems of a patient

<img src="https://i.imgur.com/erJVF3k.png">

(1) Caregiver is browsing list of patients, and can select one of the patients by clicking.

(2) App shows the list of that patient's problems.

## UC-12: Add comments to a problem

<img src="https://i.imgur.com/jsukLnc.png">

(1) Caregiver is browsing the list of a given patient's problems, and selects one of the problems by clicking.

(2) App shows the list of that problem's records.

(3) Caregiver enters a comment into the field, which is automatically saved to the problem.

## UC-13: Add a photograph to a record

<img src="https://i.imgur.com/3XrA5UD.png">

(1) The user selects "add image" on a record screen.

(2) If the maximum number of images has already been reached, an error will be displayed.

(3) The user must select if they want to upload an existing photo, or if they want to take a picture.

(4) If they want to upload an existing photo, the user is then prompted to select an image from their gallery.

(5) If the selected image file is too large, an error will be displayed.

## UC-14: Slideshow mode of photo records for a problem

<img src="https://i.imgur.com/GsSk1kF.png">

(1) The user selects "show slideshow" on the problem screen.

(2) If there are no images associated with the problem, an error will be displayed.

(3) Otherwise, The slideshow will be displayed and take up the full screen.

(4) Clicking on the displayed image will cycle the slideshow to the next image.

(5) After the slideshow is completed, or if "back" is pressed, the user will be returned to the problem screen.

## UC-15: Add a geo location to a record

<img src="https://i.imgur.com/tx4ht5Q.png">

(1) The user clicks on the "Add a Geo Location" button for a record.

(2) If there is already a geo location associated with the record, the app asks if the user wants to overwrite it.

(3) The user clicks on a location on the map to specify a geo location.

(4) The geo location is added and saved to the record.

## UC-16: Viewing a map of all patient records

<img src="https://i.imgur.com/nZec5Va.png">

(1) A patient or caregiver can press the "View Problem Map" button on the main patient screen.

(2) If there is no internet connection, the app will display an error message.

(3) The app shows a map of all geo locations that have been tagged in records.

(4) The user is returned to the patient's screen.

## UC-17: Searching a patient's problems by keywords

<img src="https://i.imgur.com/f59yx1u.png">

(1) The user presses "search problems" from the list of a patient's problems.

(2) The user is prompted with a search screen.

(3) The user fills out the search boxes with chosen filter words, then presses search.

(4) The user is returned to the list of problems, filtered by the provided keywords.

## UC-18: Search a problem's records by keywords

<img src="https://i.imgur.com/JFvjEP7.png">

(1) The user presses "search records" from the list of a problem's records.

(2) The user is prompted with a search screen.

(3) The user fills out the search boxes with chosen filter words, then presses search.

(4) The user is returned to the list of records, filtered by the provided keywords.

## UC-19: Add a body image location photo

<img src="https://i.imgur.com/jmkfbSt.png">

(1) The user clicks the "add a body location" button from the record screen.

(2) The user is prompted with whether they want to use an existing picture, or take a new picture. Taking a new picture opens the system camera (not storyboarded), while using an existing picture opens the gallery.

(3) The user selects an image from the gallery or takes a picture.

(4) The user selects whether this image should be associated with their front or back.

(5) The user is returned to the record screen, and the body location image is associated with the record.

## UC-20: Search for Problems of Patients:

<img src="https://imgur.com/aAkwUT5.png">

(1) User clicks on search icon

(2) They than enter the desired search conditions

(3) The program returns a list of search results in the list view

## UC-21: Upload a Body Location Photograph:

<img src="https://imgur.com/w5lL8FH.png">

(1) User selects add image

(2) they will be prompted to take an image or use a saved image

saved:

(3) user selects image they want to use

(4) they click the add image button and are returned to the record with the image have been uploaded

use camera:

(3) user is sent to a camera app

(4) they take the picture than the app return the picture and adds it to the record to be seen

## UC-22: Offline Behaviour of the App

<img src="https://imgur.com/5q049d6.png">

(1)User makes an edit when system is offline

(2) This edit will be stored localy until user comes back online

(3) When user reconnects to the network the app will sync with server and all changes will still be there

## UC-23: View Records

<img src="https://imgur.com/zrmOyEg.png">

(1) user clicks on a problem

(2) user clicks on a record

(3) user can scroll through the record and see all data associated with that record and edit if they wish

## UC-24: Edit Records

<img src="https://i.imgur.com/O8MkRal.png">

(1) User clicks the edit record button while viewing a record

(2) User is brought to the edit record page

(3) User can edit any part of the record they like and can save the changes they make by pressing save

(4) User is returned to the view record page and can see their edited changes

## UC-25: Login With QR Code

<img src="https://i.imgur.com/J1bdhjV.png">

(1) User clicks the "log in with qr code" button on the login page

(2) User scans a valid qr code that contains the ID of a user registered to the app

(3) User is logged in and brought to the home page

## UC-26: Add Patient With QR Code

<img src="https://i.imgur.com/dTnxgQh.png">

(1) Caregiver is viewing the add patient page and clicks the "add patient with qr code" button

(2) Caregiver scans a valid qr code that contains the ID of a patient registered to the app

(3) The scanned patient is added to the caregivers patient list