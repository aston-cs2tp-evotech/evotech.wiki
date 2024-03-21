# `Products.php` Documentation

## Overview
- This document provides an overview of the file's structure and functionality.
- Products.php handles managing individual products, their images, and their details.


## Table of Contents
- [Properties](#properties)
- [Methods](#methods)
  - [`__construct()`](#__construct)
  - [`addProduct()`](#addproduct)
  - [`addProductCompatibility()`](#addproductcompatibility)
  - [`addProductImage()`](#addproductimage)
  - [`addProductSlot()`](#addproductslot)
  - [`deleteProduct()`](#deleteproduct)
  - [`deleteProductImage()`](#deleteproductimage)
  - [`getAllCompatibleProducts()`](#getallcompatibleproducts)
  - [`getAllProducts()`](#getallproducts)
  - [`getCategories()`](#getcategories)
  - [`getProductByID()`](#getproductbyid)
  - [`getProductByName()`](#getproductbyname)
  - [`getProductCompatibility()`](#getproductcompatibility)
  - [`getProductImages()`](#getproductimages)
  - [`getProductSlots()`](#getproductslots)
  - [`updateProductDetail()`](#updateproductdetail)


## Properties
- Products.php contains a single property



### `$database`



## Methods
- Products.php contains a variety of methods used to provide functionality to the website.


### `__construct()`
ProductModel constructor.

*Parameters*
- `$database : PDO`
  - The database connection.

*Return* N/A


### `addProduct()`
Add a new product.

*Parameters*
- `$productData : array<string|int, mixed>`
  - The product data including name, price, and stock.

*Return* `array<string|int, mixed>|null` 
- The added product details or null if adding fails.


### `addProductCompatibility()`
Add compatibility for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

- `$compatibilityID : int`
  - The unique identifier of the compatibility type.

- `$slotType : string`
  - The type of slot compatibility (e.g., USB, PCIe).

*Return* `bool` 
- True if the addition is successful, false otherwise.


### `addProductImage()`
Add an image for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

- `$imageName : string`
  - The name of the image.

*Return* N/A


### `addProductSlot()`
Add slot type for a product.

*Parameters*
- $productID : int
  - The unique identifier of the product.

- $slotType : string
  - The type of slot compatibility (e.g., USB, PCIe).

*Return* `bool`
- True if the addition is successful, false otherwise.


### `deleteProduct()`
Delete a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `bool`
- True if the deletion is successful, false otherwise.


### `deleteProductImage()`
Delete an image for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

- `$imageName : string`
  - The name of the image file.

*Return* `bool`
- True if the deletion is successful, false otherwise.


### `getAllCompatibleProducts()`
Retrieve all products that are compatible with a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `array<string|int, mixed>|null` 
- An array of compatible products or null if not found.


### `getAllProducts()`
Retrieve all products.

*Parameters* N/A

*Return* `array<string|int, mixed>|null`
- An array of product details or null if no products found.


### `getCategories()`
Get all categories.

*Parameters* N/A

*Return* `array<string|int, mixed>|null`
- An array of category details or null if not found.


### `getProductByID()`
Retrieve product details by ID.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `array<string|int, mixed>|null` 
- The product details or null if not found.


### `getProductByName()`
Retrieve product details by name.

*Parameters*
- `$productName : string`
  - The name of the product.

*Return* `array<string|int, mixed>|null`
- The product details or null if not found.


### `getProductCompatibility()`
Retrieve compatibility types for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `array<string|int, mixed>|null`
- An array of compatibility types or null if not found.


### `getProductImages()`
Retrieve all images for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `array<string|int, mixed>|null` 
- An array of image details or null if not found.


### `getProductSlots()`
Retrieve slot types for a product.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

*Return* `array<string|int, mixed>|null` 
- An array of slot types or null if not found.


### `updateProductDetail()`
Update a product's details.

*Parameters*
- `$productID : int`
  - The unique identifier of the product.

- `$field : string`
  - The field to update.

- `$value : string|int`
  - The new value.

*Return* `bool`
- True if the update is successful, false otherwise.