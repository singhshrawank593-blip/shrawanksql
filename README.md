# shrawanksql
Here is the updated **README.md** with an **Author** section added:

---

# 📘 SAITM Users Database — README

This repository contains a **MySQL dump** file for a simple database named **`saitm`**, which includes a single table: **`users`**. The file can be used to recreate the database structure and insert sample data.

---

## ✍️ Author

**Shrawank Singh**
Developer & Database Designer

---

## 📂 File Included

* **`saitm_users.sql`**
  Contains the SQL commands to:

  * Create the `users` table
  * Insert sample user data
  * Apply necessary MySQL environment settings

---

## 🗂️ Table: `users`

The table stores basic information about students, including:

| Column Name | Data Type    | Description         |
| ----------- | ------------ | ------------------- |
| `name`      | varchar(100) | Name of the student |
| `roll_no`   | int          | Roll number         |
| `grade`     | varchar(10)  | Grade obtained      |
| `marks`     | int          | Marks secured       |

---

## 📥 Sample Data Included

The file inserts multiple rows including repeated entries for demonstration purposes.
Example entries:

```
('Shrawank', 5, 'A', 55)
('Satyam', 46, 'A+', 100)
('ishan', 54, 'A', 98)
('shivani', 12, 'B', 94)
```

---

## ▶️ How to Import the SQL File

You can import the `saitm_users.sql` file using either **MySQL CLI** or **phpMyAdmin**.

### 🔹 Using MySQL Command Line

```bash
mysql -u root -p saitm < saitm_users.sql
```

### 🔹 Using phpMyAdmin

1. Open **phpMyAdmin**
2. Create a new database: `saitm`
3. Go to the **Import** tab
4. Upload the file **`saitm_users.sql`**
5. Click **Go**

---

## 🛠️ How to Use the Table

### Fetch all users

```sql
SELECT * FROM users;
```

### Find duplicate records by roll number

```sql
SELECT name, roll_no, COUNT(*)
FROM users
GROUP BY name, roll_no
HAVING COUNT(*) > 1;
```

### Delete duplicate records (keeping one)

```sql
DELETE u1 FROM users u1
JOIN users u2
ON u1.name = u2.name 
AND u1.roll_no = u2.roll_no
AND u1.grade = u2.grade
AND u1.marks = u2.marks
AND u1.rowid > u2.rowid;
```

---

## 🏁 Conclusion

This dump file is useful for practicing:

* Database import/export
* Table creation
* Data cleaning (duplicate removal)
* Basic SQL querying


