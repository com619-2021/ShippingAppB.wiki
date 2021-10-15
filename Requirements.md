## purpose of application

## The requirements

There are 2 main types of requirement for this project, these are: required (R) and Nice to haves (N). 

|Requirement ID | Requirement Description | Type |
|---------------|-------------------------|------|
|001 |There must be a REST API that accepts requests to book a shipping line slot. This will require information on: ships inventory (both cargo and passenger) and weight of that inventory. |R |
|002 |The application must use a REST API that calls out to the port micro-service for a port booking. |R |
|003 |The application will need customer confirmation of their booking. |N |
|004 |The REST API must accept a request to cancel a booking. |R |
|005 |The REST API must accept a request to update inform other services of a late arrival. |R |
|006 |The REST API must return a price for the booking. |R (not sure if this is our responsibility)|
|007 |A Database is needed to store the booking references received from other services. |R |
|008 |The database should be accessible via the REST API to provide booking information to other services. |R |
|009 |
         