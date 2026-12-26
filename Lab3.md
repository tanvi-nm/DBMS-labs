# LAB 3: Perform MongoDB Queries using `find`, `limit`, `skip` and `sort` methods

**Database:** `Darshan`  
**Collections:** `Deposit`

---

### 1. Create a collection named “Deposit” and insert below data.
```javascript
db.createCollection("Deposit");
db.Deposit.insertMany([
    {
        ACTNO: 101,
        CNAME: "ANIL",
        BRANCH: "KAROLBAGH",
        AMOUNT: 1000,
        ADATE: "1-3-95"
    },
    {
        ACTNO: 102,
        CNAME: "SUNIL",
        BRANCH: "AJNI",
        AMOUNT: 5000,
        ADATE: "4-1-96"
    },
    {
        ACTNO: 103,
        CNAME: "MEHUL",
        BRANCH: "KAROLBAGH",
        AMOUNT: 3500,
        ADATE: "17-11-95"
    },
    {
        ACTNO: 104,
        CNAME: "MADHURI",
        BRANCH: "CHANDI",
        AMOUNT: 1200,
        ADATE: "17-12-95"
    },
    {
        ACTNO: 105,
        CNAME: "PRAMOD",
        BRANCH: "M.G. ROAD",
        AMOUNT: 3000,
        ADATE: "27-3-96"
    },
    {
        ACTNO: 106,
        CNAME: "SANDIP",
        BRANCH: "ANDHERI",
        AMOUNT: 2000,
        ADATE: "31-3-96"
    },
    {
        ACTNO: 107,
        CNAME: "SHIVANI",
        BRANCH: "VIRAR",
        AMOUNT: 1000,
        ADATE: "5-9-95"
    },
    {
        ACTNO: 108,
        CNAME: "KRANTI",
        BRANCH: "NEHRU PLACE",
        AMOUNT: 5000,
        ADATE: "2-7-95"
    }
]);
```

---

### 2. Retrieve/Display all the documents of “Deposit” collection.
```javascript
db.Deposit.find().forEach(printjson);
```

---

### 3. Display first document of “Deposit” collection.
```javascript
db.Deposit.findOne();
```

---

### 4. Display first three documents of “Deposit” collection.
```javascript
db.Deposit.find().limit(3).forEach(printjson);
```

---

### 5. Display all the documents of ‘KAROLBAGH’ branch from “Deposit” collection.
```javascript
db.Deposit.find({BRANCH: {$eq: "KAROLBAGH"}}).forEach(printjson);
```

---

### 6. Display all the documents of “Deposit” collection whose amount is greater than 2000 and branch is ‘KAROLBAGH’.
```javascript
db.Deposit.find({AMOUNT: {$gt: 2000}, BRANCH: {$eq: "KAROLBAGH"}}).forEach(printjson);
```

---

### 7. Display all the documents of ‘KAROLBAGH’ as well as ‘AJNI’ branch from “Deposit” collection using OR.
```javascript
db.Deposit.find({$or: [{BRANCH: {$eq: "KAROLBAGH"}}, {BRANCH: {$eq: "AJNI"}}]}).forEach(printjson);
```

---

### 8. Display all the documents of “Deposit” collection whose amount is between 2000 and 3000 (inclusive).
```javascript
db.Deposit.find({$and: [{AMOUNT: {$gte: 2000}}, {AMOUNT: {$lte: 3000}}]}).forEach(printjson);
```

---

### 9. Display all the documents of “Deposit” collection belonging to any of these three branches: 'KAROLBAGH', 'CHANDI', or ‘VIRAR' using IN.
```javascript
db.Deposit.find({BRANCH: {$in: ["KAROLBAGH", "CHANDI", "VIRAR"]}}).forEach(printjson);
```

---

### 10. Display all the documents with CNAME, BNAME and AMOUNT fields from “Deposit“ collection.
```javascript
db.Deposit.find({}, {CNAME: 1, BRANCH: 1, AMOUNT: 1, _id: 0}).forEach(printjson);
```

---

### 11. Display all the documents of “Deposit” collection on ascending order by CNAME.
```javascript
db.Deposit.find().sort({CNAME: 1}).forEach(printjson);
```

---

### 12. Display CNAME and AMOUNT fields from “Deposit” collection from KAROLBAGH branch in descending order by AMOUNT.
```javascript
db.Deposit.find({}, {CNAME: 1, AMOUNT: 1, _id: 0}).sort({AMOUNT: -1}).forEach(printjson);
```

---

### 13. Display all the documents of “Deposit” collection on ascending order by AMOUNT and descending order by ACTNO.
```javascript
db.Deposit.find().sort({AMOUNT: 1, ACTNO: -1}).forEach(printjson);
```

---

### 14. Display last two documents of “Deposit” collection.
```javascript
db.Deposit.find().skip(db.Deposit.countDocuments()-2).forEach(printjson);
```

---

### 15. Display 6th and 7th documents of “Deposit” collection.
```javascript
db.Deposit.find().skip(5).limit(2).forEach(printjson);
```

---

### 16. Display the count (total no) of documents in “Deposit” collection.
```javascript
db.Deposit.countDocuments();
```

---

### 17. Find all customers who do NOT belong to 'CHANDI', or ‘VIRAR'.
```javascript
db.Deposit.find({BRANCH: {$nin: ["CHANDI", "VIRAR"]}}).forEach(printjson);
```

---

### 18. Display the top 3 customers whose amount is greater than 2000.
```javascript
db.Deposit.find({AMOUNT: {$gt: 2000}}).limit(3).forEach(printjson);
```

---

### 19. Skip the first 2 records after sorting the amount in ascending order and display the remaining documents.
```javascript
db.Deposit.find().sort({AMOUNT: 1}).skip(2).forEach(printjson);
```

---

### 20. Display customers whose amount is greater than 1000 and less than 4000, sorted by amount in descending order.
```javascript
db.Deposit.find({$and: [{AMOUNT: {$gt: 1000}}, {AMOUNT: {$lt: 4000}}]}).sort({AMOUNT: -1}).forEach(printjson);
```

---

### 21. Display customers from ‘KAROLBAGH’ or ‘ANDHERI’ branch whose amount is greater than 2000.
```javascript
db.Deposit.find({$and: [{BRANCH: {$in: ["KAROLBAGH","ANDHERI"]}}, {AMOUNT: {$gt: 2000}}]}).forEach(printjson);
```

---

### 22. Display customers whose amount is either 1000 or 5000, sort by amount in descending order, and skip the first record.
```javascript
db.Deposit.find({AMOUNT: {$in: [1000, 5000]}}).sort({AMOUNT: -1}).skip(1).forEach(printjson);
```

---

### 23. Display customers whose amount is greater than 1000 and whose branch is not ‘KAROLBAGH’. Sort the result in ascending order on amount.
```javascript
db.Deposit.find({$and: [{AMOUNT: {$gt: 1000}},{BRANCH: {$ne: "KAROLBAGH"}}]}).sort({AMOUNT: 1}).forEach(printjson);
```

---

### 24. Display the top 2 customers whose amount is between 1000 and 5000, sorted in descending order on amount.
```javascript
db.Deposit.find({$and: [{AMOUNT: {$gte: 1000}},{AMOUNT: {$lte: 5000}}]}).sort({AMOUNT: -1}).limit(2).forEach(printjson);
```

---

### 25. Display customers from KAROLBAGH or AJNI branch, sort by amount in descending order, skip the first record, and display the next 2 records.
```javascript
db.Deposit.find({BRANCH: {$in: ["KAROLBAGH", "AJNI"]}}).sort({AMOUNT: -1}).skip(1).limit(2).forEach(printjson);
```

---

### 26. Display customer name whose amount is greater than 1000 and less than 5000 OR whose branch is ‘VIRAR’.
```javascript
db.Deposit.find({$or: [{$and: [{AMOUNT: {$gt: 1000}}, {AMOUNT: {$lt: 5000}}]}, {BRANCH: {$eq: "VIRAR"}}]}).forEach(printjson);
```

---

### 27. Display customers whose amount is greater than 1000 and whose branch is neither ‘KAROLBAGH’ nor ‘AJNI’. Sort by amount in descending order, skip the first record, and display only the next 3 records.
```javascript
db.Deposit.find({$and: [{AMOUNT: {$gt: 1000}}, {BRANCH: {$nin: ["KAROLBAGH", "AJNI"]}}]}).sort({AMOUNT: -1}).skip(1).limit(3).forEach(printjson);
```