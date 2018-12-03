## 1.1 Login

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | Login |
| --- | --- |
| _**User Story**_ | US 03.04.01, US 03.05.01, US 03.07.01 |
| _**Brief Description**_ | User can login with their unique UserID or QR code to their account |
| _**Trigger**_ | On application launch |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | User knows their unique UserID or has their QR code to scan |
| _**Basic Flow**_ | 1. The system prompts the user if they want to login with empty username text field <br/> 2. User enters unique UserID <br/> 3. User selects whether they are a Patient or Care Provider <br/> 4. User presses the 'Login' button |
| _**Alternative Flow**_ | 2A. If the user uses their QR code to login to their account <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 User presses the 'Use QR to Login' button to scan their QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.2 The system automatically signs the user in <br/> 2B. If the user does not have an account <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2B.1 User selects the ‘Create Account’ button <br/>|
| _**Exception Flow**_ | 3. User enters invalid UserID <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System displays message saying “You entered a non-existing UserID” <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.2 Go to step 2 |
| _**Post-Condition**_ | On success, user logins to their account |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | CreateAccount, ViewQRCode |
| _**Notes**_ | N/A |

</details>

## 1.2 Creating an Account 

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | CreateAccount |
| --- | --- |
| _**User Story**_ | US 03.01.01, US 03.01.02, US 03.01.03 |
| _**Brief Description**_ | The user creates an account with their contact information and by making a unique UserID |
| _**Trigger**_ | User presses ‘Create Account’ button on application launch |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | The user knows their contact information including their e-mail and phone number |
| _**Basic Flow**_ | 1. The system prompts the user if they want to create an account <br/> 2. The system takes the user to a different page with input blanks <br/> 3. User enters unique UserID <br/> 4. User enters e-mail <br/> 5. The user enters phone number <br/> 6. User selects whether they are a patient or a care provider with the default selection being a patient <br/> 7. User submits by pressing the 'Create Account' button |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | 3A) If the user enters existing UserID <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1A) System displays message saying “UserID already exists. Try again.” <br/> 3B) UserID exceeds 8 characters <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1B) System throws exception and prompts user to enter another UserID with less than 8 characters <br/> 4) User does not enter valid e-mail format that ends with @__.com <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1) System throws exception and prompts user to enter an email with the correct format <br/> 5) User doesn’t enter correct phone number format <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1) System throws exception and prompts user to enter a phone number with the correct format |
| _**Post-Condition**_ |On success, the account has been made with their unique UserID\ and contact information |
| _**Qualities**_ | System should assist user with proper, valid data entry. For example, checking inputted e-mails for correct format |
| _**Constraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | Login |
| _**Related Artifacts**_ | EditContactInfo, PatientViewProfile, CareProviderViewPatientProfile |
| _**Notes**_ | N/A |

</details>

## 1.3 Patient Viewing their Profile

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | PatientViewProfile |
| --- | --- |
| _**User Story**_| US 03.03.01, US 03.05.01 |
| _**Brief Description**_ | The user can view their profile with their contact information |
| _**Trigger**_ | The user selects the 'Profile' button |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ |1. The system prompts the user to view their profile <br/> 2. The system takes user to a different page that presents their profile with their contact information |
| _**Alternative Flow**_ | 2A. If the user wants to exit their profile <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 User selects the 'Close' button and returns to the home page |
| _**Exception Flow**_ | N/A | 
| _**Post-Condition**_ | On success, the user can view their corresponding contact information |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | EditContactInfo, AddPatient |
| _**Notes**_ | N/A |

</details>

## 1.4 Care Provider Viewing Patient's Profile

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | CareProviderViewPatientProfile |
| --- | --- |
| _**User Story**_| US 03.03.01, US 03.05.01 |
| _**Brief Description**_ | The user can view their patient profiles with their contact information |
| _**Trigger**_ | The user selects the 'Contact Info' button |
| _**Actor**_ | Care Provider, Patient|
| _**Pre-Condition**_ | N/A |
| _**Basic Flow**_ |1. The system prompts the user to view their patient's profile <br/> 2. The user system takes user to a different page that presents their profile with their contact information |
| _**Alternative Flow**_ | 2A. If the user wants to exit their profile <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2A.1 User selects the 'Go Back' button and returns to the View Patients page |
| _**Exception Flow**_ | N/A | 
| _**Post-Condition**_ | On success, the user can view their patient's corresponding contact information |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | AddPatient, ViewPatients |
| _**Related Artifacts**_ | EditContactInfo |
| _**Notes**_ | N/A |

</details>

## 1.5 Editing Contact information

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | EditContactInfo |
| --- | --- |
| _**User Story**_| US 03.02.01 |
| _**Brief Description**_ | The user wants to edit their contact information |
| _**Trigger**_ | User presses the 'Profile' button |
| _**Actor**_ | Patient |
| _**Pre-Condition**_ | The user knows their new contact information |
| _**Basic Flow**_ | 1. The system takes the user to a different page displaying the current contact information <br/> 2. The user selects the 'Edit Info' button <br/> 3. The user can edit their e-mail <br/> 4. The user can edit their phone number <br/> 5. User saves edits |
| _**Alternative Flow**_ | 2. If the user does not want to make any changes <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 User selects the 'Close' button to return to the home activity |
| _**Exception Flow**_ |  3. User does not enter an e-mail that ends with @__.com <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System throws exception and prompts user to enter an email with the correct format <br/> 4. User does not enter correct phone number format <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1 System throws exception and prompts user to enter a phone number with the correct format <br/> 5. User presses back without saving edits <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1 System prompts user to confirm exit with unsaved data |
| _**Post-Condition**_ | On success, the edit has been made and has been updated on the user’s profile. |
| _**Qualities**_ | System should assist user with proper, valid data entry. For example, checking inputted e-mails for correct format |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | PatientViewProfile, CareProviderViewPatientProfile |
| _**Notes**_ | N/A |

</details>

## 1.6 Viewing QR Code

<details>
<summary>Click here to expand. </summary> 

| _Use Case_ | ViewQRCode|
| --- | --- |
| _**User Story**_ | US 03.06.01, US 03.07.01 |
| _**Brief Description**_ | The user can view their unique QR code |
| _**Trigger**_ | User selects 'View QR Code' |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | N/A  |
| _**Basic Flow**_ |1. The system displays the unique QR code <br/> |
| _**Alternative Flow**_ | 1A. If user wants to exit <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1A.1 User can select 'Return' to return to home page |
| _**Exception Flow**_ | 1B. If there was an error generating the QR code <br/> &nbsp;&nbsp;&nbsp;&nbsp; 1B.1 System displays message saying "Error in generating QR code. Go back and try again."
| _**Post-Condition**_ | On success, the user can see their unique QR code. |
| _**Qualities**_ | N/A |
| _**Constraints**_ | N/A |
| _**Includes**_ | Login |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | AddPatient |
| _**Notes**_ | N/A |

</details>

