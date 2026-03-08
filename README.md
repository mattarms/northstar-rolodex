# Northstar Rolodex: A Contact Management System (1980)

A contact management and database system written in Northstar BASIC for the Northstar Horizon computer. Originally published in *Creative Computing Magazine*, this program represents a sophisticated approach to personal information management on early microcomputers.

## Overview

**Rolodex** is a complete CRUD application for managing contacts with multiple search modes, sorting capabilities, and a thoughtfully-designed user interface. Written by John Armstrong in 1980, the program demonstrates solid systems design: fixed-record file I/O, efficient searching algorithms, and extensible architecture.

## Features

- **Multi-modal search**: Find contacts by descriptor (e.g., "PLUMBER"), surname, or keyword
- **Sorting**: Alphabetize the entire database by descriptor or surname using quicksort
- **Full CRUD operations**: Add new contacts, update existing ones, examine, or delete
- **Bulk listing**: Print the entire contact database with formatted output
- **User-friendly navigation**: Field-level undo (`^` to go back), pagination support for dot-matrix printers
- **Efficient file I/O**: Random-access file handling on disk (no need to load entire database into memory)

## Technical Details

### Language & Platform
- **Language**: Northstar BASIC
- **Target Hardware**: Northstar Horizon computer
- **File System**: Northstar DOS

### Architecture

The program uses fixed-size records stored sequentially in a binary file:

```
Record format (156 bytes):
├─ Descriptor (20 chars)
├─ Surname (20 chars)
├─ Forename (20 chars)
├─ Address (40 chars)
├─ Town (20 chars)
├─ State (13 chars)
├─ Zipcode (7 chars)
└─ Telephone (15 chars)
```

This design enables direct random access: entry N is at file offset `N * 156 + 5` bytes.

### Algorithms

**Quicksort Implementation**: The program includes a full quicksort implementation (lines 1720-2270) optimized for disk-based file operations. Rather than loading entries into memory, the sort performs in-place partitioning via file I/O, demonstrating sophisticated systems-level thinking for a microcomputer environment.

**Search**: Three search modes trade off performance for flexibility:
- Descriptor/surname search: O(n) sequential scan, fast
- Keyword search: O(n*m) substring matching, slower but more flexible

## Usage

```bash
LOAD ROLODEX.BAS
RUN
```

The program displays an interactive menu:
```
#1....ADD TO LIST          #6....KEYWORD SEARCH
#2....LIST ENTRIES         #7....DESCRIPTOR SEARCH
#3....EXAMINE ONE ENTRY    #8....ALPHABETIZE LIST (BY SURNAME)
#4....UPDATE AN ENTRY      #9....ALPHABETICAL SEARCH
#5....DELETE AN ENTRY      #10...EXIT PROGRAM
                            #11...ALPHABETIZE LIST (BY DESCRIPTOR)
```

### Navigation

- **`^` (caret)**: Go back to previous field during entry
- **Space**: Keep existing value when editing
- **`/` (slash)**: Undo (field-specific rollback)

## Historical Context

This program was written in 1980 for the Northstar Horizon, one of the first successful personal computers. At the time, contact management software was either non-existent or expensive. Armstrong's Rolodex demonstrates that thoughtful software engineering was possible even on severely resource-constrained hardware.

The program was published in **Creative Computing Magazine**, indicating its value to the early computing community. The article included design philosophy, extensibility notes, and real-world use cases (real estate listings, library catalogs).

## Design Insights

From the original article, Armstrong's design philosophy included:

1. **Extensibility**: The program is designed as a general-purpose database, not just a contact manager. It could be adapted for library catalogs, real estate listings, or any structured record system.

2. **Performance awareness**: Trade-offs are explicit. Descriptor/surname search is fast; keyword search is slower but more flexible.

3. **Systems thinking**: Understanding file I/O, record layout, and memory constraints led to an efficient implementation that doesn't require loading the entire database into RAM.

4. **User experience**: Menu-driven interface with full prompting, field-level navigation, and pagination support for dot-matrix printers.

## Files

- `ROLODEX.BAS` — The complete program source code
- `ARTICLE.md` — The original Creative Computing Magazine article by John Armstrong
- `README.md` — This file

## Building/Running

To run this program, you'll need:
- A Northstar Horizon computer (or an emulator)
- Northstar BASIC
- Northstar DOS

For modern systems, you can use a Northstar emulator or adapt the code to a modern BASIC interpreter (though some syntax adjustments would be needed).

## Notes on the Code

The original code has been transcribed from printed source material. The logic is intact, though OCR corrections were necessary during transcription. The program implements:

- Quicksort with O(n log n) average performance
- Multiple search strategies with clear performance tradeoffs
- Structured control flow using GOSUB subroutines
- Efficient file I/O with random access

## Legacy

This program represents an important moment in computing history: the application of solid software engineering principles to personal computers. When most software was either corporate mainframe code or hobbyist games, Armstrong built a practical, extensible tool.

The code is a snapshot of how professional developers approached the constraints of 1980s microcomputers: careful resource management, algorithmic awareness, and user-focused design.

---

**Author**: John Armstrong, Downey, CA
**Year**: 1980
**Published**: Creative Computing Magazine
**Language**: Northstar BASIC
**Platform**: Northstar Horizon
