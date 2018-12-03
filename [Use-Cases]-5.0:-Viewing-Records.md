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
| _**Exception Flow**_ | 1A. Problem has no records <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Empty Records List". <br/> 1B. System  is unable to load records due to lost Internet connection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Unable to load records. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.2 System returns to previous activity <br/> 1C. System is unable to load records due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1C.1 System displays message  saying "Unable to load records due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1C.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1C.3 Go back to 1 |
| _**Post-Condition**_ | On success, system shows all records associated with a problem |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A  |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  5.2 ViewPhotos
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | ViewPhotos |
| --- | --- |
| _**User Story**_ | US 09.02.01|
| _**Brief Description**_ | Allows user to view all pictures attached to a record. |
| _**Trigger**_ | User selects the 'View Photos' button within a record. |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | User has already selected the record of a problem of which they want to view the photos of. |
| _**Basic Flow**_ | 1. System displays all photos sorted by type (record photo, body location photo, etc) <br/> 2. User can click on an image to enlarge it. <br/> 3. User exits to previous activity when done viewing. |
| _**Alternative Flow**_ | 1. User doesn't want to view photos. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 User exits to previous activity. |
| _**Exception Flow**_ | 1A. System is unable to load photos due to lost connection<br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Unable to load photos. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.2 System returns to previous activity <br/> 1B. System is unable to load photos due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Unable to load photos due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.3 Go back to 1 |
| _**Post-Condition**_ | On success, system shows all photos associated with a record|
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | ViewRecordsOfProblem, Login |
| _**Extends**_ | N/A  |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>


##  5.3 SlideshowMode
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | SlideshowMode |
| --- | --- |
| _**User Story**_ | US 02.10.01 |
| _**Brief Description**_ | Patient can browse photo records by clicking so that it 'animates' changes to a care provider. |
| _**Trigger**_ | User selects the 'Slideshow Mode' option. |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | User knows which photo records they want to view. |
| _**Basic Flow**_ | 1. System takes user to a different page, displaying the first photo of the problem <br/> 2. User can scroll through the photos, record by record. |
| _**Alternative Flow**_ | 1. No photos associated with a problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System displays message saying "No Photos" <br/> 2. Only one photo record exists or end of photos reached. <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System displays message saying "No other photos to view". |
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
| _**Exception Flow**_ | 1. System is unable to load photos due to lost connection<br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Unable to load geolocation. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.2 System returns to previous activity <br/> 1B. System is unable to load geolocation due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Unable to load photos due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.3 Go back to 1 |
| _**Post-Condition**_ | On success, the map opens up showing the single geolocation|
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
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
| _**Exception Flow**_ | 1. System is unable to load map due to lost connection<br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 System displays message saying "Unable to load map. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.2 System returns to previous activity <br/> 1B. System is unable to load map due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Unable to load map due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.3 Go back to 1 |
| _**Post-Condition**_ | On success, a map will open which will show all the records that have a geolocation attached to them. |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewGeolocation |
| _**Notes**_ | N/A |


<br/>
</details>