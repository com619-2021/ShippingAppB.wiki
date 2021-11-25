This is to show the JSON used as parameters for ReSTful communication.

## Getting Pilot Availability
[Pilot Avalability JSON](files/GetPilotAvailabilityExample.json)
```JSON
{
    "dayOfArrival": "2021-05-12",
    "ship": {
        "shipLength": 678.3,
        "shipWidth": 67.0,
        "shipDraft": 34.5,
        "uuid": "38400000-8cf0-11bd-b23e-10b96e4ef00d",
        "shipType": "Cargo"
    },
    "berth": {
        "berthId": 1,
        "longitude": -1.395619,
        "latitude": 50.88949
    }
}
```

## Getting Berth Services
[Getting Berth Services](files/GettingBerthServices.json)
```JSON
{
    "dayOfBooking": "2021-05-12",
    "ship": {
        "shipLength": 678.3,
        "shipWidth": 67.0,
        "shipDraft": 34.5,
        "uuid": "38400000-8cf0-11bd-b23e-10b96e4ef00d",
        "shipType": "Cargo"
    }
}
```

## Receipt Example
[Receipt Example](files/recepitExample.json)
```JSON
{
    "ID": 1234567890,
    "OrderLines": [
        {
            "Description": "Berth Reservation - Berth XYZ",
            "Type": "Berth Service",
            "Cost": 12.34
        },
        {
            "Description": "Harbour - Guiding",
            "Type": "Harbourmasters",
            "Cost": 23.45
        },
        {
            "Description": "Port - Unloading",
            "Type": "Port Service",
            "Cost": 23.45
        }
    ]
}
```
