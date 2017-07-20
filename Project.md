# Grocery E-Store
Grocery E-Store is an online platform for grocery shopping. It provides different interfaces to the administrator, customers, and managers of the grocery store. 
## E-Store Features 
### Customers
     This portal will provide customers with capability for
              * Registering and Creating Profiles as user
              * Logging in using email, social network
              * Searching products 
              * Buying with credit cards
              * Placing/Cancelling orders
              * Pickup or delivery
              * Providing and viewing product ratings and reviews
              * Creating and saving grocery Wishlists/orders 
              * Following other users for their product ratings and reviews
### Managers
     This portal will provide store managers with capability for
              * Registering and Creating Profiles as manager
              * Logging in
              * Searching products 
              * Checking product availability(quantity)
              * Altering product prices 
              * Customers public information like shopping history 

### Admin
     This portal will provide the administrator with capability for
             * Logging in 
             * List, create, remove and update customers and managers
             * List, create, remove and update products and orders
             
### Anonymous Customers
     This portal will provide customers with capability for
              * Searching products 
              * Viewing product ratings and reviews
     
## Problem Statement
     
This web application should enable the operations of the grocery shopping store online.  
There are four different user types for this web application.  User types are Customers, Managers,
Administrator and Anonymous Customers.Functionalities and Privileges should be given based on the user roles. 

## Proposed Solution
    
The stated problem can be solved by using MEAN Stack elements.Those are defining and implementing a data model using
MongoDB, Web APIs for logging in, cart functionality etc, HTML, CSS, AngularJs for dynamic interface development, NodeJs
for server side scripting. This solution will be scalable because of the underlying MVC architecture which is driven by
using MEAN stack and by incorporating some of the best practices by modularizing the code.

### Potential domain objects
         * Products
         * Grocery List
         * Categories
         
### Potential human users
         * Customers
         * Managers

## Goals
### Customers
        * Searching products 
        * Buying with credit cards
        * Placing/Cancelling orders
### Managers
        * Checking product availability(quantity)
        * Altering product prices 
        * Customers public information like shopping history 


## User to User Relationships
### Customers
        * A Customer can follow other customers
        * A Customer can message managers
### Managers
        * A Manager can message customers
        * A Manager can block/unblock customers

## User to Domain Relationships
### Customers
        * A Customer can create and save Orders containing products
        * A Customer can write reviews to a product
### Managers
        * A Manager can subscribe to products for answering customer queries
        * A Manager can fulfill or cancel orders placed by customers

## Domain to Domain Relationships
### Product
        * A Product is part of many Orders
        * A Product can have multiple reviews

### Orders
        * An Order can have many products
        * An Order can be part of customers Wishlists

### Review
        * A review is tied to a product

### Wishlists
        * A Wishlist can have multiple orders
        * A Wishlist can have multiple products


# API
        * User Authentication (Google Web Authentication API)
        * Site Search (Google Custom Search)