## 6.1 PatientSearchesRecordsOrProblems

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | PatientSearchesRecordsOrProblems |
| --- | --- |
| _**Brief Description**_ | User searches through their own problems/records |
| _**Trigger**_ | User presses search button  |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | User knows what criteria they want to search for |
| _**Basic Flow**_ | 1. System prompts user to enter keywords <br/> 2. System also includes option to search near a geolocation or body-location <br/> 3. User enters search criteria <br/> 4. System fetches matching problems and records from the Patient’s list of problems/records <br/> 5. System displays results of search |
| _**Alternative Flow**_ | 2. User cancels search <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System goes back to previous activity |
| _**Exception Flow**_ | 5. No records/problems found that match the given criteria <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1 Exception thrown, displaying message “No matching records.” <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.2 Go to 1 |
| _**Post-Condition**_ | On success, user sees results of search |
| _**Qualities**_ | The search will run without long delays, five seconds or less, for the user |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A  |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>

## 6.2 CareProviderSearchesRecordsOrProblems

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | CareProviderSearchesRecordsOrProblems |
| --- | --- |
| _**Brief Description**_ | Care provider searches through their patients’ problems/records |
| _**Trigger**_ | User presses ‘Search’ button  |
| _**Actor**_ | Care Provider  |
| _**Pre-Condition**_ | User knows what criteria they want to search for |
| _**Basic Flow**_ | 1. System prompts user to enter keywords <br/> 2. System also includes option to search near a geolocation or body-location <br/> 3. User enters search criteria <br/> 4. System fetches matching problems and records from Patients' list of problems/records <br/> 5. System displays results of search |
| _**Alternative Flow**_ | 2. User cancels search <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System goes back to previous activity |
| _**Exception Flow**_ | 5. No records/problems found that match the given criteria <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1 Exception thrown, displaying message “No matching records.” <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.2 Go to 1 |
| _**Post-Condition**_ | On success, care provider sees results of search |
| _**Qualities**_ | The search will run without long delays, five seconds or less, for the user |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>