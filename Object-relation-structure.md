## Shipping line
### Booking
|PROPERTIES|
|--|
|ID|
|CompanyID|
|ArrivalTime|
|DepartureTime|
|PortID|
|PilotID|
|BookingState|
|AssociateBookings|
|Price|

### Ship
|PROPERTIES|
|--|
|ID|
|Name|
|Tonnage (tonnes)|
|Carryweight (tonnes)|
|Draft|
|Type|
|Width|
|Length|

## Harbour Master
### Pilot
|Properties|Outgoing/Incoming|
|--|--|
|ID|BOTH|
|Depth|OUTGOING|
|Tonnage|OUTGOING|
|Width|OUTGOING|
|Length|OUTGOING|
|Time|INCOMING|

## Port
### Port
|Properties|Outgoing/Incoming|
|--|--|
|ID|BOTH|
|Width|OUTGOING|
|Length|OUTGOING|
|Depth|OUTGOING|
|Price|INCOMING|