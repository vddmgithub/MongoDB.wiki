## Insert 3 patients with atleast 1 entry for history

db.patientRecords.insertMany([{
... "firstName": "Max",
... "lastName": "Schwarzmueller",
... "age": 29,
... "history": [{
... "disease": "cold",
... "treatment": "paracetmol"
... }]
... 
... },
... {
... "firstName": "Min",
... "lastName": "Schwatz",
... "age": 35,
... "history": [{
... "disease": "fever",
... "treatment": "paracetmol"
... }]
... 
... },
... {
... "firstName": "Hello",
... "lastName": "Mark",
... "age": 36,
... "history": [{
... "disease": "Weakness",
... "treatment": "pranayama"
... }]
... 
... }
... ])

## Update one patient entry with new name, age and history information
db.patientRecords.updateOne({ age: 35}, {$set: {firstName: "Min_Mod", age: 35, "history.0.disease": "fever reduced"}})

## Find all patients whose age is greater than 34
db.patientRecords.find( { age: { $gt : 34 }}) db.patientRecords.find( { age: { $gt : 34 }})

## Delete all patients who have disease as cold
criteria = {"history.disease" : "cold"}
db.patientRecords.remove(criteria)



