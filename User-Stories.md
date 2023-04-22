# Story Points Explanation:
## Our story point system will be on a scale from 1-5.
## The points will be based on complexity.
    1: trivial (easy) task
    |
    |
    |
    5: Hardest task,
## Each user story must have assigned story points.

User Story N: Story Points;

# Sprint 1
### Task 1: Choose the Tech Stack we are going to use (MERN).
### Task 2: Divide the work and who will work front-end or backend.
### Task 3: Setup the environment for the project 
Sub-Task 1: Install React Packages and set up the front en.

Sub-Task 2: Install Node JS and its packages.

Sub-Task 3: Create a MongoDB account.

Sub-Task 4: Designing the front end on Canvas. 

# Sprint 2

## User Story 1: 3
As a user I want to be able to sign up, sign in.
AT: https://github.com/ramy-att/trivial-soen341project2023/wiki/UAT#sign-up
AT: https://github.com/ramy-att/trivial-soen341project2023/wiki/UAT#sign-in

Task1: Khaled/Mario

https://github.com/ramy-att/trivial-soen341project2023/issues/39

Task2: Tarek/Mazen

https://github.com/ramy-att/trivial-soen341project2023/issues/32

Task3: Khaled

https://github.com/ramy-att/trivial-soen341project2023/issues/38

Task4: Khaled/mario

https://github.com/ramy-att/trivial-soen341project2023/issues/5

## User story 2: 2
As a user, I want to be able to edit my information.

Task1: Ziad

https://github.com/ramy-att/trivial-soen341project2023/issues/22

Task2: Ziad/Khaled

https://github.com/ramy-att/trivial-soen341project2023/issues/42

## User Story 3: 4
As a student, I would like to be able to browse postings and apply to any of the ones available to me.

AT: https://github.com/ramy-att/trivial-soen341project2023/wiki/UAT#applying-to-postings-as-a-student

Task1: Ramy

https://github.com/ramy-att/trivial-soen341project2023/issues/24

Task2: Khaled

https://github.com/ramy-att/trivial-soen341project2023/issues/43

# Sprint 3 && user stories (risks and countermeasures)

## User story 1: 4
As a student, I should be able to see new postings from the employer (server-client connection)

Risk: The employer does not have any postings yet.

Probability: low, employer would usually have at least one posting.

Impact: The posting page shows empty page with error.

counter-measurements: the pages does not show error, it shows only an empty page instead.

Task 1: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/43

## User Story 2: 5
As an Employer, I would like to be able to create, edit, and delete postings. 

Risk: create posting that already exist.

Probability: low, employer would usually create only one posting for position.

Impact: having many duplicated postings .

counter-measurements: allow the employer to delete/edit and create posting created by them.

Task 1: Tarek
https://github.com/ramy-att/trivial-soen341project2023/issues/23

Task 2: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/87

Task 3: Mazen
https://github.com/ramy-att/trivial-soen341project2023/issues/104

Task 4: Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/106

Task 5: Khaled
https://github.com/ramy-att/trivial-soen341project2023/issues/107

Task 6: Khaled
https://github.com/ramy-att/trivial-soen341project2023/issues/109

Task 7: Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/111

Task 8: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/113

## User Story 3: 3
As an employer, I would like to be able to see every posting and the applicants for every posting. 

Risk: the student may apply many times.

Probability: high, the student would send a lot of applications at once.

Impact: burdening the Database, employer will see the same exact student many times.

counter-measurements: checks if the student applied to a specific posting, disallow the applicant from applying again by removing the button from this specific posting .

Task 1: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/63

Task 2: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/95

Task 3: Khaled
https://github.com/ramy-att/trivial-soen341project2023/issues/116

Task 4: Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/110

## User Story 4: 3
As a user, I would like to be able to navigate through the pages and know if I mistyped a route.

Risk: The user mistypes a url route.

Probability: high, user can always mistype routes to reach a specific page the want to reach

Impact: the user would not reach the page that they are looking for.

counter-measurements: an error page is shown that allows the user to sign-in again and the nav-bar is shown with the links that the user might need.

Task 1: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/89

Task 2: Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/69

## User Story 5: 3 (Pushed from Sprint 2)
As a student, I would like my resume and CV to be saved with my profile.

Risk: he might try to apply a file that is not a pdf.

Probability: low, user can try to upload the files with the format they are most comfortable with.

Impact: the file is not going to be saved in the database.

counter-measurements: an error message is returned telling the user he has to change the file to pdf format.

Task 1: Tarek/Mazen
https://github.com/ramy-att/trivial-soen341project2023/issues/55

Task 2: Ramy
https://github.com/ramy-att/trivial-soen341project2023/issues/114

## User story 6: 4
As a student, I would like to apply to postings I like and view all my applications.

Risk: the user sees other applicants applications that he did not apply to.

Probability: low, user would get other users' applications to view.

Impact: the user would confused since they did not apply to these posting.

counter-measurements: allow the user to show only posting related to them and their ID.

Task 1: Tarek
https://github.com/ramy-att/trivial-soen341project2023/issues/23

Task 2: Mazen
https://github.com/ramy-att/trivial-soen341project2023/issues/103

Task 3: Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/119

Task 4: Khaled/Mario
https://github.com/ramy-att/trivial-soen341project2023/issues/108

# Sprint 4

## User Story 1: 3

As a user, I would like to be able to filter for specific results in my tables.

Risk: the user could mislook for something by using incorrect keywords

Probability: low, all columns yield results and filtering is applied automatically on any change of text

Impact: the user would think the result they want does not exist

https://github.com/ramy-att/trivial-soen341project2023/issues/59

## User Story 2: 3

As a student, I would like my application to be deleted if the employer deletes a posting and is no longer considering it

Risk: the user does not understand that the posting got deleted

Probability: low, user would see the posting also got removed

Impact: the user would be confused since they applied to a posting and it got deleted

https://github.com/ramy-att/trivial-soen341project2023/issues/142

## User Story 3: 3

As a student, I would to receive email notifications of updates to my application status.

Risk: the user does not check email often and misses updates

Probability: low, user needs to check email when they apply to jobs

Impact: the user would miss important details regarding the position

https://github.com/ramy-att/trivial-soen341project2023/issues/60

### Task 1: Backend
Create testing cases for the backend.

Sub-Task 1: Tarek
Create test cases for student features 
https://github.com/ramy-att/trivial-soen341project2023/issues/145

Sub-Task 2: Ramy
Create test cases for employer features 
https://github.com/ramy-att/trivial-soen341project2023/issues/146

Sub-Task 3: Mazen
Create test cases for postings features 
https://github.com/ramy-att/trivial-soen341project2023/issues/147

Sub-Task 4: Ramy
Create test cases for application features 
https://github.com/ramy-att/trivial-soen341project2023/issues/148

### Task 2: Frontend 
Create testing cases for the front end.

Sub-Task 1: Khaled
Create test cases for the data table component as it's the main component in the front-end. 
https://github.com/ramy-att/trivial-soen341project2023/issues/144

### Task 3: Everyone
Refactor the code and remove unnecessary comments in the code. Clean code to the more general reactJS syntax.
https://github.com/ramy-att/trivial-soen341project2023/issues/153
