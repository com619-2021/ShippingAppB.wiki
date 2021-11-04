## Abstract

These requirements are to be used to create epics and issues for the DEV team to work on. The application will first be developed as a proof of concept, then move into an MVP if decision point 1 is sucessful.

## purpose of application

## The requirements 

|Requirement ID | Requirement Description | Priority | Type |
|---------------|-------------------------|------|----------|
|001 |There must be 2 rest apis that are accessed for bookings and catalogue.| Highest |Functional|
|002|Each API must have user acounts| High |system|
|003|Each API must have user access levels |Highest |system|
|004|The booking API will accept a booking with these parameters: cargo type (passenger / non-passenger), cargo weight in UK Tonnes, volume of the cargo will take up in m^3|Highest|functional|
|005|From the parameters the size of ship will be deduced |Highest |Functional|
|006|Once the size of the ship needed is deduced, a call to the port service will need to be made to get booking times |Highest |functional|
|007|A request will be sent to the harbour masters asking for available pilots for the given size of ship |Highest| functional|
|008|The availability of both port and pilot will be cross-referenced to ensure there is a pilot available to dock in the correct port |Highest| functional|
|009|The rest API for bookings will allow the customer to choose a time and date from available options |Highest |functional|
|010|Once a customer has selected a booking, a receipt will be got from the other services API to ensure that their services are booked |Highest |functional|
|011|The rest api for bookings will return a sum of the prices for services and the breakdown of the total |Highest |functional|
|012|The customer will be able to cancel their bookings |Highest |system|
|013|The customer will be able to inform the bookings api of a late arrival |highest |system|
|014|The bookings api will disseminate the late booking information to the other services |Highest |functional|
|015|The ship will need to have these properties: weight of ship(UK tonneage), depth ship can go(meters), cargo carry type, ID, Carry weight (tonnes) |Highest |system|
|016|Booking properites: ID, customer company ID, Arrival time, Depature time (from docked port), port ID, pilot ID| highest | functional|
|017|Port service require a date, ship draft, ship width and ship length for a booking| highest | system|


         