# `Orders.php` Documentation

## Overview
- This document provides an overview of the file's structure and functionality.
- Orders.php handles various info and details regarding orders placed on the website.

## Table of Contents
- [`Orders.php` Documentation](#ordersphp-documentation)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Properties](#properties)
    - [`$database`](#database)
  - [Methods](#methods)
  - [Orders Model](#orders-model)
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
  - [Order Line](#order-line)
    - [`__construct()`](#__construct-1)
    - [`getProductID()`](#getproductid)
    - [`setProductID()`](#setproductid)
    - [`getProductName()`](#getproductname)
    - [`setProductName()`](#setproductname)
    - [`getQuantity()`](#getquantity)
    - [`setQuantity()`](#setquantity)
    - [`getTotalStock()`](#gettotalstock)
    - [`setTotalStock()`](#settotalstock)
    - [`getUnitPrice()`](#getunitprice)
    - [`setUnitPrice()`](#setunitprice)
    - [`getTotalPrice()`](#gettotalprice)
    - [`getMainImage()`](#getmainimage)
    - [`setMainImage()`](#setmainimage)
    - [`getOtherImages()`](#getotherimages)
    - [`setOtherImages()`](#setotherimages)
  - [Order](#order)
    - [`__construct()`](#__construct-2)
    - [`getOrderID()`](#getorderid)
    - [`setOrderID()`](#setorderid)
    - [`getCustomerID()`](#getcustomerid)
    - [`setCustomerID()`](#setcustomerid)
    - [`getTotalAmount()`](#gettotalamount)
    - [`setTotalAmount()`](#settotalamount)
    - [`getOrderStatusID()`](#getorderstatusid)
    - [`setOrderStatusID()`](#setorderstatusid)
    - [`getOrderStatusName()`](#getorderstatusname)
    - [`setOrderStatusName()`](#setorderstatusname)
    - [`getOrderLines()`](#getorderlines)
    - [`addOrderLine()`](#addorderline)
    - [`removeOrderLine()`](#removeorderline)
    - [`getCheckedOutAt()`](#getcheckedoutat)
    - [`setCheckedOutAt()`](#setcheckedoutat)



## Properties
- Orders.php contains a single property


### `$database`



## Methods
- Orders.php contains a variety of methods used to provide functionality to the website.

## Orders Model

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


## Order Line

### `__construct()`
Construct a new OrderLine with an associated array

*Parameters* 
- `$orderLineDetails : array` 
  - The OrderLine details

*Return* N/A


### `getProductID()`
Get the ProductID of the OrderLine.

*Parameters* N/A

*Return* `int` 
- The ProductID.


### `setProductID()`
Set the ProductID of the OrderLine.

*Parameters*
- `$productID : int` 
  - The ProductID.

*Return* N/A


### `getProductName()`
Get the ProductName of the OrderLine.

*Parameters* N/A

*Return* `string` 
- The ProductName.


### `setProductName()`
Set the ProductName of the OrderLine.

*Parameters*
- `$productName : string` 
  - The ProductName.

*Return* N/A


### `getQuantity()`
Get the Quantity of the OrderLine.

*Parameters* N/A

*Return* `int` 
- The Quantity.


### `setQuantity()`
Set the Quantity of the OrderLine.

*Parameters*
- `$quantity : int`
  - The Quantity.

*Return* N/A


### `getTotalStock()`
Get the TotalStock of the OrderLine.

*Parameters* N/A

*Returns* `int` 
- The TotalStock.


### `setTotalStock()`
Set the TotalStock of the OrderLine.

*Parameters*
- `$totalStock : int`
  - The TotalStock.

*Returns* N/A


### `getUnitPrice()`
Get the UnitPrice of the OrderLine.

*Parameters* N/A

*Returns* `float` 
- The UnitPrice.


### `setUnitPrice()`
Set the UnitPrice of the OrderLine.

*Parameters*
- `$unitPrice : float` 
  - The UnitPrice.

*Return* N/A


### `getTotalPrice()`
Get the TotalPrice of the OrderLine.

*Parameters* N/A

*Returns* `float` 
- The TotalPrice.


### `getMainImage()`
Get the MainImage of the OrderLine.

*Parameters* N/A

*Return* `string` 
- The MainImage.


### `setMainImage()`
Set the MainImage of the OrderLine.

*Parameters*
- `$mainImage : string`
  - The MainImage.

*Return* N/A


### `getOtherImages()`
Get the OtherImages of the OrderLine.

*Parameters* N/A

*Return* `array` 
- The OtherImages.


### `setOtherImages()`
Set the OtherImages of the OrderLine.

*Parameters*
- `$otherImages : array`
  - The OtherImages.

*Return* N/A

## Order

### `__construct()`
Construct a new Order with an associated array

*Parameters*
- `$orderDetails : array`
  - The Order details

*Returns* N/A


### `getOrderID()`
Get the OrderID of the Order.

*Parameters* N/A

*Return* `int` 
- The OrderID.


### `setOrderID()`
Set the OrderID of the Order.

*Parameters*
- `$orderID : int` 
  - The OrderID.

*Returns* N/A


### `getCustomerID()`
Get the CustomerID of the Order.

*Parameters* N/A

*Returns* `int` 
- The CustomerID.


### `setCustomerID()`
Set the CustomerID of the Order.

*Parameters*
- `$customerID : int` 
  - The CustomerID.

*Returns* N/A


### `getTotalAmount()`
Get the TotalAmount of the Order.

*Parameters* N/A

*Returns* `float` 
- The TotalAmount.


### `setTotalAmount()`
Set the TotalAmount of the Order.

*Parameters*
- `$totalAmount : float`
  - The TotalAmount.

*Return* N/A


### `getOrderStatusID()`
Get the OrderStatusID of the Order.

*Parameters* N/A

*Returns* `int` 
- The OrderStatusID.


### `setOrderStatusID()`
Set the OrderStatusID of the Order.

*Parameters*
- `$orderStatusID : int`
  - The OrderStatusID.

*Returns* N/A


### `getOrderStatusName()`
Get the OrderStatusName of the Order.

*Parameters* N/A

*Return* `string` 
- The OrderStatusName.


### `setOrderStatusName()`
Set the OrderStatusName of the Order.

*Parameters*
- `$orderStatusName : string` 
  - The OrderStatusName.

*Return* N/A


### `getOrderLines()`
Get the OrderLines of the Order.

*Parameters* N/A

*Returns* `array` 
- The OrderLines.


### `addOrderLine()`
Add an OrderLine to the Order.

*Parameters*
- `$orderLine : OrderLine` 
  - The OrderLine to add.

*Returns* N/A


### `removeOrderLine()`
Remove an OrderLine from the Order.

*Parameters*
- `$productID : int` 
  - The ProductID of the OrderLine to remove.

*Returns* N/A


### `getCheckedOutAt()`
Get the CheckedOutAt timestamp of the Order.

*Parameters* N/A

*Returns* `string|null` 
- The CheckedOutAt timestamp or null if not found.


### `setCheckedOutAt()`
Set the CheckedOutAt timestamp of the Order.

*Parameters*
- `$checkedOutAt : string` 
  - The CheckedOutAt timestamp.

*Returns* N/A