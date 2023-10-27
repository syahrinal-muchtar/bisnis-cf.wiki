Link page : https://canary.aronawa.com/account/transaction-list

## Get Data Status

<img width="1111" alt="Screen Shot 2022-09-09 at 14 44 16" src="https://user-images.githubusercontent.com/17718215/189299001-35676092-3f88-4734-bfd7-82fc9a23acce.png">

Endpoint: `https://canary.bhinnekalocal.com/shark-backend/master/transaction-status` <br />
Method: `GET` <br />
Response:
```
{
  "code": 200,
  "data": [
    {
      "orderType": "order",
      "type": "paymentStatus",
      "status": "UNPAID",
      "description": "Menunggu Pembayaran"
    },
    {
      "orderType": "order",
      "type": "paymentStatus",
      "status": "EXPIRED",
      "description": "Pesanan Expired"
    },
    {
      "orderType": "order",
      "type": "orderStatus",
      "status": "PROCESSING",
      "description": "Pesanan Diproses"
    },
    {
      "orderType": "order",
      "type": "orderStatus",
      "status": "SHIPPED",
      "description": "Pesanan Dikirim"
    },
    {
      "orderType": "order",
      "type": "orderStatus",
      "status": "DELIVERED",
      "description": "Pesanan Terkirim"
    },
    {
      "orderType": "order",
      "type": "orderStatus",
      "status": "COMPLETED",
      "description": "Pesanan Selesai"
    },
    {
      "orderType": "quotation",
      "type": "quotationStatus",
      "status": "SEND",
      "description": "Quotation Dikirim"
    },
    {
      "orderType": "quotation",
      "type": "quotationStatus",
      "status": "EXPIRED",
      "description": "Quotation Expired"
    }
  ],
  "meta": {
    "page": 0,
    "limit": 0,
    "totalPages": 0,
    "totalRecords": 0
  },
  "message": "Master transaction status",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```
***

## Get Data Transaction List

![screencapture-canary-aronawa-account-transaction-list-2022-09-09-14_49_23](https://user-images.githubusercontent.com/17718215/189299784-cac5ed4b-b9b9-43c0-94df-7a10809a6f0d.png)

Endpoint: `https://canary.bhinnekalocal.com/shark-backend/order/cf/?page=1&limit=6&sortBy=modified_at&sort=desc` <br />
Method: `GET`  <br />
Response:
```
{
  "code": 200,
  "data": [
    {
      "orderId": "OD220829152700LLG",
      "soNumber": "MO007220845478563",
      "type": "ORDER",
      "userId": "78389",
      "sessionId": null,
      "name": "Linda TurLten",
      "email": "sahabat_cimon_stg@yopmail.com",
      "phoneNumber": "081808696890",
      "cart": [
        {
          "id": 25694,
          "fee": 525,
          "qty": 1,
          "tax": 17500,
          "vat": 525,
          "cogs": 63636,
          "name": "Buku Zodiak Aries",
          "seri": "Aries",
          "pph23": 13,
          "price": 17500,
          "skuNo": "0004557255",
          "images": "https://static.bmdstatic.com/gk/staging/9956ec8fd3e74e2ed23833c5991fe97c.jpeg",
          "subTotal": 17500,
          "brandName": "",
          "sellPrice": 140000,
          "variantId": "EBodm6q",
          "categoryId": "nYxxKY7",
          "durationPO": 3,
          "merchantId": "MCH201023170119",
          "description": "<p>buku ini bagus</p>\n<p>harus dibeli</p>\n<p>bisa menambah wawasan</p>\n<p>bisa menjadi professor</p>\n<p>murah harganya</p>\n<p>kualitas bagus</p>",
          "normalPrice": 70000,
          "skuMerchant": "",
          "isIncludeTax": true,
          "merchantName": "Arisates rename",
          "merchantType": "MANAGE",
          "specialPrice": 35000,
          "feePercentage": 3,
          "shippingWidth": 2,
          "vatPercentage": 100,
          "shippingHeight": 2,
          "shippingLength": 2,
          "shippingWeight": 1,
          "wholesalePrice": 0,
          "freeProductList": [],
          "discountPercentage": 75,
          "specialPriceIsActive": true,
          "subTotalTax": 17500
        }
      ],
      "status": "REJECT_BY_MERCHANT",
      "paymentStatus": "PAID",
      "transactionStatus": {
        "orderType": "order",
        "type": "orderStatus",
        "status": "REJECT_BY_MERCHANT"
      },
      "shippingFee": 9000,
      "subTotalTax": 17500,
      "subtotal": 17500,
      "grandTotal": 45000,
      "createdAt": "2022-08-29T15:27:01.390559+07:00",
      "modifiedAt": "2022-08-29T15:27:01.390583+07:00",
      "expiredDate": "2022-09-19T23:59:59.390019+07:00",
      "extDocNo": null,
      "isReorder": false
    },
    {
      "orderId": "QT220829151353OIV",
      "soNumber": null,
      "type": "QUOTATION",
      "userId": "78389",
      "sessionId": null,
      "name": "Linda TurLten",
      "email": "sahabat_cimon_stg@yopmail.com",
      "phoneNumber": "081808696890",
      "cart": [
        {
          "id": 25694,
          "fee": 525,
          "qty": 1,
          "tax": 17500,
          "vat": 525,
          "cogs": 63636,
          "name": "Buku Zodiak Aries",
          "seri": "Aries",
          "pph23": 13,
          "price": 17500,
          "skuNo": "0004557255",
          "images": "https://static.bmdstatic.com/gk/staging/9956ec8fd3e74e2ed23833c5991fe97c.jpeg",
          "subTotal": 17500,
          "brandName": "",
          "sellPrice": 140000,
          "variantId": "EBodm6q",
          "categoryId": "nYxxKY7",
          "durationPO": 3,
          "merchantId": "MCH201023170119",
          "description": "<p>buku ini bagus</p>\n<p>harus dibeli</p>\n<p>bisa menambah wawasan</p>\n<p>bisa menjadi professor</p>\n<p>murah harganya</p>\n<p>kualitas bagus</p>",
          "normalPrice": 70000,
          "skuMerchant": "",
          "isIncludeTax": true,
          "merchantName": "Arisates rename",
          "merchantType": "MANAGE",
          "specialPrice": 35000,
          "feePercentage": 3,
          "shippingWidth": 2,
          "vatPercentage": 100,
          "shippingHeight": 2,
          "shippingLength": 2,
          "shippingWeight": 1,
          "wholesalePrice": 0,
          "freeProductList": [],
          "discountPercentage": 75,
          "specialPriceIsActive": true,
          "subTotalTax": 17500
        }
      ],
      "status": null,
      "paymentStatus": "UNPAID",
      "transactionStatus": {
        "orderType": "quotation",
        "type": "quotationStatus",
        "status": "SEND",
        "description": "Quotation Dikirim"
      },
      "shippingFee": 9000,
      "subTotalTax": 17500,
      "subtotal": 17500,
      "grandTotal": 44000,
      "createdAt": "2022-08-29T15:13:53.617558+07:00",
      "modifiedAt": "2022-08-29T15:13:53.617580+07:00",
      "expiredDate": "2022-09-19T23:59:59.617035+07:00",
      "extDocNo": null,
      "isReorder": false
    },
  ],
  "meta": {
    "page": 1,
    "limit": 6,
    "totalPages": 4,
    "totalRecords": 24
  },
  "message": "Get order list",
  "headerMessage": "",
  "errors": [],
  "success": true
}
```


Label | Object | Info
-- | -- | --
Pesanan nomor | orderId | -
Status | transactionStatus.status | desc label transactionStatus.description
Date | createdAt | -
Total Belanja |  grandTotal | -
img product | images | obj data.cart
name product | name | obj data.cart
qty | qty | obj data.cart
price | specialPrice | obj data.cart
produk lainnya | data.cart | banyaknya data di dlm obj cart



Button Reorder muncul ketika flag `isReorder` true (kondisi order expired). <br />
Button `Selesaikan Order` -> jika transactionStatus.status nya `SEND`. <br />
Default button Lihat transaksi.
