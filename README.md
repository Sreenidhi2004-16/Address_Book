# 📒 Address Book

## 1. Project Title
**Address Book – Contact Management System in C**

## 2. Project Overview
A menu-driven console application that stores and manages up to 100 contacts (name, phone number, email). Every entry is validated before it is accepted, and contacts are saved to a CSV file so they are loaded again the next time the program starts.

## 3. Features
- Create a contact with input validation
  - Name must not start with a digit
  - Phone must be exactly 10 digits, start with 6–9, and be unique
  - Email must have a valid `user@domain.com` format and be unique
  - Limited retry attempts for invalid input
- Search a contact by name, phone or email
- Edit an existing contact (with uniqueness checks)
- Delete a contact with a Y/N confirmation
- List all contacts sorted by name, phone or email
- Persistent storage in `contacts.csv` (auto-load on start, save on exit)

## 4. Technologies Used
- C programming language
- GCC compiler
- Linux / Unix terminal
- CSV file for storage

## 5. Concepts Used
- Structures and arrays of structures
- Functions and modular programming (multiple `.c` / `.h` files)
- String handling (`strcmp`, `strcpy`, `strchr`, `strlen`)
- Character classification (`isdigit`, `isalpha`)
- Input validation
- Bubble sort
- File handling (`fopen`, `fprintf`, `fscanf`)
- Switch-case menu handling

## 6. Project Structure
```
AddressBook/
├── main.c        # Menu and program flow
├── contact.c     # Create, search, edit, delete, list + validations
├── contact.h     # Structures and function prototypes
├── file.c        # Save / load contacts to CSV
├── file.h
└── contacts.csv  # Stored contacts
```

## 7. Compilation Instructions
```bash
gcc *.c -o a.out
./a.out
```

## 8. Sample Output
```
Contacts loaded successfully

Address Book Menu:
1. Create contact
2. Search contact
3. Edit contact
4. Delete contact
5. List all contacts
6. Save and Exit
Enter your choice: 1
Enter Name : Aarav Kumar
Name successfully created
Enter Phone Number : 9876543210
Phone number successfully created
Enter Email : aarav@gmail.com
Email successfully created
Contact Created Successfully

Enter your choice: 5
Select sort criteria:
1. Sort by name
2. Sort by phone
3. Sort by email
Enter your choice: 1
Sorting by name :
Index No Name        Phone        Email
1       Aarav Kumar  9876543210   aarav@gmail.com
2       Sree         7777778888   sree@gmail.com
3       Sree         8888999999   sree16@gmail.com
4       Sudha        9999888898   sudha@yahoo.com
5       varidhi      8888888877   var@gmail.com

Enter your choice: 6
Contacts saved successfully.
Exiting...
```
