#2.1 SaveData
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
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | All changes saved locally, and online if connection exists |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | SyncData, CheckConnectivity|
| _**Notes**_ | N/A |


<br/>
</details>
