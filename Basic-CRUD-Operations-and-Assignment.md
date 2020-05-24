Insert 3 patients with atleast 1 entry for history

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
