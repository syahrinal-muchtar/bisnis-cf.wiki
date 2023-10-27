# Page Sturgeon Account

URL: **`https://{{sturgeon-account}}/login?returnUrl=https://{{shark-cf}}/ `**

<img width="578" alt="Screen Shot 2022-03-17 at 9 15 33 AM" src="https://user-images.githubusercontent.com/97016473/158723390-81adf1d1-33f3-4f77-b423-48f79f1bc2ea.png">

* Process login dilakukan melalui service sso `sturgeon-account`, jika ingin menjalankan via local melalui repo `frontend-lerna/packages/sturgeon-account`
* Callback dari process login mengarah ke shark-cf url: `https://{{shark-cf}}/accountAuth?authToken={{token}}&returnUrl=https://{{shark-cf}}/`
* Saat process callback, shark-cf melakukan verify token melalui url: `http://{{shark-be}}/auth/verify-token` untuk mengambil response `data.token`(profile) dan `data.tokenb`(token sturgeon) yang kemudian digenerate ke dalam cookies `__bmdbsnath` dan `__bmdbsnpfl`
* Setelah login berhasil, maka akan redirect ke param `returnUrl + /account/dashboard/`

# Popup Auth Widget

Source Package: `yarn add --dev @bhinneka/auth-widget --registry=http://verdaccio.bhinnekalocal.com`

![Screen Shot 2022-03-30 at 4 08 19 PM](https://user-images.githubusercontent.com/97016473/160795347-9582728c-4da8-4c78-b810-4466e2ad1503.png)
* Process login dilakukan melalui widget auth popup dengan mengclick tombol `login`
* Jika berhasil maka token sturgeon akan digenerate ke dalam cookies `__strgcorp`
* Jika cookies sturgeon sudah terbentuk maka akan di redirect ke shark-cf url: `https://{{shark-cf}}/accountAuth?authToken={{token}}&returnUrl=https://{{shark-cf}}/`
* Saat process callback, shark-cf melakukan verify token melalui url: `http://{{shark-be}}/auth/verify-token` untuk mengambil response `data.token`(profile) dan `data.tokenb`(token sturgeon) yang kemudian digenerate ke dalam cookies `__bmdbsnath` dan `__bmdbsnpfl`
* Setelah login berhasil, maka akan redirect ke param `returnUrl` yang ditentukan oleh component widgetauth sesuai kebutuhan
