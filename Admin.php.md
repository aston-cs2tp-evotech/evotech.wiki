# `Admin.php` Documentation

## Overview
- This document provides an overview of the file's structure and functionality.
- Admin.php handles various functionality relating to managing administrator details.

## Table of Contents
- [Properties](#properties)
- [Methods](#methods)
  - [`__construct()`](#__construct)
  - [`addAdmin()`](#addadmin)
  - [`getAdminByUID()`](#getadminbyuid)
  - [`getAdminByUsername()`](#getadminbyusername)
  - [`updateAdmin()`](#updateadmin)


## Properties
- Admin.php contains a single property



### `$database`



## Methods
- Admin.php contains a variety of methods used to provide functionality to the website.



### `__construct()`
Constructs the admin model and connects the database.

**Parameters** 
- `$database : PDO`

**Return** `N/A`


### `addAdmin()`
Adds a new admin to the database

**Parameters** 
- `$adminData : array<string|int, mixed>`
  - The admin details to add inluding username and password.

**Return** `array<string|int, mixed>|null`
- The registered admin details or null if registration fails.

### `getAdminByUID()`
Retrieve admin details by UID.

**Parameters** 
- `$adminID : int`
  - The unique identifier of the admin.

**Return** `array<string|int, mixed>|null`
- The admin details or null if not found.

### `getAdminByUsername()`
Retrieve admin details by username.

**Parameters**
- `$username : string`
  - The username of the admin.

**Return** `array<string|int, mixed>|null`
- The admin details or null if not found.

### `updateAdmin()`
Update an admin's details.

**Parameters**
- `$adminID : int`
  - The unique identifier of the admin.

- `$field : string`
  - The field to update.

- `$value : string`
  - The new value.

**Return** `bool`
- True if the update was successful, false otherwise.
