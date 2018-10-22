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