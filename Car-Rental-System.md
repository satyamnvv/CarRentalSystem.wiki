                 # Functional Requirements Document for Car Rental System

### Purpose
### In Scope
### System Components
### Out Scope
### Assumptions
### Context Diagram

## Purpose
The purpose of this document is to give a detailed description of the requirements for the
development of Car Rental System Software for Pramati Technologies.
It will include in scope and out of scope functional requirements for development of car rental system.

## In Scope
Scope of the car rental System: The Car Rental System is a software which provides a common platform for customers and vendors.
	
Customers 
   * He can search for cars based on:
   * He can search for cars based on:
         location
         Type
         from date and to date
   * He can book a car(based on above search)
   * He can login into the system and logout
   * Fare will be calculated based on location, car type, number of days. 
   * He can cancel/edit a booking before starting the ride.
   * Live booking(out of scope)

Administrator
   * Can register a vendor
   * He can manage a vendor(add/remove/update)
   * Can view all customers and vendors.
   * Generating a report for particular location / car / vendor / customer. (out of scope)
   * He can manage branch/locations(CRUD) 

Vendor
   * Can do cars management (CRUD operations) 
   * He will give details like ( car type, car number, price per day, location where car is available)
   * Generating a report for a particular car

## System Components 

  * Search Service
  * Booking Service
  * Profile Service
  * Fare Service
  * Authentication Service
  * Registration Service

## Out Scope
   * Payment Service
   * Vendor can Generate a report for a particular month
   * Vendor can Generate a report for a particular cars at a location

## Assumptions

   * Admin role is created in the system as master data.
   * Customer leaves the car at the pickup location after use.

## Context Diagram
   
   ![](https://github.com/satyamnvv/CarRentalSystem/blob/master/Documents/context_diagram.png) 

