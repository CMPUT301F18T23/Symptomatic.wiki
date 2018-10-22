## 3.1 AddProblem

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | AddProblem |
| --- | --- |
| _**Brief Description**_ |  Patient creates a new problem to track in the app, online or offline |
| _**Trigger**_ | The patient chooses the ‘Add New Problem’ option |
| _**Actor**_ | Patient  |
| _**Pre-Condition**_ | Patient has a problem they want to record |
| _**Basic Flow**_ | 1. System prompts user if they want to add a problem <br/> 2. The system takes the user to a different page with input blanks <br/> 3. The user enters a title for the problem <br/> 4. The user enters the start date for the problem <br/> 5. The user may enter a brief description of the problem <br/> 6. The user saves the problem |
| _**Alternative Flow**_ |  2. The user does not enter any prompts for the problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 prompt user to enter a title and start date |
| _**Exception Flow**_ | 3. The user enters a title longer than 30 characters <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System raises an exception and prompts the user to choose a different title <br/> 4. The user enters an incorrect start date (e.g. future date, not correct date format) <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System raises an exception and prompts the user to re-enter the date <br/> 5. The user enters a description longer than 300 characters <br/> &nbsp;&nbsp;&nbsp;&nbsp;5.1 System raises an exception and prompts the user to shorten comment <br/> 6. The user presses back without saving <br/> &nbsp;&nbsp;&nbsp;&nbsp; 6.1 System raises a message confirming unsaved exit |
| _**Post-Condition**_ | On success, the problem is saved and is list searchable |
| _**Qualities**_ | Should be able to add a problem in 3 clicks or less |
| _**Contraints**_ | Problems should have title and start-date as required fields |
| _**Includes**_ | SaveData, SyncData, Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>