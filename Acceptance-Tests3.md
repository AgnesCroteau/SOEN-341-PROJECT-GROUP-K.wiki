# Acceptance test suites for the user stories

* A series of action done by the tester/user and the expected behaviour of the website. 
* We must create a successful and unsuccessful acceptance test.


## Sellers posting ad about products on the application #7
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in seller selects “Add a product” on the “Inventory” page.<br/> **Expected Output**: The seller is redirected to the “Add a product” page and is prompted for product details (product name, image, SKU, description, quantity, and price). | **N/A** | 
| **Input**: The seller selects “Save changes” after completing all required fields on the “Add a product” page.<br/> **Expected Output**: The seller’s “Inventory” page reflects the saved changes. Customers can view and search for the newly added product in the "Browse Items" page.| **N/A** | 

***

## Removing/Modifying Quantity of Items From Cart #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “Remove Item” on a product listed in the “Cart” page.<br/> **Expected Output**: The Cart reflects update. Item is removed and price at checkout reflects update. | **N/A** | 
| **Input**: A logged in user selects “Clear Cart” on the “Cart” page.<br/> **Expected Output**: The user's Cart is now empty and check out balance is 0.00$| **N/A** | 
| **Input**: A logged in user modifies the quantity of the product by selecting the "QTY" drop down menu on the "Cart" page.<br/> **Expected Output**: The user's Cart reflects the change of the quantity of products and pricing. | **N/A** | 

***

## Check out #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “Check out” on the “Cart” page.<br/> **Expected Output**: The user is redirected to the "check out" page and can view the order summary (products, shipping fees, taxes and total). | **N/A** | 
| **Input**: A logged in user selects "Payment" .<br/> **Expected Output**: The user is redirected to the "payment" page and is prompted for payment credentials. If payment successful the order is placed. | **Input**: A logged in user selects "Payment" .<br/> **Expected Output**: The user is redirected to the "payment" page and is prompted for payment credentials. If payment unsuccessful the order is not placed and user receives error message: "unable to place order at this time". | 

***

##  Cancel Order (USER) #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects “My orders” on the “Home Page” page.<br/> **Expected Output**: The user is redirected to the “My orders” page and can view all orders that were placed by user. | **N/A** | 
| **Input**: A logged in user selects “Cancel Order” on an order that is not yet shipped on the “Orders Page” page.<br/> **Expected Output**: The user’s order is canceled and user receives refund for the canceled order. “Orders” page reflects the changes.| **Input**: A logged in user selects “Cancel Order” on an order that has already been shipped on the “Orders Page” page.<br/> **Expected Output**: The user is unable to cancel order and the "Cancel Order" button is disabled.| 

***

## View Product Details #
|Successful Test Case|Unsuccessful Test Case|
| ------------- | ------------- | 
| **Input**: A logged in user selects an item on "Browse items" page.<br/> **Expected Output**: The user is redirected to the item's description page and can view the product name, price, description, quantity and add to cart button. | **N/A** | 


