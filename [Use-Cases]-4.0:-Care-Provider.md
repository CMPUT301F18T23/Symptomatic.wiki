## 4.1 AddPatient

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | AddPatient |
| --- | --- |
| _**User Story**_| US 07.01.01, US 03.06.01 |
| _**Brief Description**_ | Care provider adds a patient to their list of patients |
| _**Trigger**_ | Care provider presses ‘Add Patient’ button |
| _**Actor**_ | Care provider |
| _**Pre-Condition**_ | Care provider knows the UserID or has the QR code to scan of the patient they want to add |
| _**Basic Flow**_ | 1. The system prompts the user if they want to add a patient <br/> 2. The system takes the user to a different page with input blanks <br/> 3. The user enters UserID of the patient <br/> 4. The user saves the new patient |
| _**Alternative Flow**_ | 2A. User selects 'Scan QR Code' <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 User scans QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.2 System automatically saves the new patient <br/> 2B. User does not want to add a new patient <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 User selects cancel button to return to the home page |
| _**Exception Flow**_ | 3. User enters a non-existent UserID or scans an invalid QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System throws exception and goes to 3. |
| _**Post-Condition**_ | On success, the patient has been added and has been updated on the care provider’s patient list |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewPatients, ViewPatientProblems, CareProviderAddsComment |
| _**Notes**_ | N/A |

</details>

## 4.2 ViewPatients

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewPatients |
| --- | --- |
| _**User Story**_| US 06.01.01, US 07.01.01 |
| _**Brief Description**_ | Care provider wants to look at a list of their assigned patients |
| _**Trigger**_ | Care provider presses ‘View Patients’ button |
| _**Actor**_ | Care Provider |
| _**Pre-Condition**_ | Care provider wants to see a list of patients they are assigned to |
| _**Basic Flow**_ | 1. The system prompts the user if they want to view a list of their patients <br/> 2. The system takes user to a different page that presents the list of their patients and the number of patients |
| _**Alternative Flow**_ |  2A. If the user has not added any patients <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays no patients and number of patients is 0 |
| _**Exception Flow**_ | 2B. System is unable to load list of patients due to lost database error/corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying 'Unable to load patients. Please try again later." <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.2 System returns to previous activity <br/> |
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
| _**User Story**_| US 07.01.02 |
| _**Brief Description**_ | Care provider wants to see a list of their patients’ problems  |
| _**Trigger**_ | Care provider presses on 'Problems' button |
| _**Actor**_ | Care Provider  |
| _**Pre-Condition**_ | Care provider has assigned patients  |
| _**Basic Flow**_ | 1. System prompts user if they want to see patient problems <br/> 2. System takes user to different activity where the problems of their assigned patients are displayed |
| _**Alternative Flow**_ |  2A. If no problems have been recorded yet <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 System displays no patient problems |
| _**Exception Flow**_ | 2B.  System is unable to load list of patients due to lost database error/corruption <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 System displays message saying 'Unable to load patients. Please try again later." |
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
| _**User Story**_| US 02.07.01, US 07.01.03 |
| _**Brief Description**_ | Care provider adds a comment to one of their patient’s problem |
| _**Trigger**_ | Care provider chooses the ‘Add Comment’ option |
| _**Actor**_ | Care Provider|
| _**Pre-Condition**_ | Care provider knows which problem and record they want to add a comment to |
| _**Basic Flow**_ | 1. The system prompts the user if they want to add a comment for the problem <br/> 2. The system takes the user to a different page with input blank <br/> 3. The user enters a comment for the problem <br/> 4. The user saves the comment for the problem |
| _**Alternative Flow**_ |  2. User does not enter a comment for the problem <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 Do not save and prompt user to enter comment |
| _**Exception Flow**_ | 4. User presses back without saving the comment <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System confirms that user wants to exit without saving |
| _**Post-Condition**_ | On success, the comment has been added and is viewable to both the care provider and patient for the selected problem |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | AddPatient |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | ViewPatientProblems |
| _**Notes**_ | N/A |

</details>