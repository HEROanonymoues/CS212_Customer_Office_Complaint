# Customer Complaint Office

**CS212 - Data Structures course project**

A console application for a customer complaint office. Customers are stored in a linked list, new complaints wait in a queue (FIFO) until an employee resolves them, resolved complaints are kept in a stack (LIFO), and every complaint is also stored in a BST for fast search by ID. Data is saved to txt files on exit and loaded back on the next run.

---

## Team

| # | Student Name | University ID |
|---|--------------|---------------|
| 1 | Ibrahim Abdelfattah | 200080487 |
| 2 | [Student Name] | [University ID] |
| 3 | [Student Name] | [University ID] |
| 4 | [Student Name] | [University ID] |
| 5 | [Student Name] | [University ID] |

**Registered practical section:** 7175

---

## How to Compile and Run

The project is one file: `main.cpp` (in the `Source_Code` folder). It uses only standard C++ (`iostream`, `string`, `fstream`, `sstream`, `cctype`), no external libraries.

| Platform | Compile | Run |
|----------|---------|-----|
| Linux / macOS | `g++ main.cpp -o complaint_office` | `./complaint_office` |
| Windows (Command Prompt or MinGW) | `g++ main.cpp -o complaint_office.exe` | `complaint_office.exe` |

It also compiles with any C++ compiler (Code::Blocks, Dev-C++, OnlineGDB). Just create a new project/file, paste the code, and build.

---

## How to Use

The program starts with an empty system on the first run (or loads saved data if the txt files exist).

### Menu

| No. | Option | No. | Option |
|-----|--------|-----|--------|
| 1 | Add Customer | 9 | Search Complaint by ID |
| 2 | Show Customers | 10 | Show All complaints (Sorted) |
| 3 | Delete Customer | 11 | Show All Complaints (preorder) |
| 4 | Add Complaint | 12 | Update Customer |
| 5 | Show pending complaints | 13 | Update complaint |
| 6 | Resolve next complaint | 14 | Delete complaint |
| 7 | Show Resolved complaints | 15 | Sort Pending by Customer ID |
| 8 | Remove Last Resolved | 16 | Exit |

### Typical Workflow

| Step | Action | Menu Option | Result |
|------|--------|-------------|--------|
| 1 | Add a customer | 1 | Customer is stored in the linked list |
| 2 | Add a complaint for him | 4 | The complaint waits in the queue |
| 3 | Resolve it | 6 | Moves to the stack, status becomes Resolved |
| 4 | Remove it from the stack | 8 | The complaint is archived |
| 5 | Delete the customer | 3 | Allowed, because he has no active complaints anymore |

---

## Data Structures Used

| Structure | Where It Is Used in the Project |
|-----------|---------------------------------|
| Linked List | Customer records (id, name, phone) |
| Queue (circular array) | Complaints waiting to be resolved, FIFO |
| Stack (array) | Resolved complaints, last resolved is on top |
| BST | All complaints by unique ID, used for search and sorted display |

### Algorithms

| Feature | Algorithm | Complexity | Reason |
|---------|-----------|------------|--------|
| Option 15: Sort Pending by Customer ID | Bubble sort | O(n²) | Simple, and the queue holds max 100 complaints, so the time is acceptable |
| Search Complaint by ID | BST search | O(log n) | Fast lookup of complaints by ID |

---

## Complaint Status

| Status | Meaning | How It Gets There |
|--------|---------|-------------------|
| Pending | In the queue | Add Complaint (option 4) |
| Resolved | Moved to the stack | Resolve next complaint (option 6) |
| Archived | Removed from the stack | Remove Last Resolved (option 8) |

**Flow:** Pending (in the queue) → Resolved (moved to the stack by option 6) → Archived (removed from the stack by option 8)

### Rules

| Rule | Description |
|------|-------------|
| Customer deletion | A customer cannot be deleted while he still has a Pending or Resolved complaint |
| Unique IDs | Complaint IDs are unique |
| Issue text | Cannot contain the `\|` character because it is used as the separator in the save files |

---

## Save Files

On exit the program writes two files in the same folder:

| File | Content | Format |
|------|---------|--------|
| `customers.txt` | One line per customer | `id\|name\|phone` |
| `complaints.txt` | One line per complaint, then a QUEUE line and a STACK line with the saved order | `id\|customer id\|status\|issue` |

Delete both files to start with an empty system again.

---

## Notes and Limitations

| Topic | Details |
|-------|---------|
| Capacity | The queue and the stack are fixed arrays with capacity 100 |
| Input validation | Wrong input (letters instead of numbers, empty input, too long numbers) shows an error message and asks again, it does not crash the program |
| Testing | Tested with normal cases, empty structures, duplicate IDs, invalid input, and full capacity (100 records) |
