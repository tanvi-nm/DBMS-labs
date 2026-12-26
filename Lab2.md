# LAB 2: Perform MongoDB Queries using `use`, `create`, `show`, `drop` and `insert` Methods

**Database:** `Darshan`, `DIET`  
**Collections:** `Department`, `DeptDetail`, `Student`  

---

### 1. Create a new database named “Darshan”
```javascript
use Darshan
```

---

### 2. List all the databases
```javascript
show dbs
// or
show databases
```

---

### 3. Display the name of current (selected) database
```javascript
db
```

---

### 4. Select “DIET” database
```javascript
use DIET
```

---

### 5. Create a collection named “Department” in the “Darshan” database (Using `createCollection`)
```javascript
db.createCollection("Department")
```

---

### 6. List all the collections in the “Darshan” database
```javascript
show collections
```

---

### 7. Insert one document into “Department” collection (Using `insertOne`)
```javascript
db.Department.insertOne({
    Dname: "CE",
    HOD: "Patel"
})
```

---

### 8. Insert two documents into “Department” collection (Using `insertMany`)
```javascript
db.Department.insertMany([
    { Dname: "IT", HOD: "Shah" },
    { Dname: "ICT", HOD: "Mehta" }
])
```

---

### 9. Display all the documents of “Department” collection
```javascript
db.Department.find()
```

---

### 10. Change the name of “Department” collection to “DeptDetail”
```javascript
db.Department.renameCollection("DeptDetail")
```

---

### 11. Check whether “DeptDetail” collection exists or not (Using `getCollectionNames`)
```javascript
db.getCollectionNames().includes("DeptDetail")
```

---

### 12. Drop a collection named “DeptDetail” from the “Darshan” database
```javascript
db.DeptDetail.drop()
```

---

### 13. Drop the “Darshan” database
```javascript
db.dropDatabase()
```

---

### 14. Create a collection named “Student” with one document in the “Darshan” database (Using `insertOne`)
```javascript
db.Student.insertOne({
    Rno: 102,
    Name: "Tanvi",
    City: "Rajkot",
    Age: 20,
    Gender: "Female",
    MobileNo: 1234567890
})
```

---

### 15. Insert three documents into “Student” collection in the “Darshan” database (Using `insertMany`)
```javascript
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
```