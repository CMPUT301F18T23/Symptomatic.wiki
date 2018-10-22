## 5.1 AddPatient

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | AddPatient |
| --- | --- |
| _**Brief Description**_ | Care provider adds a patient to his list of patients |
| _**Trigger**_ | Care provider presses ‘Add a Patient’ button |
| _**Actor**_ | Care provider |
| _**Pre-Condition**_ | Care provider knows the UserID of the patient they want to add |
| _**Basic Flow**_ | 1. The system prompts the user if they want to add a patient <br/> 2. The system takes the user to a different page with input blanks <br/> 3. The user enters UserID of the patient <br/> 4. The user saves the new patient |
| _**Alternative Flow**_ | 2. User does not want to add a new patient <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 Have a cancel button |
| _**Exception Flow**_ | 3. User enters a non-existent UserID <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System throws exception and prompts user to enter in another UserID |
| _**Post-Condition**_ | On success, the patient has been added and has been updated on the care provider’s patient list |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>