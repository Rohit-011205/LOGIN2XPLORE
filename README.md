# Student Enrollment Form — JsonPowerDB

A simple web form to store and manage student enrollment data using JsonPowerDB as the backend database.

---


## Description

This project is a browser-based Student Enrollment Form built with HTML, CSS, and JavaScript. It connects to **JsonPowerDB (JPDB)** to store, retrieve, and update student records in real time — no page reload needed.

The form manages one table:

| Database | Table |
|---|---|
| SCHOOL-DB | STUDENT-TABLE |

**Fields in the form:**

| Field | Type | Note |
|---|---|---|
| Roll No. | Text | Primary Key |
| Full Name | Text | |
| Class | Text | e.g. 10-A |
| Birth Date | Date | |
| Address | Text | |
| Enrollment Date | Date | |

**How it works:**
- Enter a Roll No. — if it exists in JPDB, the record is fetched and shown (Update mode)
- If it does not exist, an empty form is shown (Save mode)
- Save stores a new record, Update modifies the existing one
- Reset clears the form back to the initial state

---

## Benefits of Using JsonPowerDB

- **Simple to use** — you send a plain JSON string to the API. No complex setup or SQL needed.
- **Fast** — JPDB is built on PowerIndeX engine which is one of the fastest data processing engines.
- **No backend code needed** — the database is directly accessible from frontend JavaScript using AJAX calls.
- **Multiple commands in one API** — PUT, GET, UPDATE, DELETE all go to the same endpoint `/api/iml`, just change the `cmd` field.
- **Schema-free** — you do not need to define columns before storing data. Just send the JSON and it stores it.
- **Free to use** — JsonPowerDB provides a free tier suitable for student projects and learning.
- **Token-based authentication** — secure access using a connection token, no username/password setup on the client side.

---

## Scope of Functionalities

- Enter Roll No. to check if a student record already exists
- Automatically switch between **Save mode** (new student) and **Update mode** (existing student)
- Validate that no field is left empty before saving or updating
- Fetch and display existing student data from JPDB on lookup
- Store new student records to JPDB using PUT command
- Update existing records using UPDATE command
- Reset form to initial state after every operation

---

## Examples of Use

**Saving a new student:**
```
Roll No.         → 21         (not in DB → Save mode opens)
Full Name        → Rohit Kadam
Class            → 12-C
Birth Date       → 2012-03-12
Address          → Pune
Enrollment Date  → 2024-06-01
→ Click Save → record stored in SCHOOL-DB / STUDENT-TABLE
```

**Fetching and updating an existing student:**
```
Roll No.  → 21   (exists in DB → form fills automatically)
Address   → Mumbai  (change this)
→ Click Update → record updated in JPDB
```

**JPDB PUT request example (what the code sends internally):**
```json
{
  "token"  : "your-token-here",
  "dbName" : "SCHOOL-DB",
  "rel"    : "STUDENT-TABLE",
  "cmd"    : "PUT",
  "jsonStr": {
    "rollNo"     : "21",
    "fullName"   : "Rohit Kadam",
    "cls"        : "12-C",
    "birthDate"  : "2012-03-12",
    "address"    : "Pune",
    "enrollDate" : "2024-06-01"
  }
}
```

---

## Project Status

Working. The form is complete and functional.  
Replace `"YOUR KEY HERE"` in the config section of `student_enrollment.html` with your JPDB connection token to run it.

```js
// line 4 in the script block
var TOKEN = "YOUR KEY HERE";
```

---

## Release History

| Version | Date | Description |
|---|---|---|
| v0.1 | April 2026 | Initial release — Student Enrollment Form with JPDB integration (PUT, GET, UPDATE) |

---
- No localStorage — all data lives in JsonPowerDB
- Single HTML file, easy to run in any browser
- Designed as a college micro project for learning form handling and database integration
