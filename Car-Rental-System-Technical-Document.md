### High level architecture & Design
![](https://github.com/satyamnvv/CarRentalSystem/blob/master/Documents/archi1.png)
### Detail the various components of the application
**Search Service:**
This service provides APIs for the customer to perform below functionalities:
* Search cars based on his/her search criteria like by location*, by startDate and  endDate* , by carType (micro, mini, sedan or suv) etc.,
* Search available rental locations based on the city

**Booking Service:**
This service provides below APIs for the customer to perform below functionalities
* Book a car
* Cancel the booking

**Fare Calculator Service:**
This service provides APIs for the customer to provide the estimated fare based on the car selected and the pricePerDay set by the vendor.

**Reporting Service:**(out socpe)
This service provides APIs for the admin/vendor to perform below functionalities:
* Generate monthly reports of a customer/vendor
* Generate monthly report for a car
* Generate monthly report for a location

**Profile Service:**
This service provides for the admin/customer to perform below functionalities:
* To create profiles for a customer and vendor.
* Manage cars of a vendor
* Enables admin to manage vendors, locations.

**Authentication/Authorization service:**
This service provides APIs for admin, customer and vendor to login/logout into the car rental system.
It also provides APIs for sign-up new customer and new vendor.

**Logging Service**
Every Service will write log messages to JMS queue and Logging Service will get those messages and stores in files.
**Tech stack**
        ◦ Java 8
        ◦ Deployment  with Java8 and Java 12
        ◦ Spring and Spring boot modules(latest)
            ▪ web
            ▪ Data-JPA
            ▪ Spring security
            ▪ embeded tomcat
        ◦ Docker (latest)
        ◦ Kubernetes(Google cloud)
        ◦ Mysql 8.0
        ◦ Swagger API
        ◦ Junit( Mockito ) 
        ◦ Spring Test frame work

**Identify the learning involved**
    • Spring Security, Spring cloud
    • Docker 
    • Kubernetes(Google cloud)
    • Swagger API
    • REST API Design
