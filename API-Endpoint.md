# `API Endpoint` Documentation

## Overview
The website contains a variety of files pertaining to the API and how its utilized within the website

## Table of Contents


## API Endpoints

### `/api/addAdmin`
`POST` to `addAdmin`
This adds a new admin to the database

*Requires*
- `$adminUsername`
  - The username of the admin
- `$adminPassowrd`
  - The password of the admin
- `$token`
  - Authentication token

*Respones* N/A


### `/api/addProduct`
`POST` to `addProduct`
This adds a new product to the database

*Requires*
- `$productName`
  - The name of the product
- `$productPrice`
  - The price of the product
- `$productStock`
  - The amount of stock of the product
- `$productDescription`
  - The product description
- `$productCategory`
  - What category is the product in
- `$Token`
  - The authentication token

*Response* N/A


### `/api/AddToken`
`POST` to `addToken`
This adds a new token to the database

*Requires*
- `$tokenName`
  - the name of the token
- `$tokenAdmin`
  - Which admin the token is associated with
- `$tokenExp`
  - The expiry date of the token
- `$token"
  - The authentication token

*Responses*
- `418`
  - "Invalid Token"
  - "Error parsing token expiry date"
  - "error creating token"


### `/api/cancelOrder`
`POST` to `cancelOrder`
cancels a current order

*Requires*
- `$orderID`
  - the order ID
- `$token$
  - the authentication token

*Responses*
- `418`
  - "The Order ID is not specified"
  - "Error cancelling order"


### `/api/deleteAdmin`
`POST` to `deleteAdmin`
Deletes an admin from the database

*Requires*
- `$adminID`
  - the id of the admin to be deleted
- `$token` 
  - the authentication token

*Response*
- `400`
  - "Admin ID not specified"
  - "echo `$message`"


### `/api/deleteCustomer`
`POST` to `deleteCustomer`
Deletes a customer from the database

*Requires*
- `$token` 
  - the authentication token
- `customerID`
  - the ID of the customer

*Response*
- `400`
  - "Customer ID not specified"
  - "echo `$message`"