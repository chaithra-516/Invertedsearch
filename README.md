# Invertedsearch
Inverted Search Using Hashing in C
Overview

This project implements an Inverted Search System using the Hashing technique in C.
The application creates an indexed database for multiple text files, allowing fast word searching and efficient retrieval of file information.

An inverted search is commonly used in:

Search engines
Document indexing systems
Keyword-based retrieval applications

The project stores:

Words
File names
Word occurrence counts

using linked lists and hash tables.

Features
Create database from multiple text files
Store words efficiently using hashing
Search words quickly across files
Display complete database
Save database to a file
Update database from saved file
Handles duplicate words efficiently
Technologies Used
Programming Language: C
Concepts Used:
Hashing
Linked Lists
File Handling
Dynamic Memory Allocation
Structures
Command Line Arguments
Data Structures
Project Structure
.
├── main.c
├── functions.c
├── validate.c
├── create_database.c
├── search_database.c
├── display.c
├── save.c
├── update_database.c
├── inverted.h
└── database.txt
Working Principle
1. File Validation
Checks whether files exist
Verifies file extensions
Removes duplicate files
Ignores empty files
2. Database Creation
Reads words from input files
Generates hash index using first character
Stores data in linked lists
3. Searching
User enters a word
Hash index is calculated
Corresponding linked list is searched
Displays file name and occurrence count
4. Save & Update
Database can be saved into a file
Existing database can be restored later
Data Structure Used
Main Node

Stores:

Word
Link to file list
Next word node
Sub Node

Stores:

File name
Word count
Next file node
Compilation

Use GCC compiler:

gcc main.c functions.c validate.c create_database.c search_database.c display.c save.c update_database.c -o inverted
Execution
./inverted file1.txt file2.txt file3.txt
Menu Options
1. Create Database
2. Display Database
3. Search Database
4. Save Database
5. Update Database
6. Exit
Sample Output
Database Creation
Files are validated successfully
Database created successfully
Search Operation
Enter the word to search : data

Word found
File : sample.txt
Count : 5
Key Challenges & Learnings
Implementing hashing for faster search operations
Managing multiple linked lists dynamically
Handling duplicate words and files efficiently
Understanding real-time indexing concepts used in search engines
Applications
Search Engines
File Indexing Systems
Digital Libraries
Document Retrieval Systems
Text Analysis Tools
