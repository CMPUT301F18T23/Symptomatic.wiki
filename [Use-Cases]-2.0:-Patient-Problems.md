## 2.1 AddProblem

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | AddProblem |
| --- | --- |
| _**Brief Description**_ |  Patient creates a new problem to track in the app, online or offline |
| _**Trigger**_ | The patient chooses the ‘Add Problem’ option from the menu at the top right corner of the screen |
| _**Actor**_ | Patient  |
| _**Pre-Condition**_ | Patient has a problem they want to record |
| _**Basic Flow**_ | 1. System prompts user if they want to add a problem <br/> 2. The system takes the user to a different page with input blanks <br/> 3. The user enters a title for the problem <br/> 4. The user enters the start date for the problem, or leaves it blank for the current time.<br/> 5. The user may enter a brief description of the problem <br/> 6. The user saves the problem |
| _**Alternative Flow**_ |  2. The user does not enter any prompts for the problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 prompt user to enter a title and start date |
| _**Exception Flow**_ | 4. The user enters an incorrect start date (e.g. future date, not correct date format) <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System displays message saying "Date cannot be in the future" and prompts the user to re-enter the date <br/> 6. The user presses back without saving <br/> &nbsp;&nbsp;&nbsp;&nbsp; 6.1 System raises a message confirming unsaved exit |
| _**Post-Condition**_ | On success, the problem is saved and is list searchable |
| _**Qualities**_ | Should be able to add a problem in 3 clicks or less |
| _**Constraints**_ | - Problems should have title and start-date as required fields. <br/> - The title input field allows a maximum of 30 characters to be entered by the user. <br/> - The description input field allows a maximum of 300 characters to be entered by the user. |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>

## 2.2 ViewProblemList

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewProblemList |
| --- | --- |
| _**Brief Description**_ | Patient views a list of their problems |
| _**Trigger**_ | The patient chooses the ‘View Problems List’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient wants to view their past problems |
| _**Basic Flow**_ | 1. The system prompts the user if they want to view a list of their problems <br/> 2. The system takes the user to a different activity that presents the list of their problems |
| _**Alternative Flow**_ | 2A. If no problems have been recorded yet <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays message saying ‘Empty List’ |
| _**Exception Flow**_ | 2B. System cannot load the list of their problems due to lost connection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying "Unable to load problem's list due to lost connection. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 System returns to previous activity<br/> 2C. System is unable to load problem list due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.1 System displays message saying "Unable to load problem's list due to corruption found." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.3 Go back to 2 |
| _**Post-Condition**_ | On success, the patient can view the list of their problems and its associated information including their title, date, and a number of records. |
| _**Qualities**_ | The list should be scrollable, ordered and neat |
| _**Contraints**_ | Each problem listed needs a title, start date and number of records |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | DeleteProblem, EditProblem, PatientAddRecord |
| _**Notes**_ | N/A |


</details>

## 2.3 ViewFullProblem

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewFullProblem |
| --- | --- |
| _**Brief Description**_ | Patient views all the details of the selected problem |
| _**Trigger**_ | The patient chooses the ‘View Full Problem’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | Patient wants to view their full past problems |
| _**Basic Flow**_ | 1. The system displays the full problem with all its components and details |
| _**Alternative Flow**_ | 2A. If no problems have been recorded yet <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays message saying ‘Empty List’ |
| _**Exception Flow**_ | 2B. System cannot load the list of their problems due to lost connection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying "Unable to load problem's list due to lost connection. Please ensure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 System returns to previous activity<br/> 2C. System is unable to load problem list due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.1 System displays message saying "Unable to load problem's list due to corruption found." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.3 Go back to 2 |
| _**Post-Condition**_ | On success, the patient can view the list of their problems and its associated information including their title, date, and a number of records. |
| _**Qualities**_ | The list should be scrollable, ordered and neat |
| _**Contraints**_ | Each problem listed needs a title, start date and number of records |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | DeleteProblem, EditProblem, PatientAddRecord |
| _**Notes**_ | N/A |


</details>

## 2.4 EditProblem

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | EditOrDeleteProblem |
| --- | --- |
| _**Brief Description**_ | The patient can edit the details for any one of their problems, online or offline |
| _**Trigger**_ | The patient chooses the ‘Edit Problem’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | The patient knows which problem and its corresponding details that they want to edit |
| _**Basic Flow**_ | 1. The system prompts the user if they want to edit the details of any one of their problems <br/> 2. The system takes the user to a different page with filled inputs <br/> 3. The user can edit the title for the problem <br/> 4. The user can edit the start date for the problem <br/> 5. The user can edit the brief description for the problem <br/> 6. The user saves the problem |
| _**Alternative Flow**_ | 2. User doesn’t change anything <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 System saves unaltered problem |
| _**Exception Flow**_ | 4. The user enters an incorrect start date (e.g. future date, not correct date format) <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System raises an exception and prompts the user to re-enter the date <br/> 6. The user presses back without saving <br/> &nbsp;&nbsp;&nbsp;&nbsp; 6.1 System raises a message confirming unsaved exit |
| _**Post-Condition**_ | On success, the edit has been made and is updated in the problem’s list once connectivity is regained |
| _**Qualities**_ | N/A |
| _**Constraints**_ | - The title input field allows a maximum of 30 characters to be entered by the user. <br/>
- The description input field allows a maximum of 300 characters to be entered by the user. |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewProblemList |
| _**Notes**_ | N/A |

</details>

## 2.5 DeleteProblem

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | DeleteProblem |
| --- | --- |
| _**Brief Description**_ | Patient deletes their problem |
| _**Trigger**_ | Chooses the ‘Delete Problem’ option |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | The patient knows which problem they want to delete |
| _**Basic Flow**_ | 1. The system prompts the user if they want to delete the selected problem <br/> 2. The user confirms that they want to delete <br/> 3. The system deletes the problem |
| _**Alternative Flow**_ | 1. If the user does not want to delete the selected problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1.1 User disconfirms that they want to delete and system exits |
| _**Exception Flow**_ | N/A |
| _**Post-Condition**_ | On success, the delete has been made and has been updated in the problem’s list.  |
| _**Qualities**_ | Changes should be updated immediately |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewProblemList |
| _**Notes**_ | N/A |

</details>
