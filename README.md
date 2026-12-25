# Student Record Management System

Menu-driven C program that keeps student records (roll number, name, marks) in a text file, with a login for two roles.

| Role | Can do |
|---|---|
| Admin | Add, update, delete, search and display records |
| User | Search and display records |

Written for the Coding Skills I course at SRM University AP, to practise structures, file handling and modular code.

## Run it
```bash
gcc student_records.c -o student_records
./student_records
```
On the first run, answer `y` to create a login. Logins are kept in `credentials.txt` and records in `students.txt`, next to the program.

**Note:** passwords are stored as plain text, because this is a learning project. Don't use a real password.
