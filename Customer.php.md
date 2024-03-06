# `Customer.php` Documentation

## Overview
- This document provides an overview of the file's structure and functionality.
- This document provides methods for manipulating customer details.

## Table of Contents
- [Properties](#properties)
- [Methods](#methods)
  - [`__construct()`](#__construct)
  - [`getCustomerByEmail()`](#getcustomerbyemail)
  - [`getCustomerByUID()`](#getcustomerbyuid)
  - [`getCustomerByUsername()`](#getcustomerbyusername)
  - [`registerCustomer()`](#registercustomer)
  - [`updateCustomerDetail()`](#updatecustomerdetail)



## Properties
- Customer.php contains a single property



### `$database`



## Methods
- Customer.php contains a variety of methods used to provide functionality to the website.



### `__construct()`
Constructs the admin model and connects the database.

**Parameters** 
- `$database : PDO`

**Return** `N/A`


### `getCustomerByEmail()`
Retrieve customer details by email.

**Parameters*
- `$email : string`
  - The email of the customer.

**Return** `array<string|int, mixed>|null` 
- The customer details or null if not found.


### `getCustomerByUID()`
Retrieve customer details by UID.

**Parameters* 
- `$customerID : int`
  - The unique identifier of the customer.

**Return** `array<string|int, mixed>|null`
- The customer details or null if not found.


### `getCustomerByUsername()`
Retrieve customer details by username.

**Parameters**
- `$username : string`
  - The username of the customer.

**Return** `array<string|int, mixed>|null`
- The customer details or null if not found.


### `registerCustomer()`
Register a new user.

*Parameters*
- `$userData : array<string|int, mixed>`
  - The user data including email, username, address, and password hash.

*Return* `array<string|int, mixed>|null` 
- The registered customer details or null if registration fails.


### `updateCustomerDetail()`
Update a customer's details.

*Parameters*
- `$UID : int`
  - The unique identifier of the customer.

- `$field : string`
  - The field to update.

- `$value : string`
  - The new value.

*Return* `bool`
- True if the update is successful, false otherwise.