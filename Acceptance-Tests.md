# Acceptance test suites for the user stories: Browse Items and Manage Profile

* A series of action done by the tester/user and the expected behaviour of the website. 
* We must create a successful and unsuccessful acceptance test.

## Browse Items #17

|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**:  The user selects "All Items" from the top navigation bar on the main page.<br/> **Expected Output**:  The user is redirected to a page that lists all the available items. | **N/A** | 
| **Input**:  The user inputs the item's name or number into the search bar.<br/> **Expected Output**: The user can view products with similar identifiers (name or item number). | **Input**: The user inputs invalid item name or number into the search bar.<br/> **Expected Output**: Error message ‘No match found’.| 
| **Input**: The user selects a filter. For example, sort by price (low to high).<br/> **Expected Output**: The user views items in an increasing order of least expensive to most expensive. | **N/A** | 
| **Input**:  The user selects any offered item.<br/> **Expected Output**: The user is taken to the item's description page. | **N/A**| 



***

## Manage Profile #52
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: User selects log in (VALID CREDENTIALS).<br/> **Expected Output**: User is redirected to profile page. |**Input**: User selects log in (INVALID CREDENTIALS).<br/> **Expected Output**: User is prompted to retry log in; Error Message “Invalid credentials”. |
| **Input**: User selects the edit button on the profile page.<br/> **Expected Output**: The user is taken to the appropriate revision page. | **N/A** |
| **Input**: Once the user completes the modifications in the revision page, the user selects save.<br/> **Expected Output**: The user is returned to their profile page and the revision tab is closed. After the update is registered, the user’s data takes precedence. | **N/A** |
|**Input**: The user selects the cancel button on the revision page.<br/> **Expected Output**: The user's modification is disregarded. The user is returned to their profile page and the revision tab is closed. No update made. | **N/A**  |

