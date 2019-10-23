### High level architecture & Design
### Detail the various components of the application
**Search Service:**
It is a service which provides APIs for the customer to perform below functionalities:
* Search cars based on his/her search criteria like by location*, by startDate and  endDate* , by carType (micro, mini, sedan or suv) etc.,
* Search available rental locations based on the city

**Booking Service:**
It is a service which provides below APIs for the customer to perform below functionalities
* Book a car
* Cancel the booking

**Fare Calculator Service:**
It is a service which provides APIs for the customer to provide the estimated fare based on the car 	selected and the pricePerDay set by the vendor.

**Reporting Service:**
It is a service which provides APIs for the admin/vendor to perform below functionalities:
* Generate monthly reports of a customer/vendor
* Generate monthly report for a car
* Generate monthly report for a location