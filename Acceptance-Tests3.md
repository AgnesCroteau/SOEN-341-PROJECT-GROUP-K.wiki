# Acceptance test suites for the user stories

* A series of action done by the tester/user and the expected behaviour of the website. 
* We must create a successful and unsuccessful acceptance test.


## Sellers posting ad about products on the application #7
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in seller selects “Add a product” on the “Inventory” page.<br/> **Expected Output**: The seller is redirected to the “Add a product” page and is prompted for product details (product name, image, SKU, description, quantity, and price). | **N/A** | 
| **Input**: The seller selects “Save changes” after completing all required fields on the “Add a product” page.<br/> **Expected Output**: The seller’s “Inventory” page reflects the saved changes. Customers can view and search for the newly added product in the "Browse Items" page.| **N/A** | 

***

## Removing Items From Cart #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “Remove Item” on a product listed in the “Cart” page.<br/> **Expected Output**: The Cart reflects update. Item is removed and price at checkout reflects update. | **N/A** | 
| **Input**: A logged in user selects “Clear Cart” on the “Cart” page.<br/> **Expected Output**: The user's Cart is now empty and checkout balance is 0.00$| **N/A** | 

***

## Check out #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “Check out” on the “Cart” page.<br/> **Expected Output**: The user is redirected to the "check out" page and can view the order summary (products and pricing). | **N/A** | 
| **Input**: A logged in user selects "Payment" .<br/> **Expected Output**: The user is redirected to the "payment" page and is prompted for payment credentials. | **N/A** | 

