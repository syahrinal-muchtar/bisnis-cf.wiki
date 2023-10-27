# List
URL: https://dev-shark-cf.bhinneka.com/account/billing-shipping-list
<img width="1405" alt="image" src="https://user-images.githubusercontent.com/17718215/158293155-125d9fb7-6c61-474f-ac07-3b79040c2d11.png">

Payload: `https://dev.bhinnekalocal.com/shark-backend/contact/address?page=1&limit=5` <br/>
Method: `GET` <br />
Response: 
```
{
  "code": 200,
  "data": [
    {
      "id": 128,
      "contactId": 62381,
      "picName": "Linda Turlten",
      "phone": "089601253336",
      "name": "Rumah",
      "street": "jl. mana aja",
      "provinceId": "0103",
      "provinceName": "DKI Jakarta",
      "cityId": "010301",
      "cityName": "Jakarta Barat",
      "districtId": "01030102",
      "districtName": "Grogol Petamburan",
      "subDistrictId": "0103010201",
      "subDistrictName": "Grogol",
      "isBilling": false,
      "isShipping": true,
      "postalCode": "11450",
      "isDelete": false,
      "createdBy": null,
      "modifiedBy": 62381
    },
    {
      "id": 131,
      "contactId": 62381,
      "picName": "Lia",
      "phone": "0829121",
      "name": "Kantornya",
      "street": "mitra 10",
      "provinceId": "0102",
      "provinceName": "DI Yogyakarta",
      "cityId": "010201",
      "cityName": "Bantul",
      "districtId": "01020101",
      "districtName": "Bambang Lipuro",
      "subDistrictId": "0102010102",
      "subDistrictName": "Sidomulyo",
      "isBilling": true,
      "isShipping": false,
      "postalCode": "55764",
      "isDelete": false,
      "createdBy": null,
      "modifiedBy": 62381
    },
    {
      "id": 1717,
      "contactId": 62381,
      "picName": "Sally",
      "phone": "089601253336",
      "name": "Rumah Sally",
      "street": "Tesla",
      "provinceId": "0203",
      "provinceName": "Jambi",
      "cityId": "020310",
      "cityName": "Tanjung Jabung Timur",
      "districtId": "02031006",
      "districtName": "Muara Sabak Barat",
      "subDistrictId": "0203100606",
      "subDistrictName": "Talang Babat",
      "isBilling": false,
      "isShipping": false,
      "postalCode": "36761",
      "isDelete": false,
      "createdBy": 62381,
      "modifiedBy": 62381
    },
    {
      "id": 1718,
      "contactId": 62381,
      "picName": "Phoebe",
      "phone": "089601253336",
      "name": "Rumah Sally 2",
      "street": "Tesla",
      "provinceId": "0104",
      "provinceName": "Jawa Barat",
      "cityId": "010410",
      "cityName": "Depok",
      "districtId": "01041007",
      "districtName": "Limo",
      "subDistrictId": "0104100701",
      "subDistrictName": "Grogol",
      "isBilling": false,
      "isShipping": false,
      "postalCode": "16512",
      "isDelete": false,
      "createdBy": 62381,
      "modifiedBy": 62381
    },
    {
      "id": 1952,
      "contactId": 62381,
      "picName": "Linda",
      "phone": "09772292",
      "name": "Home",
      "street": "hahahahihihi",
      "provinceId": "0101",
      "provinceName": "Banten",
      "cityId": "010102",
      "cityName": "Lebak",
      "districtId": "01010226",
      "districtName": "Bayah",
      "subDistrictId": "0101022601",
      "subDistrictName": "Bayah Barat",
      "isBilling": false,
      "isShipping": false,
      "postalCode": "42393",
      "isDelete": false,
      "createdBy": 62381,
      "modifiedBy": 62381
    }
  ],
  "meta": {
    "page": 1,
    "limit": 5,
    "totalPages": 3,
    "totalRecords": 15
  },
  "message": "Get Address list",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```
* Ketika klik button **Tambah Alamat** mengarah ke: https://dev-shark-cf.bhinneka.com/account/billing-shipping
* Klik Ubah, maka redirect ke form edit per addressID
* Flag shipping/ billing address:
Baca dari object `isBilling`, `isShipping` untuk menentukan flag address. <br />
Jika `isBilling": true,` maka yg tampil label **Alamat Penagihan**. <br />
Jika `isShipping": true,` maka yg tampil label **Alamat Pengiriman**. <br />
<img width="513" alt="image" src="https://user-images.githubusercontent.com/17718215/158297810-ff12bf7e-7e44-4715-9416-30f9bfb61c5e.png"><br />
Jika `isBilling": true, isShipping": true,` maka yg tampil label **Alamat Penagihan** dan **Alamat Pengiriman**. <br />
<img width="1121" alt="image" src="https://user-images.githubusercontent.com/17718215/158298912-83df1a23-211b-4249-a63e-d7a017bac8af.png"><br />

| Label | Object | Info |
| --- | --- | --- |
| Nama Alamat | name | - |
| Billing | isBilling | Jika `isBilling": true,` maka yg tampil label **Alamat Penagihan** |
| Shipping | isShipping | Jika `isShipping": true,` maka yg tampil label **Alamat Pengiriman**. <br /> |
| Nama | picName |
| No Telepon | phone | diawali dengan `+62` remove angka 0 di awal number |
| Alamat | street, provinceName, cityName, districtName, subDistrictName, postalCode | tanpa ada koma |
<br />

Klik button <img width="41" alt="image" src="https://user-images.githubusercontent.com/17718215/158303807-5773bcbc-6fef-42c8-bcdf-62d461d57731.png"> maka muncul 4 piihan sebagai berikut:
<img width="1130" alt="Screen Shot 2022-03-15 at 09 25 18" src="https://user-images.githubusercontent.com/17718215/158303931-a7cc1e56-ea3a-466c-812a-0c18d5bcbf0d.png"> <br />
* **Set Alamat Pengiriman** <br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/contact/address/128/set-status` <br />
Method: `PUT` <br />
Body: 
`{
  "isShipping": true,
  "isBilling": false
}`

* **Set Alamat Penagihan** <br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/contact/address/131/set-status` <br />
Method: `PUT` <br />
Body: 
`{
  "isShipping": false,
  "isBilling": true
}`

* **Set Alamat Pengiriman & Penagihan** <br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/contact/address/1717/set-status` <br />
Method: `PUT` <br />
Body: 
`{
  "isShipping": true,
  "isBilling": true
}`

* **Delete** <br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/contact/address/2233` <br />
Method: `DELETE` <br />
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
  "message": "Success delete address",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

# Form
Endpoint select Provinsi, Kota, Kecamatan, Kelurahan, dan Kode Pos bisa dilihat di dokumentasi [Select Location](https://github.com/Bhinneka/bisnis-cf/wiki/Select-Location). <br />

### ADD
Tambah Alamat
Link: https://dev-shark-cf.bhinneka.com/account/billing-shipping
<img width="1551" alt="image" src="https://user-images.githubusercontent.com/17718215/158757480-eeb239a0-458d-4817-9a26-302b47e6f5fa.png">

Endpoint : `https://dev.bhinnekalocal.com/shark-backend/contact/address` <br />
Method: `POST` <br />
Body: 
```
{
  "picName": "Linda",
  "phone": "0987654567890",
  "name": "rumah",
  "street": "gading serpong",
  "provinceId": "0101",
  "provinceName": "Banten",
  "cityId": "010106",
  "cityName": "Tangerang Selatan",
  "districtId": "01010605",
  "districtName": "Serpong",
  "subDistrictId": "0101060509",
  "subDistrictName": "Serpong",
  "postalCode": "15311"
}
```
<br />

| Label | Object | Type | Info |
| --- | --- | --- | --- |
| Nama PIC | picName | string | max. 255 char |
| Telepon/Ponsel | phone | number | max. 15 char |
| Label Alamat | name | string | max. 255 char |
| Alamat | street | string | max. 255 char |
| Provinsi | provinceId | number | - |
| | provinceName | string | - |
| Kota/Kabupaten | cityId | number | - |
| | cityName | string | - |
| Kecamatan | districtId | number | - |
| | districtName | string | - |
| Kelurahan | subDistrictId | number | - |
| | subDistrictName | string | - |
| Kode Pos | postalCode | number | - | 
<br />



### EDIT
<img width="1680" alt="image" src="https://user-images.githubusercontent.com/17718215/170954761-381d6007-4bad-4a8f-b06a-4db4d4a4fc34.png"> <br />
Get data to fill the form. <br />
Endpoint : `https://canary.bhinnekalocal.com/shark-backend/contact/address/653` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": {
    "id": 653,
    "contactId": 78389,
    "picName": "Linda",
    "phone": "081808696890",
    "name": "linda",
    "street": "alamat dimana",
    "provinceId": "0103",
    "provinceName": "DKI Jakarta",
    "cityId": "010302",
    "cityName": "Jakarta Pusat",
    "districtId": "01030206",
    "districtName": "Sawah Besar",
    "subDistrictId": "0103020605",
    "subDistrictName": "Pasar Baru",
    "isBilling": true,
    "isShipping": false,
    "postalCode": "10710",
    "isDelete": false,
    "createdBy": null,
    "modifiedBy": 78389
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Get Address Detail",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

Then when klik simpan, send update data. <br />
Endpoint : `https://canary.bhinnekalocal.com/shark-backend/contact/address/653` <br />
Method: `PUT` <br />
Body: 
```
{
  "picName": "Linda",
  "phone": "081808696890",
  "name": "linda lin",
  "street": "alamat dimana aja",
  "provinceId": "0103",
  "provinceName": "DKI Jakarta",
  "cityId": "010302",
  "cityName": "Jakarta Pusat",
  "districtId": "01030206",
  "districtName": "Sawah Besar",
  "subDistrictId": "0103020605",
  "subDistrictName": "Pasar Baru",
  "postalCode": "10710"
}
```