# WHAT YOU SEE
1.A user would see an Add New Patient button on the home page
2. Clicking on that would send a user to a page with a form
3. Filling the form would return a success statement

## WHAT YOU DON'T SEE
Classes that hold functions which implement the functional requirement
a. adb.php -> interacts with the database with fetch, connect and query functions
b.patientgroups.php -> retrieves all patients from the database
c. addPatient.php -> holds the function that adds the patient to the database
d. addPatientForm -> this enables client interaction with the application