# High level architecture & Design
#     2 Detail the various components of the application
##         2.2 Search Service:
          It is a service which provides APIs for the customer to perform below functionalities:
    • Search cars based on his/her search criteria like by location*, by startDate and  endDate* , by carType (micro, mini, sedan or suv) etc.,
    •  Search available rental locations based on the city
##         2.3        Booking Service:
	It is a service which provides below APIs for the customer to perform below functionalities
		- Book a car
		- Cancel the booking
##         2.4      Fare Calculator Service:
	It is a service which provides APIs for the customer to provide the estimated fare based on the car 	selected and the pricePerDay set by the vendor.

##         2.5     Reporting Service:
	It is a service which provides APIs for the admin/vendor to perform below functionalities:
		- Generate monthly reports of a customer/vendor
		- Generate monthly report for a car
		- Generate monthly report for a location
##         2.6     Profile Service:
	It is a service which provides for the admin/customer to perform below functionalities:
		- To create profiles for a customer and vendor.
		- Manage cars of a vendor
		- Enables admin to manage vendors, locations.
##         2.7   Authentication/Authorization service:
          It is a service which provides APIs for admin, customer and vendor to login/logout into the car rental 	system.
          It also provides APIs for sign-up new customer and new vendor.
##         2.8 Logging Service
	Every Service will write log messages to JMS queue and Logging Service will get those messages and stores in files.
#     3 Tech stack
        ◦ Java 8
        ◦ Deployment  with Java8 and Java 12
        ◦ Spring and Spring boot modules(latest) version: 2.1.9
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
#     4 Identify the learning involved
    • Spring Security, Spring cloud
    • Docker 
    • Kubernetes(Google cloud)
    • Swagger API
    • REST API Design
    5 Technologies architecture enhancements not included because of time constraint
	Enhancing Booking Service to handle huge requests by maintaining a JMS queue
	SSO 