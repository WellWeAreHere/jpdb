# Student Enrollment Form using JsonPowerDB

## Description

This project is a Student Enrollment Form developed using HTML, Bootstrap, JavaScript, jQuery and JsonPowerDB (JPDB).

The application allows users to store, retrieve and update student information in a database. The Roll Number acts as the primary key for identifying each student.

### Database Details

- Database Name: SCHOOL-DB
- Relation Name: STUDENT-TABLE
- Primary Key: Roll-No

### Input Fields

- Roll Number
- Full Name
- Class
- Birth Date
- Address
- Enrollment Date

### Features

- Automatically checks whether the entered Roll Number exists in the database.
- Allows users to save new student records.
- Retrieves existing student records and allows modification.
- Dynamically enables and disables input fields and control buttons.
- Validates input fields before saving or updating records.
- Prevents duplicate Roll Numbers during normal single-user operation.
- Provides a Reset button to clear the form.
- Communicates with JsonPowerDB using AJAX and JSON requests.

## Benefits of using JsonPowerDB

- Simple and easy-to-use NoSQL database.
- Schema-free database design.
- Supports JSON-based data storage and retrieval.
- Provides ready-to-use APIs for database operations.
- Reduces development time and code complexity.
- Supports fast data retrieval through indexing.
- Eliminates the need to maintain a separate database server for this application.
- Provides JavaScript libraries that simplify database communication.
- Supports multiple database operations through IML and IRL.
- Suitable for rapid application development and prototyping.

## Technologies Used

- HTML5
- Bootstrap
- JavaScript
- jQuery
- AJAX
- JsonPowerDB
- JPDB Commons JavaScript Library

## How to Run

1. Clone or download this repository.
2. Open the `index.html` file in Visual Studio Code.
3. Configure your JsonPowerDB connection token.
4. Run the HTML file using Live Server.
5. Enter a Roll Number to retrieve or create a student record.

## Release History

### Version 1.0.0 — Initial Release

- Implemented the Student Enrollment Form.
- Integrated JsonPowerDB for database operations.
- Implemented Save, Update and Reset functionality.
- Added primary key validation and automatic record retrieval.
- Added input validation and dynamic form controls.
- Configured HTTPS for secure API communication.

GitHub Repository: https://github.com/WellWeAreHere/jpdb

## Security

A valid JsonPowerDB connection token is required to access the database. Private connection tokens should not be committed to a public GitHub repository.

## Project Status

Developed as a micro project to demonstrate database integration and CRUD concepts using JsonPowerDB.
