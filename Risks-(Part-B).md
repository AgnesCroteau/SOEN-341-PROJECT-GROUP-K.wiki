Risk #1: The user tries to add to cart an item that is out of stock and it goes through
---------------------------------------------------------------------------------------

- Counter measure #1: Send an alert to user that the item is out of stock and forbid the payment method to go through. 


Risk #2: If the user tries to edit its password in "manage my profile page" and tries to enter the same password. 
-----------------------------------------------------------------------------------------------------------------

- Counter measure #2: The system will not allow it. It will alert the user that the password has already been used. 

Risk #3: Storing the raw password in the database; major security flaw. 
If anyone gets access to the database all our users password will be readable
-----------------------------------------------------------------------------------------------------------------

- Counter measure #3:  We need to encrypt the password by hashing it (node.bcrypt.js) 

