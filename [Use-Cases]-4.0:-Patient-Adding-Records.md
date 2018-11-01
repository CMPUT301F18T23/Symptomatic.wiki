##  4.1 PatientAddRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | PatientAddRecord|
| --- | --- |
| _**Brief Description**_ | Patient adds a record to one of their problems. |
| _**Trigger**_ | Patient chooses the "Add Record" option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which problem they want to add a record to. |
| _**Basic Flow**_ | 1. System takes user to a different pages with input blanks <br/>2. User adds a title  <br/>3. User can add: <br/> &nbsp;&nbsp;&nbsp;- Photos (up to 10) <br/> &nbsp;&nbsp;&nbsp;- A comment <br/> &nbsp;&nbsp;&nbsp;- A Geolocation <br/> &nbsp;&nbsp;&nbsp;- A body-location <br/> 4. User saves the record with a timestamp. |
| _**Alternative Flow**_ | 1. User doesn't fill out any blanks <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System prompts user to enter at least a title. |
| _**Exception Flow**_ | 5A. User has more than 2 body-location pictures. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5A.1 System throws exception and does not allow user to add a photo, displaying message: "No more than 2 photos allowed". <br/> <br/> 5B. The user does not indicate front and back body-location photos. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5B.1 System throws an exception and prompts the user to specify front and back body location photos. <br/> <br/> 8. The user presses back without saving the record. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 8.1 System confirms that the user wants to exit without saving. |
| _**Post-Condition**_ | On success, the record has been added to the selected problem and updated in the problem’s list. |
| _**Qualities**_ | Syncing data will run without long delays, four seconds or less, for the user. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login, SyncData, SaveData |
| _**Extends**_ | AddPhotoToRecord, AddBodyLocationToRecord|
| _**Related Artifacts**_ | ViewProblemList|
| _**Notes**_ | (Optional) Character limits for title and comments. |


<br/>
</details>

##  4.2 AddPhotoToRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddPhotoToRecord|
| --- | --- |
| _**Brief Description**_ | Patient adds a photo to their record |
| _**Trigger**_ | Patient chooses the "Add photo" option when creating or editing a record.|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which photos they want to take |
| _**Basic Flow**_ | 1. System opens camera view <br/>2. User takes photo  <br/>3. System saves photo <br/> 4. System adds photo to the record. <br/> 5. User exits camera view when finished taking photos |
| _**Alternative Flow**_ | 4. User takes more than one photo <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 go to 5 & 6 <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.2 go to 4 |
| _**Exception Flow**_ | 4A. User takes more than 10 photos. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.1 System throws exception and warns user of photo limit. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.2 System ignores all photos after 10th photo. <br/><br/>  4B User's photos are bigger than 65536 bytes each. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4B.1 Photos compressed by system until requirement met. <br/> |
| _**Post-Condition**_ | On success, photos taken by the user are added to the record |
| _**Qualities**_ | Camera should be able to take and process an image in less than one second. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord|
| _**Related Artifacts**_ | MakePhotoConsistent |
| _**Notes**_ |  N/A |


<br/>
</details>

##  4.3 MakePhotoConsistent
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | MakePhotoConsistent|
| --- | --- |
| _**Brief Description**_ | Patient uses some method to take consistent photos |
| _**Trigger**_ | Patient chooses the 'Make Consistent' option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows the photo they want to make consistent. |
| _**Basic Flow**_ | 1. System overlays the consistency tool on top of the camera view <br/>2. User takes photo utilizing the application's method in taking consistent photos. |
| _**Alternative Flow**_ | 1. User doesn't want to make the photo consistent. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System removes consistency tool overlay. |
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, photos taken are consistent and show clear progression. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | AddPhotoToRecord|
| _**Related Artifacts**_ | N/A|
| _**Notes**_ | WOW Factor: Using the _Onion Skin_ technique, users can overlap their previous pictures with their current picture to make photos more consistent. |


<br/>
</details>

##  4.4 AddBodyLocationToRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddBodyLocationToRecord|
| --- | --- |
| _**Brief Description**_ | Patient adds a body location to a record |
| _**Trigger**_ | Patient chooses the "Add body location" option.|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which photos they want to take |
| _**Basic Flow**_ | 1. System opens camera view <br/>2. User takes photo  <br/>3. System saves photo <br/> 4. System prompts user to label the photo as front or back <br/> 5. User selects either front or back. <br/> 6. System prompts user to choose a point on the photo as the body location. <br/> 7. User chooses body location on the photo <br/> 8. System saves the body location <br/> 9. System returns to add record page. |
| _**Alternative Flow**_ | 4. User want to take more than one photo <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 Proceed through remaining steps in basic flow <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.2 User selects 'Add Body Location' again. |
| _**Exception Flow**_ | 4A. User takes more than 2 body location photos. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.1 System throws exception and warns user of body location photo limit. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.2 System disregards additional photos. <br/><br/>  4B User's photos are bigger than 65536 bytes each. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4B.1 Photos compressed by system until requirement met. <br/> 5. User wants to retake photo <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1 Go to 2. |
| _**Post-Condition**_ | On success, body-location is added to the record. |
| _**Qualities**_ | Camera should be able to take and process an image in less than one second. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord|
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  4.4 AddGeoLocationToRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddGeoLocationToRecord|
| --- | --- |
| _**Brief Description**_ | Patient adds a geo location to a record |
| _**Trigger**_ | Patient chooses the "Add geolocation" option.|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which location they want to add |
| _**Basic Flow**_ | 1. System opens map view <br/>2. User pins location  <br/>3. System saves location <br/> 4. System returns to record page. |
| _**Alternative Flow**_ | 1. User cancels selection. </br> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System returns to record view. |
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, entered geolocation is added to the record. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord|
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>
