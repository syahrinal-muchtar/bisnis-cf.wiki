Login Shopcart di development dan terdapat beberapa Menu di sebelah kiri.

<img width="287" alt="image" src="https://user-images.githubusercontent.com/17718215/157821165-4852522d-c7d3-40d0-b353-29de47eb9323.png">


# Dashboard
URL: https://dev-shark-cf.bhinneka.com/account/dashboard
<img width="1585" alt="image" src="https://user-images.githubusercontent.com/17718215/157820613-b51969c2-bf4e-4d08-953a-c6617cc9acdb.png">

Payload: `https://dev.bhinnekalocal.com/shark-backend/dashboard` <br />
Response 
```
{
  "code": 200,
  "data": {
    "name": "Linda Cimon Cikossss",
    "email": "amelinda.soraya@bhinneka.com",
    "phone": "0923131",
    "otherPhone": "01234",
    "bod": "1993-03-05",
    "gender": "female",
    "jobTitle": "admin",
    "address": [
      {
        "name": "Kantornya",
        "phone": "0829121",
        "street": "mitra 10",
        "province": "DI Yogyakarta",
        "city": "Bantul",
        "district": "Bambang Lipuro",
        "subDistrict": "Sidomulyo",
        "postalCode": "55764",
        "type": "billing"
      },
      {
        "name": "Rumah",
        "phone": "089601253336",
        "street": "jl. mana aja",
        "province": "DKI Jakarta",
        "city": "Jakarta Barat",
        "district": "Grogol Petamburan",
        "subDistrict": "Grogol",
        "postalCode": "11450",
        "type": "shipping"
      }
    ]
  },
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Get Dashboard Contact",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```

* Section Profile <br/>
Ketika klik **Change** maka URL mengarah ke https://dev-shark-cf.bhinneka.com/account/myaccount (form account profile). <br />

| Label | Object | Info |
| --- | --- | --- |
| Full Name | name | - |
| Email | email | - |
| Phone Number | phone | diawali dengan `+62` remove angka 0 di awal number |
| Other | otherPhone | diawali dengan `+62` remove angka 0 di awal number |
| Gender | gender | - |
| Date of Birth | bod | format: 08 March 1993 |
| Job Title | jobTitle | - |
<br />

* Section Shipping / Billing Address <br />
Ketika klik **See List** maka URL mengarah ke https://dev-shark-cf.bhinneka.com/account/billing-shipping-list (list address). <br />

| Label | dalam Object address | Info |
| --- | --- | --- |
| Billing/ Shipping | type | - |
| Nama Alamat | name | - |
| No Telepon | phone | diawali dengan `+62` remove angka 0 di awal number |
| Alamat | street, province, city, district, subDistrict, postalCode | tanpa ada koma |

# Riwayat Transaksi
Silakan cek dokumentasi berikut https://github.com/Bhinneka/bisnis-cf/wiki/Shopcart-Riwayat-Transaksi

# Penagihan & Pengiriman
Silakan cek dokumentasi berikut https://github.com/Bhinneka/bisnis-cf/wiki/Shopcart-Penagihan-&-Pengiriman#list

# Profile
Silakan cek dokumentasi berikut https://github.com/Bhinneka/bisnis-cf/wiki/Shopcart-Profile

# Company Setting
Silahkan cek dokumentasi berikut https://github.com/Bhinneka/bisnis-cf/wiki/Shopcart-Company-Setting

# Ubah Password
Silahkan cek dokumentasi berikut https://github.com/Bhinneka/bisnis-cf/wiki/Shopcart-Ubah-Password

