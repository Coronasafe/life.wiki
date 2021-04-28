# How you can convert your data to our structure
https://www.loom.com/share/25d3607a99d748d6940ebc10b6acb23f

# Shape of Data Schema

| id                 | string | An unique id for the entry in the base (It can we sl.no also)                                                          |
|--------------------|--------|------------------------------------------------------------------------------------------------------------------------|
| title              | string | Title of the entry                                                                                                     |
| category           | choice | one of [oxygen,medicine,hospital,ambulance,helpline,vaccine]                                                           |
| resource type      | choice | An Option from https://docs.google.com/spreadsheets/d/1I_V1K4pEoz1omlMaYC7tZScMYMlGAYBXzVpuvspws7E/edit#gid=1514280610 |
| address            | string | Addres of the resource                                                                                                 |
| pincode            | string | pincode of the resource                                                                                                |
| description        | string | A text field that could be used to explain more                                                                        |
| phone_1            | string | Primary contact number                                                                                                 |
| phone_2            | string | Additional phone number                                                                                                |
| email              | string | email for the resource                                                                                                 |
| district           | choice | An option from https://docs.google.com/spreadsheets/d/1I_V1K4pEoz1omlMaYC7tZScMYMlGAYBXzVpuvspws7E/edit#gid=717318514  |
| state              | choice | An option from https://docs.google.com/spreadsheets/d/1I_V1K4pEoz1omlMaYC7tZScMYMlGAYBXzVpuvspws7E/edit#gid=559639268  |
| quantity_available | string | Quantity / Avilability status of the resource                                                                          |
| price              | string | Cost for the resource                                                                                                  |
| source_link        | string | Link to the source                                                                                                     |
| comment            | string | Review comments                                                                                                        |
| created_by         | string | Name or the source / individual                                                                                        |
| created_on         | string | Last verified date time in iso 8601 format                                                                             |
| verified_by        | string | Name of the verifier                                                                                                   |
| last_verified_on   | string | Last verified date time in iso 8601 format                                                                             |
| verification_status| string | unavailable, available, unreachable, bogus, not verified, verified, 3rd_party_verified                                 |
| city               | string | City of the resource                                                                                                   |
| hospital_available_normal_beds| string | available normal beds - add only for hospitals                                                              |
| hospital_available_oxygen_beds| string | available oxygen beds - add only for hospitals                                                              |
| hospital_available_icu_beds| string | available icu beds - add only for hospitals                                                                    |
| hospital_available_ventilator_beds| string | available ventilator beds - add only for hospitals                                                      |



## Sample output from the master database

```
[
  {
    "id": 91089,
    "state_name": "Maharashtra",
    "district_name": "Mumbai City",
    "data_source": "source_url",
    "data_name": "Care",
    "external_id": "b6a0e2f7-920e-453b-83ae-db42b93b0cb0",
    "created_date": "2021-04-28T23:48:18.857267+05:30",
    "modified_date": "2021-04-28T23:48:18.857291+05:30",
    "deleted": false,
    "data_id": 1046,
    "title": "Sageer Ahmed",
    "category": "oxygen",
    "resource_type": "",
    "description": "free provision of oxygen, but currently no supplies. waiting for returns from recovered patients.",
    "address": "SHREE CHANDRA PRABHU JAIN DERASAR TRUST, Jain mandir road, near Vodafone gallery, bandra west Mumbai 400050.",
    "phone_1": "9945333356",
    "phone_2": "",
    "email": "",
    "quantity_available": "",
    "price": "",
    "source_link": "https://twitter.com/intent/tweet?url=https%3A%2F%2Findiacovidresources.in%2F&text=",
    "comment": "Unavailable Stock",
    "created_on": "",
    "created_by": "",
    "Verified_by": "",
    "last_verified_on": "April 25, 2021 7:24 PM",
    "downvotes": 0,
    "upvotes": 0,
    "created_job": 1,
    "district": 378,
    "state": 22
  },
]
```