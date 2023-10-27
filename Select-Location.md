# Provinsi
<img width="634" alt="image" src="https://user-images.githubusercontent.com/17718215/158762248-ecb3e299-0681-4acc-aae0-6da026c34583.png"><br />
Endpoint:`https://dev.bhinnekalocal.com/shark-backend/master/provinces` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": [
    {
      "id": "0101",
      "name": "Banten",
      "phoneCode": null
    },
    {
      "id": "0102",
      "name": "DI Yogyakarta",
      "phoneCode": null
    },
    {
      "id": "0103",
      "name": "DKI Jakarta",
      "phoneCode": null
    },
    {
      "id": "0104",
      "name": "Jawa Barat",
      "phoneCode": null
    },
    {
      "id": "0105",
      "name": "Jawa Tengah",
      "phoneCode": null
    },
    {
      "id": "0106",
      "name": "Jawa Timur",
      "phoneCode": null
    },
    {
      "id": "0201",
      "name": "Bangka Belitung",
      "phoneCode": null
    },
    {
      "id": "0202",
      "name": "Bengkulu",
      "phoneCode": null
    },
    {
      "id": "0203",
      "name": "Jambi",
      "phoneCode": null
    },
    {
      "id": "0204",
      "name": "Kepulauan Riau",
      "phoneCode": null
    },
    {
      "id": "0205",
      "name": "Lampung",
      "phoneCode": null
    },
    {
      "id": "0206",
      "name": "Nanggroe Aceh Darussalam (NAD)",
      "phoneCode": null
    },
    {
      "id": "0207",
      "name": "Riau",
      "phoneCode": null
    },
    {
      "id": "0208",
      "name": "Sumatera Barat",
      "phoneCode": null
    },
    {
      "id": "0209",
      "name": "Sumatera Selatan",
      "phoneCode": null
    },
    {
      "id": "0210",
      "name": "Sumatera Utara",
      "phoneCode": null
    },
    {
      "id": "0301",
      "name": "Kalimantan Barat",
      "phoneCode": null
    },
    {
      "id": "0302",
      "name": "Kalimantan Selatan",
      "phoneCode": null
    },
    {
      "id": "0303",
      "name": "Kalimantan Tengah",
      "phoneCode": null
    },
    {
      "id": "0304",
      "name": "Kalimantan Timur",
      "phoneCode": null
    },
    {
      "id": "0305",
      "name": "Kalimantan Utara",
      "phoneCode": null
    },
    {
      "id": "0401",
      "name": "Gorontalo",
      "phoneCode": null
    },
    {
      "id": "0402",
      "name": "Sulawesi Barat",
      "phoneCode": null
    },
    {
      "id": "0403",
      "name": "Sulawesi Selatan",
      "phoneCode": null
    },
    {
      "id": "0404",
      "name": "Sulawesi Tengah",
      "phoneCode": null
    },
    {
      "id": "0405",
      "name": "Sulawesi Tenggara",
      "phoneCode": null
    },
    {
      "id": "0406",
      "name": "Sulawesi Utara",
      "phoneCode": null
    },
    {
      "id": "0501",
      "name": "Papua",
      "phoneCode": null
    },
    {
      "id": "0502",
      "name": "Papua Barat",
      "phoneCode": null
    },
    {
      "id": "0601",
      "name": "Bali",
      "phoneCode": null
    },
    {
      "id": "0602",
      "name": "Maluku",
      "phoneCode": null
    },
    {
      "id": "0603",
      "name": "Maluku Utara",
      "phoneCode": null
    },
    {
      "id": "0604",
      "name": "Nusa Tenggara Barat (NTB)",
      "phoneCode": null
    },
    {
      "id": "0605",
      "name": "Nusa Tenggara Timur (NTT)",
      "phoneCode": null
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Province was Existed",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```
<br />

# Kota/ Kabupaten
<img width="662" alt="image" src="https://user-images.githubusercontent.com/17718215/158762515-a3f2a3df-f419-4d0a-939e-cc4606ebfeb3.png"><br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/master/cities/0101` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": [
    {
      "provinceId": "0101",
      "id": "010101",
      "name": "Cilegon"
    },
    {
      "provinceId": "0101",
      "id": "010102",
      "name": "Lebak"
    },
    {
      "provinceId": "0101",
      "id": "010103",
      "name": "Pandeglang"
    },
    {
      "provinceId": "0101",
      "id": "010104",
      "name": "Serang"
    },
    {
      "provinceId": "0101",
      "id": "010105",
      "name": "Tangerang"
    },
    {
      "provinceId": "0101",
      "id": "010106",
      "name": "Tangerang Selatan"
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "City was Existed",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

# Kecamatan
<img width="638" alt="image" src="https://user-images.githubusercontent.com/17718215/158769376-60e8e04a-16ab-416d-8e13-6e7ba44ce22b.png"><br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/master/districts/010101` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": [
    {
      "cityId": "010101",
      "id": "01010101",
      "name": "Cibeber"
    },
    {
      "cityId": "010101",
      "id": "01010102",
      "name": "Cilegon"
    },
    {
      "cityId": "010101",
      "id": "01010103",
      "name": "Citangkil"
    },
    {
      "cityId": "010101",
      "id": "01010104",
      "name": "Ciwandan"
    },
    {
      "cityId": "010101",
      "id": "01010105",
      "name": "Gerogol"
    },
    {
      "cityId": "010101",
      "id": "01010106",
      "name": "Jombang"
    },
    {
      "cityId": "010101",
      "id": "01010107",
      "name": "Pulomerak"
    },
    {
      "cityId": "010101",
      "id": "01010108",
      "name": "Purwakarta"
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Districts was Existed",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

# Kelurahan
<img width="666" alt="image" src="https://user-images.githubusercontent.com/17718215/158769278-fbcf5f52-6504-4c8e-8aed-46e1a0002287.png"><br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/master/sub-districts/01010101` <br />
Method: `GET` <br />
Response: 
```
{
  "code": 200,
  "data": [
    {
      "districtId": "01010101",
      "id": "0101010101",
      "name": "Bulakan"
    },
    {
      "districtId": "01010101",
      "id": "0101010102",
      "name": "Cibeber"
    },
    {
      "districtId": "01010101",
      "id": "0101010103",
      "name": "Cikerai"
    },
    {
      "districtId": "01010101",
      "id": "0101010104",
      "name": "Kalitimbang"
    },
    {
      "districtId": "01010101",
      "id": "0101010105",
      "name": "Karangasem"
    },
    {
      "districtId": "01010101",
      "id": "0101010106",
      "name": "Kedaleman"
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Sub Districts was Existed",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

# Kode Pos
<img width="664" alt="image" src="https://user-images.githubusercontent.com/17718215/158769185-894638e6-81aa-487b-89ef-816bfc92f3e6.png"><br />
Endpoint: `https://dev.bhinnekalocal.com/shark-backend/master/zipcodes/0101010101` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": {
    "provinceId": "0101",
    "provinceName": "Banten",
    "cityId": "010101",
    "cityName": "Cilegon",
    "districtId": "01010101",
    "districtName": "Cibeber",
    "subdistrictId": "0101010101",
    "subdistrictName": "Bulakan",
    "zipId": "7327",
    "zipCode": "42426"
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Zip Codes was Existed",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```