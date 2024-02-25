## Notes
- The role of each type of Employee (Admin, Chef, Waiter) is defined by the "role" attribute in the User class.
- The access hierarchy is maintained, with Admin having all privileges, followed by Chef, Waiter, and Client.
- The Ingredients stock is managed by the Chef.
- The Request contains information about the order, table, Client, and Employee responsible for the service.
- The main interaction starts with the Client, goes through the Waiter, is attended by the Chef, and finally, the order is prepared.
