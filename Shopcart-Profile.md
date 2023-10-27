Link page : https://canary.aronawa.com/account/myaccount/

## Get Data Profile

<img width="1680" alt="Screen Shot 2022-05-30 at 16 19 58" src="https://user-images.githubusercontent.com/17718215/170961445-296db935-9cfa-4899-b49e-fb534585bbf2.png">

Endpoint: `https://canary.bhinnekalocal.com/shark-backend/contact/regular/78389` <br />
Method: `GET`  <br />
Response:
```
{
  "code": 200,
  "data": {
    "userId": "78389",
    "name": "Linda TurLten",
    "email": "sahabat_cimon_stg@yopmail.com",
    "phone": "081808696890",
    "otherPhone": "",
    "bod": "1993-04-11",
    "gender": "female",
    "status": "ACTIVATED",
    "jobTitle": "",
    "memberType": "Aronawa Bisnis",
    "createdAt": "2021-03-30T16:00:15.585065+07:00",
    "createdBy": "",
    "modifiedAt": "2022-05-30T15:43:48.370898+07:00",
    "modifiedBy": "Linda TurLten"
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "success get contact regular detail",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```
| Label | Object | Info |
| --- | --- | --- |
| First Name | name | first word of name |
| Last Name | name | last word of name |
| Email | email | - |
| Phone Number | phone | - |
| Others | otherPhone | - |
| Gender | gender | - |
| Date of Birth | bod | format: YYYY-MM-DD |
| Job Title | jobTitle | - |
<br />

***



## Update Data Profile
Klik Save for update new data profile. <br />
Endpoint: `https://canary.bhinnekalocal.com/shark-backend/contact/regular/78389` <br />
Method: `PUT`  <br />
Payload:
```
{
  "firstName": "Linda",
  "lastName": "TurLten",
  "email": "sahabat_cimon_stg@yopmail.com",
  "phone": "081808696890",
  "otherPhone": "",
  "gender": "female",
  "jobTitle": "",
  "bod": "1993-04-11",
  "password": "!Shark123"
}
```
| Label | Object | Info |
| --- | --- | --- |
| First Name | firstName | *required |
| Last Name | lastName | *required |
| Email | email | *required |
| Phone Number | phone | *required |
| Others | otherPhone | optional |
| Gender | gender | *required|
| Date of Birth | bod | *required YYYY-MM-DD |
| Job Title | jobTitle | optional |
| Password | password | *required |
<br />

Response:
```
{
  "code": 200,
  "data": [],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "update contact successfully",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```