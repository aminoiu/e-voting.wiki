## Test Case 1

**Test name:** Start new voting session

**Description:** Check information validation for starting new voting session.

**Pre-conditions:** User with e-mail: admin@gmail.com is registered with ADMIN role.

**Scenario:**
| Step | Test Steps | Test Data | Expected Result |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Login as Admin | **E-mail:** admin@gmail.com, **Password:** admin | Admin page opened  |
| 2 | Access 'New Voting' from menu| - | New Voting form opened |
| 3 | Fill each field with information | - | - |
| 4 | Add voters | - | Table with voters completed |
| 5 | Add candidates | - | Table with candidates completed |
| 6 | Submit | - | All fields are valid and a confirmation dialog pop-ups |
| 7 | Confirm | - | A confirmation e-mail received |
***


## Test Case 2

**Test name:** Casting vote

**Description:** Check casting vote process.

**Pre-conditions:** Voting session is started, and all voters received an email to cast their vote.

**Scenario:**
| Step | Test Steps | Test Data | Expected Result |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Voter access the link from received e-mail | - | Voter should be redirected to a web page where is listed the candidates information |
| 2 | Voter makes the choice by pressing 'Vote' in line with the wanted candidate | - | Text 'Vote' in turned into green |
| 3 | Voter press the 'Submit' button | - | A confirmation dialog pop-ups |
| 4 | Voter chooses 'Yes' | - | The vote is saved and voter receives a confirmation e-mail |
***

## Test Case 3

**Test name:** Report generator.

**Description:** Check the report generator process by administrator.

**Pre-conditions:** 
1. At least one voting session, initiated by an admin, is finished. 
2. Admin with admin@gmail.com is logged into the system.

**Scenario:** 
| Step | Test Steps | Test Data | Expected Result |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Admin user access the 'My election' button from menu | - | Is shown the list of participated and initiated elections. |
| 2 | Admin user press the arrow button in line with the election | - | A sub-menu is opened. |
| 3 | Admin user chooses the 'Generate report' option | - | A new dialog pop-ups |
| 4 | Admin user chooses the export type format for the report and confirms | - | A new report document is generated |
***

## Test Case 4

**Test name:** Voter authentication for the first time

**Description:** Check voter authentication for the first time.

**Pre-conditions:** A voter with e-mail: voter1@gmail.com is registered into the system, and is logging for the first time with the password provided in the voting email.

**Scenario:**
| Step | Test Steps | Test Data | Expected Result |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Navigate to login page | - | The login page is opened |
| 2 | Complete all fields with required information as a Voter| **E-mail:** voter1@gmail.com, **Password:** voter1 | All fields are valid |
| 3 | Submit the logging information | - | A new password dialog pop-ups |
| 4 | Voter user introduces new password and confirms it | - | The password is valid |
| 5 | User submits the password | - | A confirmation e-mail about password changing is received by voter user.
***

## Test Case 5

**Test name:** Edit candidate profile.

**Description:** Check profile editing process.

**Pre-conditions:** 
1. A voting session was created. 
2. Candidate received a voting e-mail. 
3. Candidate is authenticated into the system.

**Scenario:**
| Step | Test Steps | Test Data | Expected Result |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Candidate user access 'Profile' from menu | - | A form is opened with candidate main information |
| 2 | Candidate user makes all required changes | - | All fields are valid |
| 3 | Candidate user press the 'Submit' button | - | A confirmation dialog pop-ups |
| 4 | Candidate user chooses 'Yes' | - | The profile is saved. |
| 6 |  |  |  |
| 7 |  |  |  |
***
