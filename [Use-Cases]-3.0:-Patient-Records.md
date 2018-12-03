##  3.1 PatientAddRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | PatientAddRecord|
| --- | --- |
| _**User Story**_ | US 01.05.01, US 02.02.01, US 02.05.01, US 02.06.01, US 02.08.01, US 09.01.02, US 11.05.01, US 11.06.01, US 11.07.01, US 11.09.01 |
| _**Brief Description**_ | Patient adds a record to one of their problems, offline or online |
| _**Trigger**_ | Patient chooses the "Add Record" option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which problem they want to add a record to. |
| _**Basic Flow**_ | 1. System takes user to a different pages with input blanks <br/>2. User adds a title  <br/>3. User can add: <br/> &nbsp;&nbsp;&nbsp; - A timestamp <br/> &nbsp;&nbsp;&nbsp; - A comment <br/> &nbsp;&nbsp;&nbsp;- A Geolocation <br/> &nbsp;&nbsp;&nbsp;- A body-location <br/> &nbsp;&nbsp;&nbsp;- Photos from gallery or camera (up to 10) <br/> 4. User saves the record. |
| _**Alternative Flow**_ | 1. User doesn't fill out any blanks <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System prompts user to enter at least a title. |
| _**Exception Flow**_ | 8. The user presses back without saving the record. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 8.1 System confirms that the user wants to exit without saving. |
| _**Post-Condition**_ | On success, the record has been added to the selected problem and updated in the problem’s list. |
| _**Qualities**_ | Syncing data will run without long delays, four seconds or less, for the user. |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | AddPhotoToRecord, AddFrontBodyLocationToRecord, AddBackBodyLocationToRecord,  AddGeoLocationToRecord|
| _**Related Artifacts**_ | ViewProblemList|
| _**Notes**_ | (Optional) Character limits for title and comments. |


<br/>
</details>

##  3.2 AddPhotoToRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddPhotoToRecord|
| --- | --- |
| _**User Story**_ | US 09.03.01 |
| _**Brief Description**_ | Patient adds a photo(s) to their record |
| _**Trigger**_ | Patient chooses either the 'Add Saved Photo' or 'Take New Photo' option|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which photos they want to take |
| _**Basic Flow**_ | 1. System opens camera view <br/>2. User takes photo  <br/>3. System saves photo and displays above 'Save Record' button in vertical list <br/> 4. System adds photo to the record. <br/> 5. User exits camera view <br/> 6. User can delete taken photo |
| _**Alternative Flow**_ | 4. If user takes more than one photo <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 go to 2 |
| _**Exception Flow**_ | 4A. User takes more than 10 photos. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.1 System throws exception and displays message 'Max. 10 photos allowed." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4A.2 System ignores all photos after 10th photo. <br/><br/>  4B. User's photos are bigger than 65536 bytes each. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4B.1 Photos compressed by system until requirement met. <br/> |
| _**Post-Condition**_ | On success, photos taken by the user are added to the record |
| _**Qualities**_ | Camera should be able to take and process an image in less than one second. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord|
| _**Related Artifacts**_ | N/A |
| _**Notes**_ |  N/A |


<br/>
</details>

##  3.3 AddFrontBodyLocationToRecord
_WOW Factor: Paper Doll Cut-Out of Front Body_
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddFrontBodyLocationToRecord|
| --- | --- |
| _**User Story**_ | US 11.01.01, US 11.02.01, US 11.04.01, US 11.05.01, US 11.06.01, US 11.07.01, US 11.08.01, "WOW Factor" |
| _**Brief Description**_ | Patient adds a front body location to a record |
| _**Trigger**_ | Patient chooses the "View Front Body Parts" option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which front body location to select |
| _**Basic Flow**_ | 1. System opens paper doll cut-out of the front body <br/> 2. User selects the front body part(s)  <br/> 3. System surrounds the selected front body location with a box <br/> 4. User selects save <br/> |
| _**Alternative Flow**_ | 1. If user want to select a back body location <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 User selects the 'Back View' at the top right corner of the paper doll cut-out view <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.2 User is taken to the AddBackBodyLocationToRecord to step 2. |
| _**Exception Flow**_ | 3. If the user wants to redo selection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 User selects the front body location again to unselect <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.2 Go to 2. <br/> |
| _**Post-Condition**_ | On success, the front body-location is added to the record. |
| _**Qualities**_ | System surrounds the selected front body location(s) with a box. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord, AddBackBodyLocationToRecord|
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  3.4 AddBackBodyLocationToRecord
_WOW Factor: Paper Doll Cut-Out of Back Body_
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddBackBodyLocationToRecord|
| --- | --- |
| _**User Story**_ | US 11.01.01, US 11.02.01, US 11.04.01, US 11.05.01, US 11.06.01, US 11.07.01, US 11.08.01, "WOW Factor |
| _**Brief Description**_ | Patient adds a back body location to a record |
| _**Trigger**_ | Patient chooses the "View Back Body Parts" button.|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which back body location to select |
| _**Basic Flow**_ | 1. System opens paper doll cut-out of the back body <br/> 2. User selects the back body part(s)  <br/> 3. System surrounds the selected back body location with a box <br/> 4. User selects save <br/> |
| _**Alternative Flow**_ | 1. If user want to select a front body location <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 User selects the 'Front View' at the top right corner of the paper doll cut-out view <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.2 User is taken to the AddFrontBodyLocationToRecord to step 2.|
| _**Exception Flow**_ |  3. If the user wants to redo selection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 User selects the back body location again to unselect <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.2 Go to 2. |
| _**Post-Condition**_ | On success, the back body-location is added to the record. |
| _**Qualities**_ | System surrounds the selected back body location(s) with a box. |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord, AddFrontBodyLocationToRecord|
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  3.5 AddGeoLocationToRecord
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | AddGeoLocationToRecord|
| --- | --- |
| _**User Story**_ | US 02.03.01 |
| _**Brief Description**_ | Patient adds a geo location to a record |
| _**Trigger**_ | Patient chooses the "Show Map" option.|
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient knows which location they want to add |
| _**Basic Flow**_ | 1. System opens map view <br/> 2. User searches a location <br/> 3. User pins location  <br/> 4. User selects save and the system saves location <br/> 4. System returns to record page. |
| _**Alternative Flow**_ | 1. If the user wants to exit. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 User can press the back arrow underneath the search bar to the left <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.2 System returns to add record view. <br/> 2. If user cannot find location <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 User can try again and go to 2 <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.2 User can exit and go to 1.1 |
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, entered geolocation is added to the record. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | PatientAddRecord|
| _**Related Artifacts**_ | ViewMap |
| _**Notes**_ | N/A |

</details>

## 3.6 EditOrDeleteRecord

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | EditOrDeleteRecord |
| --- | --- |
| _**User Story**_ | US 08.01.01 |
| _**Brief Description**_ | The patient can edit the details for any one of their records, online or offline |
| _**Trigger**_ | The patient chooses the ‘Edit Record’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | The patient knows which record and its corresponding details that they want to edit or delete |
| _**Basic Flow**_ | 1. The system prompts the user if they want to edit the details of any one of their records <br/> 2. The system takes the user to a different page with filled inputs <br/> 3. The user can edit the title for the record <br/> 4. The user can edit the start date for the record <br/> 5. The user can edit the brief description for the record <br/> 6. The user can delete the full record <br/> 7. The user can save the record | 
| _**Alternative Flow**_ | 2. User doesn’t change anything <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System saves unaltered record|
| _**Exception Flow**_ | 4. The user enters an incorrect start date (e.g. future date, not correct date format) <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System raises an exception and prompts the user to re-enter the date <br/> 7. The user presses back without saving <br/> &nbsp;&nbsp;&nbsp;&nbsp; 7.1 System raises a message confirming unsaved exit |
| _**Post-Condition**_ | On success, the edit has been made and is updated in the record's list once connectivity is regained |
| _**Qualities**_ | N/A|
| _**Constraints**_ | N/A |
| _**Includes**_ | AddRecord|
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewRecordList|
| _**Notes**_ | N/A |

</details>



<br/>
</details>
