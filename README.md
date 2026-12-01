# Student Record Management System in C

## Project Overview

The Student Record Management System is a menu-driven application developed using the C programming language. It manages student records using a **Singly Linked List** with dynamic memory allocation.

The project demonstrates modular programming, linked list operations, searching, sorting, file handling, and dynamic memory management.

Student records are stored permanently in a file named `student.dat`, allowing data to be maintained between program executions.

## Features

- **Add Student:** Insert new student records dynamically into the linked list.
- **Delete Student:** Remove an existing student record.
- **Display Students:** View all student records stored in the linked list.
- **Modify Student:** Update existing student details.
- **Search Student:** Search for a student record using the available search criteria.
- **Sort Records:** Arrange student records based on the selected sorting criteria.
- **File Handling:** Save and load student records using `student.dat`.
- **Exit:** Release allocated memory and terminate the application safely.

## Technologies Used

- Programming Language: C
- Data Structure: Singly Linked List
- Memory Management: Dynamic Memory Allocation (`malloc()` and `free()`)
- File Handling: File I/O operations (`fopen()`, `fread()`, `fwrite()`, `fclose()`)
- Concepts: Pointers, Structures, Functions, Modular Programming

## Project Structure

```text
Student-Record-Management-System/
│
├── stud_main.c
├── stud_add.c
├── stud_del.c
├── stud_show.c
├── stud_mod.c
├── stud_save.c
├── student.h
├── student.dat
└── README.md
```

## Module Description

| File | Responsibility |
|---|---|
| `stud_main.c` | Main function, menu and overall program flow |
| `stud_add.c` | Adding new student records |
| `stud_del.c` | Deleting existing student records |
| `stud_show.c` | Displaying student records |
| `stud_mod.c` | Modifying existing student details |
| `stud_save.c` | Saving and loading student records |
| `student.h` | Structure definitions, function declarations and prototypes |
| `student.dat` | File used for persistent student record storage |

## Compilation

Compile all source files using GCC:

```bash
gcc stud_main.c stud_add.c stud_del.c stud_show.c stud_mod.c stud_save.c -o student
```

## Execution

**Linux:**

```bash
./student
```

**Windows:**

```bash
student.exe
```

## Concepts Implemented

- Singly Linked List Creation and Traversal
- Dynamic Memory Allocation
- Insertion and Deletion of Nodes
- Searching and Sorting
- Record Modification
- File Handling and Data Persistence
- Modular Programming
- Memory Deallocation

## Learning Outcomes

Through this project, I gained practical experience in:

- Implementing linked lists using structures and pointers.
- Managing memory dynamically using `malloc()` and `free()`.
- Developing modular C applications using multiple source files.
- Performing searching, sorting, insertion, deletion and modification operations.
- Handling files to store and retrieve records permanently.
- Managing memory safely before program termination.


**Project:** Student Record Management System  
**Language:** C Programming  
**Domain:** Data Structures and File Handling  
**Data Structure:** Singly Linked List  
**Project Type:** Mini Project
