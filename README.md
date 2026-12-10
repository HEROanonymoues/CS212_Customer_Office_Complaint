Customer Complaint Office
CS212 - Data Structures course project.

A console application for a customer complaint office. Customers are stored in a
linked list, new complaints wait in a queue (FIFO) until an employee resolves
them, resolved complaints are kept in a stack (LIFO), and every complaint is
also stored in a BST for fast search by ID. Data is saved to txt files on exit
and loaded back on the next run.

Team
Ibrahim Abdelfattah - 200080487
[Student Name - University ID]
[Student Name - University ID]
[Student Name - University ID]
[Student Name - University ID]
Registered practical section: 7175

How to compile and run
The project is one file: main.cpp (in the Source_Code folder). It uses only
standard C++ (iostream, string, fstream, sstream, cctype), no external
libraries.

On Linux / macOS:

text
g++ main.cpp -o complaint_office
./complaint_office
On Windows (Command Prompt or MinGW):

text
g++ main.cpp -o complaint_office.exe
complaint_office.exe
It also compiles with any C++ compiler (Code::Blocks, Dev-C++, OnlineGDB).
Just create a new project/file, paste the code, and build.

How to use
The program starts with an empty system on the first run (or loads saved data
if the txt files exist). The menu:

text
1.  Add Customer
2.  Show Customers
3.  Delete Customer
4.  Add Complaint
5.  Show pending complaints
6.  Resolve next complaint
7.  Show Resolved complaints
8.  Remove Last Resolved
9.  Search Complaint by ID
10. Show All complaints (Sorted)
11. Show All Complaints (preorder)
12. Update Customer
13. Update complaint
14. Delete complaint
15. Sort Pending by Customer ID
16. Exit
Typical workflow: add a customer (1), add a complaint for him (4), the
complaint waits in the queue, resolve it (6) which moves it to the stack and
its status becomes Resolved, remove it from the stack (8) which archives it,
then the customer can be deleted (3) because he has no active complaints
anymore.

Data structures used
Structure
Where it is used in the project
Linked List	Customer records (id, name, phone)
Queue (circular array)	Complaints waiting to be resolved, FIFO
Stack (array)	Resolved complaints, last resolved is on top
BST	All complaints by unique ID, used for search and sorted display

Option 15 uses bubble sort to show pending complaints sorted by customer ID.
We chose bubble sort because it is simple and the queue holds max 100
complaints, so the O(n^2) time is acceptable. BST search is O(log n) for
looking up complaints by ID.

Complaint status
Pending (in the queue) -> Resolved (moved to the stack by option 6) ->
Archived (removed from the stack by option 8).

A customer cannot be deleted while he still has a Pending or Resolved
complaint. Complaint IDs are unique. The issue text cannot contain the |
character because it is used as the separator in the save files.

Save files
On exit the program writes two files in the same folder:

customers.txt - one line per customer: id|name|phone
complaints.txt - one line per complaint: id|customer id|status|issue,
then a QUEUE line and a STACK line with the saved order
Delete both files to start with an empty system again.

Notes and limitations
The queue and the stack are fixed arrays with capacity 100.
Wrong input (letters instead of numbers, empty input, too long numbers)
shows an error message and asks again, it does not crash the program.
Tested with normal cases, empty structures, duplicate IDs, invalid input,
and full capacity (100 records).
