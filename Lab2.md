# LAB 2: Perform MongoDB Queries using use, create, show, drop and insert method

1. Create a new database named “Darshan”.

    use Darshan
<br>
<br>
2. List all the databases.

    show dbs
    show databases
<br>
<br>
3. Display the name of current (selected) database.

    db
<br>
<br>
4. Select “DIET” database.

    use DIET
<br>
<br>
5. Create a collection named “Department” in the “Darshan” database. (Using createCollection)

    db.createCollection("Department")
<br>
<br>
6. List all the collections in the “Darshan” database.

    show collections
<br>
<br>
7. Insert one document into “Department” collection. (using insertOne) (Dname: ’CE’, HOD: ’Patel’)

    db.Department.insertOne({
        Dname: 'CE',
        HOD: 'Patel'
    })
<br>
<br>
8. Insert two documents into “Department” collection. (using insertMany)
(Dname:’IT’, HOD: ’Shah’
Dname:’ICT’, HOD: ’Mehta’)

    db.Department.insertMany([
        {
            Dname: 'IT',
            HOD: 'Shah'
        },
        {
            Dname: 'ICT',
            HOD: 'Mehta'
        }
    ])
<br>
<br>
12. Display all the documents of “Department” collection.

    db.Department.find()
<br>
<br>
13. Change the name of “Department” collection to “DeptDetail”.

    db.Department.renameCollection("DeptDetail")
<br>
<br>
14. Check whether “DeptDetail” collection exists or not. (using getCollectionNames)

    db.getCollectionNames().includes("DeptDetail")
<br>
<br>
15. Drop a collection named “DeptDetail” from the “Darshan” database.

    db.DeptDetail.drop()
<br>
<br>
16. Drop the “Darshan” database.

    db.dropDatabase()
<br>
<br>
17. Create a collection named “Student” collection with one documents in the “Darshan”
database. (Using insertOne) (Note: Student collection does not exist in Darshan database).
(Fields are Rno, Name, City, Age, Gender, MobileNo) Insert your own data.

    db.Student.insertOne({
        Rno: 102,
        Name: "Tanvi",
        City: "Rajkot",
        Age: 20,
        Gender: "Female",
        MobileNo: 1234567890
    })
<br>
<br>
18. Insert three documents into “Student” collection in the “Darshan” database. (Using
insertMany). (Fields are Rno, Name, City, Age, Gender, MobileNo) Insert your three friend’s data.

    db.Student.insertMany([
        {
            Rno: 101,
            Name: "abc",
            City: "Rajkot",
            Age: 20,
            Gender: "Female",
            MobileNo: 9876543210
        },
        {
            Rno: 103,
            Name: "def",
            City: "Rajkot",
            Age: 25,
            Gender: "Female",
            MobileNo: 9876556789
        },
        {
            Rno: 104,
            Name: "ghi",
            City: "Ahmedabad",
            Age: 20,
            Gender: "Female",
            MobileNo: 999900000
        }
    ])