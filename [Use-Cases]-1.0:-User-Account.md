<details>
<summary>1.1 Login</summary> 
<br>

# 1.1: Login

| _Use Case_ | Login |
| --- | --- |
| _**Brief Description**_ | User can login with their unique UserID to their account |
| _**Trigger**_ | User presses the ‘Login’ button on application launch |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | User knows their unique UserID |
| _**Basic Flow**_ | 1. The system prompts the user if they want to login <br/>2. User enters unique UserID <br/>3. User submits |
| _**Alternative Flow**_ | 2. If the user does not have an account <br/> &nbsp;&nbsp;&nbsp;&nbsp; 2.1 User selects the ‘Create Account’ button |
| _**Exception Flow**_ | 3. User enters invalid UserID <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1 System displays message saying “You entered a   non-existing UserID” |
| _**Post-Condition**_ | On success, user logins to their account |
| _**Qualities**_ | N/A |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | N/A |
| _**Related Artifacts**_ | CreateAccount |
| _**Notes**_ | N/A |

</details>

<br>

<details>
<summary>1.2 Create an Account</summary> 



# 1.2: Creating an Account 

| _Use Case_ | CreateAccount |
| --- | --- |
| _**Brief Description**_ | The user creates an account with their contact information and by making a unique UserID |
| _**Trigger**_ | User presses ‘Create Account’ button on application launch |
| _**Actor**_ | Patient, Care Provider |
| _**Pre-Condition**_ | The user knows their contact information including their e-mail and phone number |
| _**Basic Flow**_ | 1. The system prompts the user if they want to create an account <br/> 2. The system takes the user to a different page with input blanks <br/> 3. User enters unique UserID <br/> 4. User enters e-mail <br/> 5. The user enters phone number <br/> 6. User selects whether they are a patient or a care provider <br/> 7. User submits |
| _**Alternative Flow**_ | N/A |
| _**Exception Flow**_ | 3A) If the user enters existing UserID <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1A) System displays message saying “UserID already exists. Try again.” <br/> 3B) UserID exceeds 8 characters <br/> &nbsp;&nbsp;&nbsp;&nbsp; 3.1B) System throws exception and prompts user to enter another UserID with less than 8 characters <br/> 4) User does not enter valid e-mail format that ends with @__.com <br/> &nbsp;&nbsp;&nbsp;&nbsp; 4.1) System throws exception and prompts user to enter an email with the correct format <br/> 5) User doesn’t enter correct phone number format <br/> &nbsp;&nbsp;&nbsp;&nbsp; 5.1) System throws exception and prompts user to enter a phone number with the correct format |
| _**Post-Condition**_ |On success, the account has been made with their unique UserID and contact information viewable from their profile. |
| _**Qualities**_ | System should assist user with proper data entry, such as only allowing numbers for phone number input |
| _**Contraints**_ | N/A |
| _**Includes**_ | N/A |
| _**Extends**_ | Login |
| _**Related Artifacts**_ | N/A |
| _**Notes**_ | (Optional) Check if email and/or phone number exists |

</details>