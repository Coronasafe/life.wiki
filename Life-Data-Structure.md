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
