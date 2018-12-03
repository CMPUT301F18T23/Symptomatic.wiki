## 4.1 AddPatient

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | AddPatient |
| --- | --- |
| _**Brief Description**_ | Care provider adds a patient to their list of patients |
| _**Trigger**_ | Care provider presses ‘Add Patient’ button |
| _**Actor**_ | Care provider |
| _**Pre-Condition**_ | Care provider knows the UserID or has the QR code to scan of the patient they want to add |
| _**Basic Flow**_ | 1. The system prompts the user if they want to add a patient <br/> 2. The system takes the user to a different page with input blanks <br/> 3. The user enters UserID of the patient <br/> 4. The user saves the new patient |
| _**Alternative Flow**_ | 2A. User selects 'Scan QR Code' <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 User scans QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.2 System automatically saves the new patient 2B. <br/> 2B. User does not want to add a new patient <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 User selects cancel button to return to the home page |
| _**Exception Flow**_ | 3. User enters a non-existent UserID or scans an invalid QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System throws exception go to 3. |
| _**Post-Condition**_ | On success, the patient has been added and has been updated on the care provider’s patient list |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewPatients |
| _**Notes**_ | N/A |

</details>

## 4.2 ViewPatients

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewPatients |
| --- | --- |
| _**Brief Description**_ | Care provider wants to look at a list of their assigned patients |
| _**Trigger**_ | Care provider presses ‘View Patients’ button |
| _**Actor**_ | Care Provider |
| _**Pre-Condition**_ | Care provider wants to see a list of patients they are assigned to |
| _**Basic Flow**_ | 1. The system prompts the user if they want to view a list of their patients <br/> 2. The system takes user to a different page that presents the list of their patients |
| _**Alternative Flow**_ |  2A. If the user has not added any patients <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays message saying ‘Empty Patient List’ |
| _**Exception Flow**_ | 2B. System is unable to load list of patients due to lost connection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying 'Unable to load patients. Please make sure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 System returns to previous activity <br/> 2C. System is unable to load patients due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.1 System displays message saying "Unable to load patients due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.3 Go back to 2 |
| _**Post-Condition**_ | On success, the list of their patients is displayed |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | Login |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>

## 4.3 ViewPatientProblems

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewPatientProblems |
| --- | --- |
| _**Brief Description**_ | Care provider wants to see a list of their patients’ problems  |
| _**Trigger**_ | Care provider presses on 'Problems' button |
| _**Actor**_ | Care Provider  |
| _**Pre-Condition**_ | Care provider has assigned patients  |
| _**Basic Flow**_ | 1. System prompts user if they want to see patient problems <br/> 2. System takes user to different activity where the problems of their assigned patients are displayed |
| _**Alternative Flow**_ |  2A. If no problems have been recorded yet <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays message saying ‘Empty List’ |
| _**Exception Flow**_ | 2B. System is unable to load list of problems due to lost connection <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying 'Unable to load patient's problems. Please make sure you have an active Internet connection and try again." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 System returns to previous activity <br/> 2C. System is unable to load patient's problem due to corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.1 System displays message saying "Unable to load patient's problem due to corruption found. Deleting source of corruption." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.2 System deletes source of corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2C.3 Go back to 2 |
| _**Post-Condition**_ | On success, user can see the problems of the patients they are assigned to |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | AddPatient |
| _**Notes**_ | N/A |

</details>

## 4.4 CareProviderAddsComment

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | CareProviderAddsComment |
| --- | --- |
| _**Brief Description**_ | Care provider adds a comment to one of their patient’s problem |
| _**Trigger**_ | Care provider chooses the ‘Add Comment’ option |
| _**Actor**_ | Care Provider|
| _**Pre-Condition**_ | Care provider knows which problem and record they want to add a comment to |
| _**Basic Flow**_ | 1. The system prompts the user if they want to add a comment for the problem <br/> 2. The system takes the user to a different page with input blank <br/> 3. The user enters a comment for the problem <br/> 4. The user saves the comment for the problem |
| _**Alternative Flow**_ |  2. User does not enter a comment for the problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 Do not save and prompt user to enter comment |
| _**Exception Flow**_ | 4. User presses back without saving the comment <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System confirms that user wants to exit without saving |
| _**Post-Condition**_ | On success, the comment has been added and is viewable to both the care provider and patient for the selected record |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | N/A |

</details>