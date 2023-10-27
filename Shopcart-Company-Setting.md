# Company Information

### New Compony Information

<img width="1625" alt="Screen Shot 2022-05-25 at 1 47 23 PM" src="https://user-images.githubusercontent.com/97868998/170198507-b4e3459e-269b-42ca-adf7-3cd9a9a7d467.png">

**Request URL:**
` https://dev.bhinnekalocal.com/shark-backend/contact/company/`

**Method:** `POST`

**Payload:**
```
{
  "contactId": 65593,
  "legalEntityId": "PT_SWASTA",
  "name": "PT Bhinneka Mentari Dimensi",
  "numberEmployeeId": ">100"
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | contactId | number |
| Legal Entity | legalEntityId | String |
| Company Name | name | String |
| Number of Employee | numberEmployeeId | String |


***


### Detail Compony Information
**URL:**
https://dev.aronawa.com/account/company-detail-information

<img width="1487" alt="Screen Shot 2022-05-25 at 2 05 55 PM" src="https://user-images.githubusercontent.com/97868998/170201189-f3dad136-a047-46cd-bebc-6cfb3f9db500.png">


**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/company/{contactId}`

**Method:** `GET`

**Response:**
```
{
  "code": 200,
  "data": {
    "id": 38,
    "name": "PT Bhinneka Mentari Dimensi",
    "legalEntity": {
      "id": "PT_SWASTA",
      "name": "PT Swasta"
    },
    "employee": {
      "id": ">100",
      "name": ">100"
    }
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "OK",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```


***


### Edit Compony Information

**URL:** https://dev.aronawa.com/account/company-detail-information/edit

<img width="1448" alt="Screen Shot 2022-05-25 at 2 22 46 PM" src="https://user-images.githubusercontent.com/97868998/170204502-3246251b-46e0-4e45-8e11-ed6368588934.png">


**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/company/{contactId}`

**Method:** `PUT`

**Payload:**
```
{
  "legalEntityId": "PT_SWASTA",
  "name": "PT Bhinneka Mentari Dimensi",
  "numberEmployeeId": ">100"
}
```

| Label | Object | Type |
| --- | --- | --- |
| Legal Entity | legalEntityId | String |
| Company Name | name | String |
| Number of Employee | numberEmployeeId | String |

# Document

### New Document
**URL:**
https://dev.aronawa.com/account/company-document-information/add

**Preview UI:**
<img width="1436" alt="Screen Shot 2022-05-31 at 10 37 38 AM" src="https://user-images.githubusercontent.com/97868998/171088019-2032c010-0620-4f3e-8fb5-a6b6e1cc631e.png">

**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/document/`

**Method:** `POST`

**-- Type NPWP --**

<img width="1422" alt="Screen Shot 2022-05-31 at 10 40 00 AM" src="https://user-images.githubusercontent.com/97868998/171089544-f3fff2bd-2006-404f-a7d5-45a9e25501e0.png">

**Payload:**
```
{
  "userId": "65593",
  "type": "NPWP",
  "file": "data:image/png;base64, Test=",
  "npwpNumber": "236535364526525",
  "npwpName": "NPWP Test",
  "street": "Jalan Test"
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | userId | String |
| Document Type | type | String |
| Name | npwpName | String |
| Upload Document | file| String |
| Number | npwpNumber | String |
| Address | street | String |

**-- Type OTHERS --**

<img width="1454" alt="Screen Shot 2022-05-31 at 10 40 19 AM" src="https://user-images.githubusercontent.com/97868998/171089608-3dc67a7e-fc22-443a-8884-96096ff8477b.png">


**Payload:**
```
{
  "userId": "65593",
  "type": "OTHERS",
  "file": "data:image/png;base64, Test=",
  "documentTitle": "KTP",
  "documentDescription": "Kartu Tanda Penduduk"
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | userId | String |
| Document Type | type | String |
| Document Name | documentTitle | String |
| Description | documentDescription | String |
| Upload Document | file| String |

### Edit Document

**URL:**
https://dev.aronawa.com/account/company-document-information/{documentId}

**GET Detail Document Edit**

<img width="1422" alt="Screen Shot 2022-05-31 at 1 47 08 PM" src="https://user-images.githubusercontent.com/97868998/171109973-8dd55317-1116-4477-91a2-9e50965f52fa.png">

**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/document/{documentId}`

**Method:**
`GET`

**Response:**
```
{
  "code": 200,
  "data": {
    "userId": 65593,
    "type": "NPWP",
    "file": "https://bmd-upload.s3.ap-southeast-1.amazonaws.com/sk/development/2022/5/31/wPhUGuvFbX.jpg",
    "documentTitle": "",
    "documentDescription": "",
    "npwpNumber": "236535364526525",
    "npwpName": "NPWP Test",
    "street": "Jalan Test",
    "npwpAddress2": null,
    "siupNumber": "",
    "siupCompanyName": "",
    "siupType": "",
    "modifiedAt": "2022-05-31T13:46:44.961576+07:00",
    "createdAt": "2022-05-31T10:41:48.325253+07:00",
    "contactId": "65593",
    "createdBy": 65593,
    "modifiedBy": 65593,
    "id": 497,
    "isDelete": false
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "success get data document contact",
  "headerMessage": "",
  "errors": [],
  "success": true
}

```

**Save Edit Document**

**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/document/{documentId}`

**Method:**
`PUT`

**-- Type NPWP --**

**Payload:**
```
{
  "userId": "65593",
  "type": "NPWP",
  "file": "data:image/png;base64, Test=",
  "npwpNumber": "236535364526525",
  "npwpName": "NPWP Test 1",
  "street": "Jalan Test 1"
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | userId | String |
| Document Type | type | String |
| Name | npwpName | String |
| Upload Document | file| String |
| Number | npwpNumber | String |
| Address | street | String |

**-- Type OTHERS --**

**Payload:**
```
{
  "userId": "65593",
  "type": "OTHERS",
  "file": "data:image/png;base64, Test=",
  "documentTitle": "KTP 1",
  "documentDescription": "Kartu Tanda Penduduk 1"
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | userId | String |
| Document Type | type | String |
| Document Name | documentTitle | String |
| Description | documentDescription | String |
| Upload Document | file| String |

### Document Information

**URL:**
https://dev.aronawa.com/account/company-document-information

<img width="1455" alt="Screen Shot 2022-05-31 at 2 04 26 PM" src="https://user-images.githubusercontent.com/97868998/171112695-6894a693-7c1d-48c5-ada4-b6072498f1c7.png">


**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/document/?page=1&limit=2`

**Method:**
`GET`

**Payload:**
```
{
  page: 1,
  limit: 2,
}

```

**Response:**
```
{
  "code": 200,
  "data": [
    {
      "userId": 65593,
      "type": "OTHERS",
      "file": "https://s3-ap-southeast-1.amazonaws.com/static.bmdstatic.com/sk/development/2022/5/31/MQZzKLgFCM.png",
      "documentTitle": "KTP",
      "documentDescription": "Kartu Tanda Penduduk",
      "npwpNumber": "",
      "npwpName": "",
      "street": "",
      "npwpAddress2": null,
      "siupNumber": "",
      "siupCompanyName": "",
      "siupType": "",
      "modifiedAt": "2022-05-31T13:32:44.148817+07:00",
      "createdAt": "2022-05-31T10:50:38.047295+07:00",
      "contactId": "65593",
      "createdBy": 65593,
      "modifiedBy": 65593,
      "id": 498,
      "isDelete": false
    },
    {
      "userId": 65593,
      "type": "NPWP",
      "file": "https://bmd-upload.s3.ap-southeast-1.amazonaws.com/sk/development/2022/5/31/wPhUGuvFbX.jpg",
      "documentTitle": "",
      "documentDescription": "",
      "npwpNumber": "236535364526525",
      "npwpName": "NPWP Test 1",
      "street": "Jalan Test 1",
      "npwpAddress2": null,
      "siupNumber": "",
      "siupCompanyName": "",
      "siupType": "",
      "modifiedAt": "2022-05-31T13:54:16.902582+07:00",
      "createdAt": "2022-05-31T10:41:48.325253+07:00",
      "contactId": "65593",
      "createdBy": 65593,
      "modifiedBy": 65593,
      "id": 497,
      "isDelete": false
    }
  ],
  "meta": {
    "page": 1,
    "limit": 2,
    "totalPages": 1,
    "totalRecords": 2
  },
  "message": "success get data document contact",
  "headerMessage": "",
  "errors": [],
  "success": true
}

```

# Bank Account

### New Bank Account

**URL:**
https://dev.aronawa.com/account/company-bank-information/add

<img width="1440" alt="Screen Shot 2022-05-31 at 2 55 18 PM" src="https://user-images.githubusercontent.com/97868998/171122160-4e1b57ab-bb2f-4f08-a796-a5de799075fd.png">

**Request URL:** 
`https://dev.bhinnekalocal.com/shark-backend/contact/bank-account/`

**Method:** 
`POST`

**Payload:**
```
{
  "id": "",
  "contactId": 65593,
  "bankId": 2,
  "accountName": "fulan",
  "accountNumber": "999888777",
  "bankBranchName": "Mandiri",
  "isPrimary": true
}
```

| Label | Object | Type |
| --- | --- | --- |
| Bank Name | bankId | Number |
| Account Name | accountName | String |
| Account Number | accountNumber | String |
| Bank Branch Name | bankBranchName | String |
| Primary Bank Account | isPrimary | Boolean |

### Edit Bank Account

**URL:**
https://dev.aronawa.com/account/company-bank-information/{bankAccoundId}

<img width="1452" alt="Screen Shot 2022-05-31 at 3 08 31 PM" src="https://user-images.githubusercontent.com/97868998/171124690-5a6f6c50-e586-4cef-8513-3baf7e4d02a5.png">

**GET Detail Bank Account Edit**

**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/bank-account/{contactId}/{bankAccoutId}`

**Method:**
`GET`

**Response:**
```
{
  "code": 200,
  "data": {
    "id": "114",
    "bankName": {
      "id": 3,
      "name": "BANK BNI"
    },
    "accountName": "fulan",
    "accountNumber": "999888777",
    "bankBranchName": "BNI",
    "isPrimary": true
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "success get bank account",
  "headerMessage": "",
  "errors": [],
  "success": true
}

```

**Save Edit Bank Account**

**Request URL:** 
`https://dev.bhinnekalocal.com/shark-backend/contact/bank-account/{bankAccountId}`

**Method:** 
`PUT`

**Payload:**
```
{
  "id": "114",
  "contactId": 65593,
  "bankId": 3,
  "accountName": "fulan",
  "accountNumber": "999888777",
  "bankBranchName": "BNI",
  "isPrimary": true
}
```

| Label | Object | Type |
| --- | --- | --- |
| - | id | String |
| Bank Name | bankId | Number |
| Account Name | accountName | String |
| Account Number | accountNumber | String |
| Bank Branch Name | bankBranchName | String |
| Primary Bank Account | isPrimary | Boolean |

### Bank Account Information

**URL:**
https://dev.aronawa.com/account/company-bank-information

<img width="1473" alt="Screen Shot 2022-05-31 at 3 28 02 PM" src="https://user-images.githubusercontent.com/97868998/171130717-8c95fa93-25eb-42df-b4e6-1ac9f527216c.png">


**Request URL:**
`https://dev.bhinnekalocal.com/shark-backend/contact/bank-account/{contactId}`

**Method:**
`GET`

**Response:**
```
{
  "code": 200,
  "data": [
    {
      "id": 114,
      "bankName": {
        "id": 3,
        "name": "BANK BNI"
      },
      "accountName": "fulan",
      "accountNumber": "999888777",
      "bankBranchName": "BNI",
      "isPrimary": true
    },
    {
      "id": 115,
      "bankName": {
        "id": 2,
        "name": "BANK MANDIRI"
      },
      "accountName": "fulan 1",
      "accountNumber": "666777888",
      "bankBranchName": "Mandiri",
      "isPrimary": false
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Success",
  "headerMessage": "",
  "errors": [],
  "success": true
}

```
