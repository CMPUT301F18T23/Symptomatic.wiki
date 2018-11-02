##  2.1 SaveData
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | Login |
| --- | --- |
| _**Brief Description**_ | Save any changes made in an activity |
| _**Trigger**_ | When a change has been saved or submitted in an Activity |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ | 1. User makes a change to any record, problem or contact information <br/>2.  System saves changes to local cache <br/>3. System checks if user is online, and if so, syncs the cache with the database |
| _**Alternative Flow**_ | 1. User made no changes <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 No changes saved |
| _**Exception Flow**_ | 2. System is unable to save change to local cache <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System displays message saying "Save unable to be made at this time. Please try again later" <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.2 System returns to previous activity |
| _**Post-Condition**_ | All changes saved locally, and online if connection exists |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | SyncData, CheckConnectivity|
| _**Notes**_ | N/A |


<br/>
</details>



##  2.2 SyncData
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | Login |
| --- | --- |
| _**Brief Description**_ | Downloads and uploads the user data |
| _**Trigger**_ | User opens the application, or makes a change in the activity |
| _**Actor**_ | Patient, Care Provider, System Administrator |
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ | 1. System checks local cache for data that hasn't been uploaded <br/>2.  System uploads new data and clears local cache <br/>3. System checks cloud for missing data in local storage <br/> 4. System downloads missing data, if any. |
| _**Alternative Flow**_ | 1. No discrepancy between cloud and local storage <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 System does not sync the data. |
| _**Exception Flow**_ | 2. System fails to upload new data <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System displays message "Unable to upload new data. Please make sure you have an active Internet connection and try again." </br> &nbsp;&nbsp;&nbsp;&nbsp; 2.3 System returns to previous activity <br/> 3. System cannot connect to the cloud <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System displays message "Unable to access cloud data. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.2 System returns to previous activity |
| _**Post-Condition**_ | On success, user data on their local device is the same as the data on the cloud. |
| _**Qualities**_ | Syncing data will run without long delays, four seconds or less, for the user. |
| _**Contraints**_ | N/A |
| _**Includes**_ | CheckConnectivity, Login, SaveData |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |


<br/>
</details>

##  2.3 CheckConnectivity
<details>
<summary>Click here to expand.</summary>

| _Use Case_ | Login |
| --- | --- |
| _**Brief Description**_ | Checks whether the user is online or offline |
| _**Trigger**_ | User opens the application, or makes a change in activity |
| _**Actor**_ | System Administrator |
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ | 1. System checks if user is online. |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, user will be notified of current connection status |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | SyncData, SaveData|
| _**Notes**_ | N/A |


<br/>
</details>

