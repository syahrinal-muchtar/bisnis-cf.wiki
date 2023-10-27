# Pengaturan Perusahaan Induk: Detail Perusahaan
Login Eproc, pilih Menu di sebelah kiri Pengaturan Perusahaan Induk
![Screen Shot 2022-03-31 at 3 12 00 PM](https://user-images.githubusercontent.com/97016473/161011822-72e7d809-be75-47ee-92b9-b0ff09a0ac5d.png)
URL: `https://{{baseUrl}}/account/setting`

**Upload Logo**
Self Endpoint: `{{baseUrl}}/account/setting/uploadImg` -> `getenv('SHARK_API_URL').'/upload/image'`

**Jenis Badan Usaha**
Endpoint: `getenv('SHARK_API_URL').'/master/legal-entities`

**Jumlah Karyawan**
Endpoint: `getenv('SHARK_API_URL').'/master/number-employees`

**Click Button Save**
Self Endpoint: `{{baseUrl}}/account/setting/updateProfile` -> `getenv('SHARK_API_URL').'/account/:id`

# Pengaturan Perusahaan Induk: Department
Get Account
/account/:id

# Pengaturan Anak Perusahaan
Login Eproc, pilih Menu di sebelah kiri Pengaturan Anak Perusahaan