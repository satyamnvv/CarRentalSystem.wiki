## Description
This service helps to authenticate the Car Rental System(CRS) Users. Provides the token which helps in accessing protected resources.

## Tech
Java8,
Spring Boot2.1.9,
Spring OAuth2
Mysql5.6,
swagger

 
## Purpose
The purpose of this document is to give a detailed description of the requirements for the
development of auth-service for Car Rental System.

## Scope
Provides signup for the Customers and Vendors. Once user is signed up, he will be able to login into the Car Rental System.
User token can be invalidated (User logout).
Can get new accessToken in case of expiry using refreshToken.
User token can be validated.

## API
   http://34.70.139.10:8096/auth-service/swagger.html

## Db Modal:
   
![](https://github.com/satyamnvv/CarRentalSystem/blob/master/Documents/auth-service/AuthServiceERD.png)







  
