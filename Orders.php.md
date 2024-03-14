# `Orders.php` Documentation

## Overview
- This document provides an overview of the file's structure and functionality.
- Orders.php handles various info and details regarding orders placed on the website.

## Table of Contents
- [Properties](#properties)
- [Methods](#methods)
  - [`__construct()`](#__construct)
  - [`createOrder()`](#createorder)
  - [`createOrderLine()`](#createorderline)
  - [`createOrderStatus()`](#createorderstatus)
  - [`deleteOrder()`](#deleteorder)
  - [`deleteOrderLine()`](#deleteorderline)
  - [`getAllOrderLinesByOrderID()`](#getallorderlinesbyorderid)
  - [`getAllOrdersByCustomerID()`](#getallordersbycustomerid)
  - [`getAllOrdersByOrderStatusNameAndCustomerID()`](#getallordersbyorderstatusnameandcustomerid)
  - [`getAllOrderStatuses()`](#getallorderstatuses)
  - [`getOrderByID()`](#getorderbyid)
  - [`getOrderStatusIDByName()`](#getorderstatusidbyname)
  - [`updateOrderDetails()`](#updateorderdetails)
  - [`updateOrderLineDetails()`](#updateorderlinedetails)
  - [`updateOrderStatus()`](#updateorderstatus)



## Properties
- Orders.php contains a single property


### `$database`



## Methods
- Orders.php contains a variety of methods used to provide functionality to the website.


### `__construct()`
Constructs the admin model and connects the database.

**Parameters** 
- `$database : PDO`

**Return** `N/A`


### `createOrder()`
Creates a new Order.

**Parameters**
- `$orderDetails : array<string|int, mixed>`
  - The Order details

*Return* `int|null` 
- The OrderID or null if failed to create.


### `createOrderLine()`
Creates a new OrderLine.

*Parameters*
- `$orderLineDetails : array<string|int, mixed>`
  - The OrderLine details

*Return* `int|null`
- The ID of the newly created OrderLine or null if failed to create.


### `createOrderStatus()`
Creates a new OrderStatus.

*Parameters*
- `$orderStatusName : string`
  - The name of the OrderStatus.

*Return* `int|null`
- The ID of the newly created OrderStatus or null if failed to create.


### `deleteOrder()`
Delete an existing Order.

*Parameters*
- `$orderID : int`
  - The unique identifier of the Order.

*Return* `bool`
- True if successful, false otherwise.


### `deleteOrderLine()`
Delete an existing OrderLine.

*Parameters*
- `$orderID : int`
- `$productID : int`

*Return* `bool`
- True if successful, false otherwise.


### `getAllOrderLinesByOrderID()`
Retrieve all OrderLines for a given OrderID.

*Parameters*
- `$orderID : int`
  - The unique identifier of the Order.

*Return* `array<string|int, mixed>|null`
- The OrderLines or null if not found.


### `getAllOrdersByCustomerID()`
Retrieve all Orders for a given Customer.

*Parameters*
- `$customerID : int`
- The unique identifier of the Customer.

*Return* `array<string|int, mixed>|null`
- The Orders or null if not found.


### `getAllOrdersByOrderStatusNameAndCustomerID()`
Retrieve all Orders for a given OrderStatus Name and CustomerID.

*Parameters*
- `$orderStatusName : string`
  - The name of the OrderStatus.

- `$customerID : int`
  - The unique identifier of the Customer.

*Return* `array<string|int, mixed>|null`
- The Orders or null if not found.


### `getAllOrderStatuses()`
Retrieve all OrderStatuses.

*Parameters* N/A

*Return* `array<string|int, mixed>|null`
- The OrderStatuses or null if not found.


### `getOrderByID()`
Retrieve Order details by OrderID.

*Parameters*
- `$orderID : int`
  - The unique identifier of the Order.

*Return* `array<string|int, mixed>|null`
- The Order details or null if not found.


### `getOrderStatusIDByName()`
Retreive OrderStatusID by Name from OrderStatus table.

*Parameters*
- `$orderStatusName : string`
  - The name of the OrderStatus.

*Return* `int|null` 
- The OrderStatusID or null if not found.


### `updateOrderDetails()`
Update an existing Order.

*Parameters*
- `$orderID : int`
  - The unique identifier of the Order.

- `$field : string`
  - The field to update.

- `$value : string`
  - The new value.

*Return* `bool`
- True if successful, false otherwise.


### `updateOrderLineDetails()`
Update an existing OrderLine.

*Parameters*
- `$orderID : int`
  - The unique identifier of the Order

- `$productID : int`
  - The unique identifier of the Product

- `$field : string`
  - The field to update.

- `$value : string`
  - The new value.

*Return* `bool`
- True if successful, false otherwise.


### `updateOrderStatus()`
Update an existing OrderStatus.

*Parameters*
- `$orderStatusID : int`
  - The unique identifier of the OrderStatus.

- `$newStatusName : string`
  - The new name of the OrderStatus.

*Return* `bool`
- True if successful, false otherwise.