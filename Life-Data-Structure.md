# Shape of Data Schema



| id                 | string | An unique id for the entry in the base (It can we sl.no also)                                                          |
|--------------------|--------|------------------------------------------------------------------------------------------------------------------------|
| title              | string | Title of the entry                                                                                                     |
| category           | choice | oxygen | medicine | hospital | ambulance | helpline | vaccine                                                          |
| resource type      | choice | An Option from https://docs.google.com/spreadsheets/d/1I_V1K4pEoz1omlMaYC7tZScMYMlGAYBXzVpuvspws7E/edit#gid=1514280610 |
| address            | string | Addres of the resource                                                                                                 |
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


## Sample output from the master database

```
[
  {
    "id": 1740,
    "state_name": "Maharashtra",
    "district_name": "Mumbai City",
    "external_id": "15eeb94d-207f-48b3-bcfd-656781ad3fe5",
    "created_date": "2021-04-27T03:04:45.269036+05:30",
    "modified_date": "2021-04-27T03:04:45.269052+05:30",
    "deleted": false,
    "data_id": 679,
    "title": "Bhagi Laxmi Gases",
    "category": "oxygen",
    "resource_type": "",
    "address": "NILESH BHAI, PARESH BHAI",
    "phone_1": "9999999999",
    "phone_2": "",
    "email": "",
    "quantity_available": "",
    "price": "",
    "source_link": "",
    "comment": "Bogus Numbers",
    "created_by": "",
    "Verified_by": "",
    "last_verified_on": "April 25, 2021 7:24 PM",
    "downvotes": 0,
    "upvotes": 0,
    "created_job": 2,
    "district": 376,
    "state": 20
  }
]
```