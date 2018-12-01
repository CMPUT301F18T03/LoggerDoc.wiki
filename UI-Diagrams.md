## **Patient Home Page ui**

<img src="https://i.imgur.com/iybt5ZB.png" width="250" height="500">

This image is a mockup of the users home page when starting the app. The "User ID" button at the top would have the actual User ID of that user in it. Clicking the button would bring the user to their profile page. The browse problem button brings the user to the list of their problems. View problem map brings up a map of all problem geo location pins. This button could be moved somewhere else, but I was not sure where would be the best location for it at the moment so I put it on the home page so we don't forget about it. The caregiver name button shows your caregivers name if you have one, and pushing the button brings up an alertview showing the caregivers phone number and email. 

## **Problem map ui**
<img src="https://i.imgur.com/prl347C.png" width="250" height="500">

This is a map of problems of a patient. Each pin on the map represents a geo location of a record of a problem of that patient. Pressing a pin could bring the user to that record?

## **Login ui**

<img src="https://i.imgur.com/MUfv1Nq.png" width="250" height="500">

User can enter their log in info and login or highlight red if invalid input. user can also click create account and make an account from there.


## **QR Scanner Camera UI**

<img src="https://i.imgur.com/jjrabPd.png" width="250" height="500">

The background of this ui is the devices camera. The Outer square is area being scanned for qr codes, and the inner square is a qr code being scanned

## **Caregiver Home Page ui**

<img src="https://i.imgur.com/qbNheTy.png" width="250" height="500">

A caregiver/doctor profile will have a different home page. I'm not sure from the requirements if doctors have regular userid's like patients, if they do not then their name can be in the button at the top. Clicking this button will bring the doctor/caregiver to their profile. The browse patients button brings the doctor/caregiver to the list of patients registered to them. 




## **Caregiver Browse Patients page ui:**

<img src="https://i.imgur.com/SlT1mC5.png" width="250" height="500">

Selecting any element of this list brings the caregiver to that patients browse problems page. The profile button at the top actually probably doesnt need to be there. A home button could be added to go back to the home page, but a simple back button on the phone would do the same thing. 

## **Caregiver Add Patient**

<img src="https://i.imgur.com/vlJVdc7.png" width="250" height="500">

A caregiver can enter their patients user id here and press add. If there is a user with that ID, they are added to the caregivers list of patients. 



## **Patient and Caregiver Browse Problems page ui:**

<img src="https://i.imgur.com/YDn7rEz.png" width="250" height="500">

Listed problems can be viewed by pressing the problem. On a press, the problem view screen appears. The userID button shows the patients contact info in an alertview when pressed. The search button brings the user to a page where keywords can be searched. The add a new problem button creates a new problem and brings the user to add new problem page. The profile button does not need to be there, but a home button could be there instead to bring the user back to their home screen. 


## **Patient Add a problem page:**

<img src="https://i.imgur.com/TBP0Qw8.png" width="250" height="500">

This is the screen that appears when a patient selects to add a new problem. The user can enter text into the boxes for the title and description. The date could be handled in multiple ways, we could implement 3 drop down selections for possible y/m/d, or could pull up a calendar widget and the user could select a date from there. When the create button is pressed, the problem is added to the users list of problems

## **Search page**

<img src="https://i.imgur.com/xaXXn6P.png" width="250" height="500">

This page allows the user to enter in a keyword into each of the 3 boxes of different criteria, and any results matching all three will appear on the browse problems list afterwards. Leaving any box blank will not filter any results by that criteria. Then when all three boxes are left blank, all problems will be shown. 



## **Patient and Caregiver View Problem page ui:**

<img src="https://i.imgur.com/qp77lNp.png" width="250" height="500"> <img src="https://i.imgur.com/ctlxPEY.png" width="250" height="500">

The edit problem button allows the user to edit the name, date and description fields. Records are stored in a list and each record can be viewed by pressing on that record in the list. New records can be added by selecting the new record button. If the page is scrolled down, the doctors comments can be viewed. 

## **Patient and Caregiver Edit Problem Page ui:**

<img src="https://i.imgur.com/eXminWX.png" width="250" height="500">

Text views are editable, each text view is saved if changes are accepted and any changes are discarded if changes are cancelled

## **View Record ui:**

<img src="https://i.imgur.com/wSMwgr6.png" width="250" height="500"> 

<img src="https://i.imgur.com/blZbLJM.png" width="250" height="500"> <img src="https://i.imgur.com/STx7vjp.png" width="250" height="500">  

Records can contain an image, comment, doctor comment, body location and geo-location, but none of these are mandatory?  The first picture shows a newly created record, nothing is added to the record yet. Each button in the first image allows a user to add that part to a record. The second image shows a record with some information added to it and the record is scrolled up, the third picture shows the same view after scrolling down. After more than one image is added, a slideshow button would appear which would allow a user to view all of the images added to the record like a slideshow. Each press of the screen would bring up the next image. Credits to Pablo Picasso (1881 - 1973) for the human shaped art, although we should actually have the body location images here instead. **TODO: Add a search button next to the record list which brings the user to the search page. Also, I think that adding a body location to a record should allow a user to pick from their body locations uploaded, and then drop a pin on the image in the location of the issue.**

## **Add Picture to record :**

<img src="https://i.imgur.com/DrcBwpF.png" width="250" height="500"> <img src="https://i.imgur.com/EcEYjdk.png" width="250" height="500"> 

The first ui here represents the alertview that would appear when the user selects to add a new image to a record. It would appear overtop the record screen. The second image is the result of if the user selects to choose an image from gallery. A number of images can be selected to add to the record, but an error will occur if the number of added images exceeds the limit of images per record. Selecting camera in the alertview would cause the devices camera to be used (if it has one) to take a new image which would then be added to the record

## **Add Geo Location to record :**

<img src="https://i.imgur.com/NDb5HBN.png" width="250" height="500">

The screen here would appear after selecting the add geo location button on a record. When the user taps on a location, a pin is set down on the map. Pressing the add selected point button adds that point on the map as a geo location to the record.


## **Patient and Caregiver view and edit profile page ui:**

<img src="https://i.imgur.com/UIS4cD7.png" width="250" height="500"> <img src="https://i.imgur.com/lc1y9TG.png" width="250" height="500"> 

Should user id be editable? **TODO: The user should be able to add body location images to their profile.**







