##  5.1 ViewRecordsOfProblem
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | ViewRecordsOfProblem|
| --- | --- |
| _**User Story**_ | US 02.01.01 |
| _**Brief Description**_ | User views all records associated with a certain problem. |
| _**Trigger**_ | User presses on a problem |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | A problem exists that the user can view |
| _**Basic Flow**_ | 1. System displays all records associated with selected problem. |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | 1A. Problem has no records <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays no records. <br/> 1B. System  is unable to load records due to database error/corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Unable to load records. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.2 System returns to previous activity <br/> |
| _**Post-Condition**_ | On success, system shows all records associated with a problem |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A  |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

## 5.2 ViewFullRecord

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewFullRecord |
| --- | --- |
| _**User Story**_ | US 02.01.01 |
| _**Brief Description**_ | Patient views all the details of the selected record |
| _**Trigger**_ | The patient chooses the ‘View Full Record’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient wants to view their full past record |
| _**Basic Flow**_ | 1. The system displays the full record with all its components and details |
| _**Alternative Flow**_ | 2A. If no records have been recorded yet <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays no records |
| _**Exception Flow**_ | 2B. System cannot load the list of their problems due to database error/corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying "Unable to load. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 Go back to 2 <br/> |
| _**Post-Condition**_ | On success, the patient can view the list of their records and its associated information |
| _**Qualities**_ | The list should be scrollable, ordered and neat |
| _**Contraints**_ | Each record listed needs a title |
| _**Includes**_ | Login, PatientAddRecord |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | EditOrDeleteRecord |
| _**Notes**_ | N/A |


</details>

##  5.3 SlideshowMode
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | SlideshowMode |
| --- | --- |
| _**User Story**_ | US 02.10.01, US 09.02.01 |
| _**Brief Description**_ | Patient can browse photo records by clicking so that it 'animates' changes to a care provider. |
| _**Trigger**_ | User selects the 'Slideshow Mode' option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | User knows which photo records they want to view. |
| _**Basic Flow**_ | 1. System takes user to a different page, displaying the first photo of the record <br/> 2. User can view the next photo by selecting the 'Next' button. <br/> 3. User can view the previous photo by selecting the 'Previous' button |
| _**Alternative Flow**_ | 1A. No photos associated with a problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "No photos exists. You may add photos in Edit Record." <br/>  1B. If user wants to exit <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 User can press back on their phone to return to previous activity  2. Only one photo record exists or end of photos reached. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System displays message saying "No other photos to view".|
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, the photo records of a given problem are able to be viewed as a slideshow. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | ViewPhotos |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  5.4 ViewGeolocation
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | ViewGeolocation |
| --- | --- |
| _**User Story**_ | US 10.01.01, US 10.02.01|
| _**Brief Description**_ | User views the geolocation of a certain record on the map |
| _**Trigger**_ | User selects the 'View Geolocation' option within a record. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | User is viewing a record that has an attached geolocation. |
| _**Basic Flow**_ | 1. System opens a map up, pinpointing the geolocation of the record. |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | 1A. System is unable to load photos due to database error/corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Unable to load geolocation. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.2 System returns to previous activity <br/> 1B. If user wants to exit <br/> 1B.1 &nbsp;&nbsp;&nbsp;&nbsp; User presses back arrow at the top left corner to return to previous activity |
| _**Post-Condition**_ | On success, the map opens up showing the single geolocation |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | ViewRecordsOfProblem |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  5.5 ViewMap
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | ViewMap|
| --- | --- |
| _**User Story**_ | US 10.03.01 |
| _**Brief Description**_ | User views map, which shows all records that have a geolocation attached to it.  |
| _**Trigger**_ | User presses the 'View map' option. |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ | 1. System takes user to a map which will show records at their respective geolocation with a circle. The circle will have a number inside representing the number of records at the location. |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | 1. System is unable to load map due to database error/corruption<br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Unable to load map. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.2 System returns to previous activity |
| _**Post-Condition**_ | On success, a map will open which will show all the records that have a geolocation attached to them. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewGeolocation |
| _**Notes**_ | N/A |


<br/>
</details>