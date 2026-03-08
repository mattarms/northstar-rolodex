# Original Article: Creative Computing Magazine

**Author:** John Armstrong, 8035 Cole St., Downey, CA 90242.

---

## Program Overview

This program was inspired and adapted from 'Mailer' program which is part of the North Star user library and written by K. Randazzo. It was developed as a name and address retrieval system but could possibly be used as a general-purpose data base system in other applications. With modifications and enhancements it could definitely be made into a good general-purpose data base system.

## Requirements

My requirements were derived from a need to search through a number of records using a "descriptor" or alternatively, a surname. A detailed list of requirements include the ability to:

1. Search by Descriptor word.
2. Search by Surname.
3. Search by any Keyword contained in the file.
4. Alphabetize entire file by Descriptor or Surname.
5. Add records to the file.
6. Update, examine, or delete a record.
7. List the entire file.

## Implementation

The program was written utilizing North Star BASIC and DOS. The flexibility and power in the string variable commands, used to format a printed record and put data into the fields of the records, was a joy to use.

### Search Functionality

Searching is accomplished by descriptor or surname (specifying letter or word) or by a KEY string which can be any alphanumeric combination believed to be in the file. A display of the record in which they are contained follows each HIT.

The speed of searching is quite fast when using the descriptor or surname. It's quite slow when using the KEY string search but still useful in finding a record containing a unique string.

### Extensibility

This type of program could be adapted to file library items. It would allow rapid access to specific Keyword items for such things as notebooks, magazine articles and books. Another adaptation of the program could be in the rapid access of real estate listings containing key requirements from a client or a salesperson. By using multiple files one could initiate multiple key string searches. Suppose, for example, the real estate agent was interested in finding a listing containing a 3 BDRM, Pool, ELM ST, < 100,000, corner lot, Detached Garage. This would result in possibly six searches eliminating several listings with each pass. Then, on the final pass the resultant printout would reveal the listings that met the description or even if no printout resulted it still would be useful information indicating that, at present, no listing met all the requirements.

## Technical Notes

Before running this program a file must be created of the proper length and type to run with North Star BASIC/DOS or whatever BASIC system you're using. The number of blocks assigned determine the number of records the file can contain. A little thought should be given to your own particular needs.

A menu list assists the user in selecting the proper module and full prompting after accessing the module will be displayed.

---

## Glossary

**File** - Consists of a number of records.

**Record** - Consist of Descriptor word, Surname, Forname, Address, Town, State, Zipcode and Telephone number. All of which are contained within their own fields.

**Field** - A specified and fixed number of bytes assigned to each of the functional words or groups of words.

**Alphabetizing** - Sorting of records in a file in alphabetical order using the descriptor or surname of each record as the object of the sort.

**Random Access of a file** - Accessing a record directly, in a file directly.

**Descriptor** - A word selected to best describe a person or a company's relation to you (e.g., PLUMBER, ELECTRICIAN, FRIEND, ENGINEER, etc.)

---

*Published in Creative Computing Magazine*
