Welcome to the -ash-sweb-2016-group9- wiki!
My nurse class has two methods:
 patientExists(string PID) 
this method checks in the patient's database to see if the given patient's ID exists. it returns a Boolean. true if id exists and false if otherwise

addNewDiagnosis($did,$date,$temp,$sp,$pulse,$bp,$com,$treat,$rmk,$p_id) 
this method tries to add a record to the Diagnoses table. It takes 10 parameters
diagnosis id, date, temperature, SPO2, pulse, blood-pressure, patient's complaints, treatments, remark and patient's id
it returns a Boolean, true if data is successfully added and false if otherwise. A patient must exist before this method can e called
