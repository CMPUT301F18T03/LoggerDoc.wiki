# Storyboards

## UC-01: Add a problem
<img src="https://i.imgur.com/LROJnvg.png">

(1) User will click on add problem

(2) User will fill in problem title, pick a date and add a description

(3) User will click on create and the system saves the problem

(4) User is sent back to the browse problems screen and the new problem is added to problems list

## UC-02: Browse Problems

<img src="https://i.imgur.com/9HpLzZo.png">

(1) User clicks where arrow point and browse problem ui appears

(2) This ui displays all problems or it displays a string saying "no problems to show"

## UC-03: Edit existing problems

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

(4) Once user has entered in valid information they will click save to save the changes.

## UC-06: Create Profile

## UC-07: Edit contact information

## UC-08: View profile

<img src="https://imgur.com/5pBa8xF.png" width="165" height="300"> =>
<img src="https://imgur.com/L6dBUgG.png" width="165" height="300"> =>
<img src="https://imgur.com/65z2Mbr.png" width="165" height="300"> =>
<img src="https://imgur.com/i3znZqd.png" width="165" height="300"> 

(1) User clicks the user id button and brings up the user profile activity.

(2)if the user clicks on the back button in the android ui it will return them to the home page. 

## UC-09: View patients

<img src="https://i.imgur.com/qbNheTy.png" width="165" height="300"> =>
<img src="https://i.imgur.com/Rp9ESFV.png" width="165" height="300"> =>
<img src="https://imgur.com/B5e2uYN.png" width="165" height="300">

(1)Care giver clicks on browse patients

(2)list of patients of that care giver are shown or if no patients are of this care giver print "No patients to show".

## UC-10: Add patients

<img src="https://i.imgur.com/qbNheTy.png" width="165" height="300"> =>
<img src="https://i.imgur.com/Rp9ESFV.png" width="165" height="300"> =>
<img src="https://imgur.com/B5e2uYN.png" width="165" height="300"> =>
<img src="https://imgur.com/lACmzhE.png" width="165" height="300"> =>
<img src="https://imgur.com/QS6hXDu.png" width="165" height="300">


(1) Care giver clicks on browse patients

(2) user clicks add patient and brings them to an add patient activity.

(3) User now enters the patient id and clicks add the system now checks the user id exists.


ID EXISTS: 

<img src="https://imgur.com/B5e2uYN.png" width="250" height="500">

app returns to the browse patients page 

ID DOESN'T EXIST:

<img src="https://imgur.com/lACmzhE.png" width="250" height="500">

app returns to add patient for user to try again

## UC-11: Browse problems of a patient

<img src="https://i.imgur.com/CUfskMm.png" width="250" height="500">

Caregiver is browsing list of patients, and can select one of the patients by clicking.

<img src="https://i.imgur.com/nxLAqG1.png" width="250" height="500">

App shows the list of that patient's problems.

## UC-12: Add comments to a problem

<img src="https://i.imgur.com/MBdQkF8.png" width="250" height="500">

Caregiver is browsing the list of a given patient's problems, and selects one of the problems by clicking.

<img src="https://i.imgur.com/AwwSaJY.png" width="250" height="500">

App shows the list of that problem's records.

<img src="https://i.imgur.com/oPE7Kn6.png" width="250" height="500">

Caregiver enters a comment into the field, which is automatically saved to the problem.

## UC-13: Add a photograph to a record

<img src="https://i.imgur.com/oMuZboX.png" width="250" height="500">

The user selects "add image" on a record screen.

<img src="https://i.imgur.com/g3wjsEm.png" width="250" height="500">

If the maximum number of images has already been reached, an error will be displayed.

<img src="https://i.imgur.com/iu1hevv.png" width="250" height="500">

The user must select if they want to upload an existing photo, or if they want to take a picture.

<img src="https://i.imgur.com/OnGalDv.png" width="250" height="500">

If they want to upload an existing photo, the user is then prompted to select an image from their gallery.

<img src="https://i.imgur.com/3CPPNAD.png" width="250" height="500">

If the selected image file is too large, an error will be displayed.

## UC-14: Slideshow mode of photo records for a problem

<img src="https://i.imgur.com/oF0rfoU.png" width="250" height="500">

The user selects "show slideshow" on the problem screen.

<img src="https://i.imgur.com/plGpltv.png" width="250" height="500">

If there are no images associated with the problem, an error will be displayed.

<img src="https://i.imgur.com/Et4BcGH.png" width="250" height="500">

The slideshow will be displayed and take up the full screen.

<img src="https://i.imgur.com/7wqdRPN.png" width="250" height="500">

Clicking on the displayed image will cycle the slideshow to the next image.

<img src="https://i.imgur.com/cldYGiC.png" width="250" height="500">

After the slideshow is completed, or if "back" is pressed, the user will be returned to the problem screen.

## UC-15: Add a geo location to a record

<img src="https://i.imgur.com/jN14qMe.png" width="250" height="500">

The user clicks on the "Add a Geo Location" button for a record.

<img src="https://i.imgur.com/Ne1xlOn.png" width="250" height="500">

If there is already a geo location associated with the record, the app asks if the user wants to overwrite it.

<img src="https://i.imgur.com/RC9MWW0.png" width="250" height="500">

The user clicks on a location on the map to specify a geo location.

<img src="https://i.imgur.com/TDonPUr.png" width="250" height="500">

The geo location is added and saved to the record.

## UC-15: Add a geo location to a record

<img src="https://i.imgur.com/jN14qMe.png" width="250" height="500">

The user clicks on the "Add a Geo Location" button for a record.

<img src="https://i.imgur.com/Ne1xlOn.png" width="250" height="500">

If there is already a geo location associated with the record, the app asks if the user wants to overwrite it.

<img src="https://i.imgur.com/RC9MWW0.png" width="250" height="500">

The user clicks on a location on the map to specify a geo location.

<img src="https://i.imgur.com/TDonPUr.png" width="250" height="500">

The geo location is added and saved to the record.

## UC-16: Viewing a map of all patient records

<img src="https://i.imgur.com/6oPlSuS.png" width="250" height="500">

A patient or caregiver can press the "View Problem Map" button on the main patient screen.

<img src="https://i.imgur.com/UuqyCzC.png" width="250" height="500">

If there is no internet connection, the app will display an error message.

<img src="https://i.imgur.com/iDG5gBs.png" width="250" height="500">

The app shows a map of all geo locations that have been tagged in records.

<img src="https://i.imgur.com/eK78vT5.png" width="250" height="500">

The user is returned to the patient's screen.

## UC-17: Searching a patient's problems by keywords

<img src="https://i.imgur.com/wzuKFP2.png" width="250" height="500">

The user presses "search problems" from the list of a patient's problems.

<img src="https://i.imgur.com/kzPE4rd.png" width="250" height="500">

The user is prompted with a search screen.

<img src="https://i.imgur.com/o1UJp3M.png" width="250" height="500">

The user fills out the search boxes with chosen filter words, then presses search.

<img src="https://i.imgur.com/gD5tk6U.png" width="250" height="500">

The user is returned to the list of problems, filtered by the provided keywords.

## UC-18: Searching a problem's records by keywords

<img src="https://i.imgur.com/DNpRYSq.png" width="250" height="500">

The user presses "search records" from the list of a problem's records.

<img src="https://i.imgur.com/kzPE4rd.png" width="250" height="500">

The user is prompted with a search screen.

<img src="https://i.imgur.com/o1UJp3M.png" width="250" height="500">

The user fills out the search boxes with chosen filter words, then presses search.

<img src="https://i.imgur.com/zMlCl2E.png" width="250" height="500">

The user is returned to the list of records, filtered by the provided keywords.