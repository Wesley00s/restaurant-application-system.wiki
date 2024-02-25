# Detailed Documentation of the Restaurant System

## Entities

### User (Abstract)
- Attributes:
  - `userId` (Unique identifier of the user)
  - `userName` (User's name)
  - `email` (User's email address)
  - `numberPhone` (User's phone number)
  - `password` (User's password)
  - `cpf` (User's CPF)
  - `city` (User's city)
  - `street` (User's street)
  - `zipCode` (User's ZIP code)
  - `role` (User's privilege level, enum Role: USER, ADMIN, EMPLOYEE, CHEF, WAITER)

### Client (Inherits User)
- Inherited attributes from User
- Methods:
  - `requestItem()`: Method that allows the Client to request an Item.

### Employee (Inherits User)
- Inherited attributes from User
- Additional attributes:
  - `hiringDate` (Employee's hiring date)
- Methods:
  - `prepareOrder()`: Method that allows the Employee to prepare an order.
  - `serveTable()`: Method that allows the Employee to serve a table.

### EatingTable
- Attributes:
  - `tableId` (Unique identifier of the table)
  - `tableCapacity` (Capacity of the table)
  - `available` (Availability status of the table)

### Item
- Attributes:
  - `itemId` (Unique identifier of the Item)
  - `itemName` (Name of the Item)
  - `itemPrice` (Price of the Item)
  - `itemDesc` (Description of the Item)

### Ingredient
- Attributes:
  - `ingredientId` (Unique identifier of the Ingredient)
  - `ingredientName` (Name of the Ingredient)
  - `quantityInStock` (Quantity in stock of the Ingredient)
  - `itemId` (Reference to the Item to which the Ingredient belongs)

### Request
- Attributes:
  - `requestId` (Unique identifier of the Request)
  - `clientId` (Reference to the Client who made the request)
  - `employerId` (Reference to the Employee who attended the request)
  - `itemId` (Reference to the requested Item)
  - `tableId` (Reference to the Table of the request)

## Business Model

1. **Client requests Item:**
   - The Client requests an Item from the Waiter.

2. **Ingredient Update:**
   - The Ingredients necessary for the Item are updated in stock after the Client's request.

3. **Request:**
   - A Request is created containing the following data:
     - `requestId`
     - `clientId`
     - `employerId`
     - `itemId`
     - `tableId`

4. **Order Preparation:**
   - The Request is sent to the Chef, who is responsible for preparing the Items.

5. **Access Hierarchy:**
   - **Admin:**
     - Full access to the system of tables, clients, employee types, chef, and other admins.
   - **Chef:**
     - Access to the ingredients stock, tables, clients, and requests.
   - **Waiter:**
     - Access to tables and clients.
   - **Client:**
     - Access to tables and Items.

## Notes
- The role of each type of Employee (Admin, Chef, Waiter) is defined by the "role" attribute in the User class.
- The access hierarchy is maintained, with Admin having all privileges, followed by Chef, Waiter, and Client.
- The Ingredients stock is managed by the Chef.
- The Request contains information about the order, table, Client, and Employee responsible for the service.
- The main interaction starts with the Client, goes through the Waiter, is attended by the Chef, and finally, the order is prepared.
