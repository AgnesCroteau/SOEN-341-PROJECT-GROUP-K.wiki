# Acceptance test suites for the user stories: Browse Items and Manage Profile

* A series of action done by the tester/user and the expected behaviour of the website. 
* We must create a successful and unsuccessful acceptance test.

## Browse Items

|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**:  The user selects "All Items" from the top navigation bar on the main page.<br/> **Expected Output**:  The user is redirected to a page that lists all the available items. | **N/A** | 
| **Input**:  The user inputs the item's name or number into the search bar.<br/> **Expected Output**: The user can view products with similar identifiers (name or item number). | **Input**: The user inputs invalid item name or number into the search bar.<br/> **Expected Output**: Error message ‘No match found’.| 
| **Input**: The user selects a filter. For example, sort by price (low to high).<br/> **Expected Output**: The user views items in an increasing order of least expensive to most expensive. | **N/A** | 
| **Input**:  The user selects any offered item.<br/> **Expected Output**: The user is taken to the item's description page. | **N/A**| 



***

## Manage Profile
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: User selects log in (VALID CREDENTIALS).<br/> **Expected Output**: User is redirected to profile page. |**Input**: User selects log in (INVALID CREDENTIALS).<br/> **Expected Output**: User is prompted to retry log in; Error Message “Invalid credentials”. |
| **Input**: User selects the edit button on the profile page.<br/> **Expected Output**: The user is taken to the appropriate revision page. | **N/A** |
| **Input**: Once the user completes the modifications in the revision page, the user selects save.<br/> **Expected Output**: The user is returned to their profile page and the revision tab is closed. After the update is registered, the user’s data takes precedence. | **N/A** |
|**Input**: The user selects the cancel button on the revision page.<br/> **Expected Output**: The user's modification is disregarded. The user is returned to their profile page and the revision tab is closed. No update made. | **N/A**  |


***

## User Authentication
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: User selects Log In/Sign Up icon.<br/> **Expected Output**: User is redirected to Log In page and has the option to select Sign Up.|**N/A**| 
| **Input**: Both conditions are met (User enters an email and password).<br/> **Expected Output**: System verifies authentication.|**Input**: Conditions are not met (User is missing email or/and password).<br/> **Expected Output**: Error Message “Missing required field”.| 
| **Input**: Valid Log In credentials (email & password).<br/> **Expected Output**: User is redirected to profile page.|**Input**: Invalid Log In credentials (email OR password).<br/> **Expected Output**: Error Message “Invalid credentials”.| 

***

## User Registration
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: User selects Sign up on Log In page.<br/> **Expected Output**: User is redirected to the Registration page. | **N/A** | 
| **Input**: Valid email and password.<br/> **Expected Output**: User has successfully Signed Up. | **Input**: Invalid email address OR password.<br/> **Expected Output**: Error Message “Please enter a valid email and password”. | 


***

## Retrieve order (USER)
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “Cart” (PRODUCTS IN CART).<br/> **Expected Output**: The user is redirected to the “Cart” page and can view products added to cart (order summary). | **N/A** | 
| **Input**: A logged in user selects “Cart” (EMPTY CART).<br/> **Expected Output**: The user is redirected to the “Cart” page and can view a message on screen “Your cart is empty”.| **N/A** | 



***

## Adding items to the shopping cart
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects an item that is in stock to add to cart. The user selects “Add to cart”.<br/> **Expected Output**: The item appears in the user’s cart/checkout page. | **Input**: A logged in user selects an item that is out of stock to add to cart. The user selects “Add to cart”.<br/> **Expected Output**: The “Add to cart” is disabled when the item is out of stock.| 
| **Input**: The logged in user selects “Cart” in the navigation bar.<br/> **Expected Output**: The user is redirected to the checkout page and can review all added products in cart.| **N/A** | 


***

## Sellers posting ad about products on the application
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in seller selects “Add a product” on the “Inventory” page.<br/> **Expected Output**: The seller is redirected to the “Add a product” page and is prompted for product details (product name, image, SKU, description, quantity, and price). | **N/A** | 
| **Input**: The seller selects “Save changes” after completing all required fields on the “Add a product” page.<br/> **Expected Output**: The seller’s “Inventory” page reflects the saved changes. Customers can view and search for the newly added product in the "Browse Items" page.| **N/A** | 



