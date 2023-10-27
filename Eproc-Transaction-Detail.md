_Based on aronawa V.7.9.0_

Steps in transaction:
1. Draft
2. Quotation
3. Approval
4. Checkout
5. Order Process
6. Order Completed

URL Path for step Cart & Draft
`account/transaction/{optyId}`

URL for step Quotation - Order Completed
`account/transaction/{optyId}?quotationId={quotationId}`

## Cart

Cart is a step before user doing _Ask Quotation_ 

<img width="700" alt="image" src="https://user-images.githubusercontent.com/33303153/187878639-e60474d1-f481-4f85-b15e-ef0445b9d29b.png">

### GET - Detail opty
> {{host}}/shark-backend/opty/cf/{optyId}/

### GET - Validate Opty
> {{host}}/shark-backend/opty/validate/{optyID}

### GET - Address List
> {{host}}/shark-backend/account/B2BACC00000000050488/address/?type=

### POST - Find Shipping Cost
> {{host}}/shark-backend/shipping/find-shipping-cost/
<details>
<summary>Payload</summary>

```
{
  "data": [
    {
      "merchantId": "1",
      "fromZipcode": 14350,
      "toZipcode": 16436,
      "products": [
        {
          "sku": "3315445645",
          "qty": 1,
          "weight": 1,
          "width": 0,
          "length": 0,
          "height": 0,
          "price": 34234
        },
        {
          "sku": "3315446421",
          "qty": 1,
          "weight": 1,
          "width": 0,
          "length": 0,
          "height": 0,
          "price": 34234
        }
      ]
    }
  ]
}
```

</details>

### PUT - Update Item (qty)
> {{host}}/shark-backend/opty/O220100317/update-item
<details>
<summary>Payload</summary>

```
{
  "skuNo": "3315445645",
  "qty": 2,
  "isQuotation": false,
  "quotationId": 101123
}
```

</details>

### DELETE - Delete Item
> {{host}}/shark-backend/opty/delete-item/{optyID}/{merchantID}/{itemID}

### DELETE - Delete Cart
> {{host}}/shark-backend/opty/{optyID}/

### PUT - Update Opportunity
> {{host}}/shark-backend/opty/{optyID}/
<details>
<summary>Payload</summary>

```
{
  "accountId": "B2BACC00000000050488",
  "parentId": null,
  "contactId": 78617,
  "optyName": "Order BANTEX Puchless Binder A4 [3301 01] - Blue",
  "extDocNo": "",
  "closingDate": "2022-10-01",
  "departmentId": 1962,
  "paymentMethodName": "Cash IDR",
  "note": "",
  "description": "",
  "showTax": true,
  "isQuickBuy": false,
  "shipmentBatches": [
    {
      "id": 101123,
      "addressId": 54893,
      "phoneId": 146537,
      "expeditionId": "EXP19",
      "expeditionCode": "JNE",
      "shippingMethodId": "EXP1901",
      "shippingMethodName": "JNE-REG",
      "shippingCost": 18000,
      "shippingNotes": "",
      "merchantId": "1",
      "merchantType": "MANAGE",
      "merchantName": "BHINNEKA",
      "items": [
        {
          "id": 148917,
          "fullName": "BANTEX Puchless Binder A4 [3301 01] - Blue",
          "freeProductList": [],
          "brandName": "",
          "categoryId": "3ENJrEM",
          "description": "<div><li>Binder PVC dengan mekanik lever clip model klem untuk kertas tanpa lubang</li><li>dengan kapasitas setebal 100 lembar</li></div>",
          "image": "https://static.bmdstatic.com/pk/product/thumbnail/BANTEX-Puchless-Binder-A4-3301-01-Blue-3315445645-2017222115116.jpg",
          "merchantId": "1",
          "merchantName": "Testing Live Bhinneka.Com",
          "merchantType": "MANAGE",
          "notes": "",
          "normalPrice": 21500,
          "price": 38000,
          "priceAfterTax": 38000,
          "wholesalePriceBeforeTax": 0,
          "vpl": 23865,
          "vplAfterTax": 23865,
          "cogs": 23865,
          "seri": "default",
          "qty": 2,
          "offerId": "DY89nmE",
          "offerInfo": "",
          "skuNo": "3315445645",
          "specialPrice": 38000,
          "subTotalItem": 68468,
          "tax": 3766,
          "weight": 1,
          "height": 0,
          "length": 0,
          "width": 0,
          "isIncludeTax": true
        }
      ]
    }
  ]
}
```

</details>

*If want to be Quickbuy, change value `isQuickBuy` to **true**

### POST - Ask Quotation
> {{host}}/shark-backend/quotation/cf/
<details>
<summary>Payload</summary>

```
{
  "optyId": "O220100317",
  "npwpAccountId": "",
  "notes": ""
}
```

</details>

## Step 1: Draft
<img width="700" alt="image" src="https://user-images.githubusercontent.com/33303153/188807009-c999cf1f-65d9-4814-9bcd-a180f423bbf8.png">

### GET - Get Detail Quotation
> {{host}}/shark-backend/quotation/cf/O220100317/

### GET - Get Payment Method List
> {{host}}/shark-backend/master/payment-method?channel=platform

### GET - Get Payment Method List
> {{host}}/shark-backend/master/milestone

### POST - Find Shipping Cost
> {{host}}/shark-backend/shipping/find-shipping-cost/
<details>
<summary>Payload</summary>

```
{
  "data": [
    {
      "merchantId": "1",
      "fromZipcode": 14350,
      "toZipcode": 16436,
      "products": [
        {
          "sku": "3315445645",
          "qty": 2,
          "weight": 1,
          "width": 0,
          "length": 0,
          "height": 0,
          "price": 20000
        },
        {
          "sku": "3315446421",
          "qty": 1,
          "weight": 1,
          "width": 0,
          "length": 0,
          "height": 0,
          "price": 34234
        }
      ]
    }
  ]
}
```
</details>

### PUT - Update Quotation
> {{host}}/shark-backend/quotation/cf/O220100317/
<details>
<summary>Payload</summary>

```
{
  "action": "SAVE",
  "opportunity": {
    "id": "O220100317",
    "externalDocNumber": ""
  },
  "quotations": [
    {
      "id": "Q220076274",
      "requestDeliveryDate": null,
      "paymentMethodId": null,
      "paymentMethodName": null,
      "paymentMethodType": "CBD",
      "buyerNotes": "coba order notes",
      "batch": {
        "id": 78784,
        "quotationId": "Q220076274",
        "address": 54893,
        "shippingCost": 27000,
        "shippingMethodId": "EXP1901",
        "expeditionId": "EXP19"
      },
      "items": [
        {
          "id": 141750,
          "quotationBatchId": 78784,
          "quotationId": "Q220076274",
          "buyerNotes": "minta segini",
          "buyerOfferPrice": 20000,
          "sellerOfferPrice": 38000,
          "offerStatus": "BUYER_MAKES_AN_OFFER",
          "qty": 2
        },
        {
          "id": 141751,
          "quotationBatchId": 78784,
          "quotationId": "Q220076274",
          "buyerNotes": "",
          "buyerOfferPrice": 38000,
          "sellerOfferPrice": 38000,
          "offerStatus": "DEAL_WITHOUT_OFFER",
          "qty": 1
        }
      ]
    }
  ]
}
```
</details>

## Step 2: Quotation

### GET - Get Detail Quotation after step 1
> {{host}}/shark-backend/quotation/cf/O220099641/?quotationId=Q220075998

### GET - Download PDF
> {{host}}/shark-backend/quotation/Q220075998/pdf?rev=1

## Step 3: Approval

<img width="700" alt="image" src="https://user-images.githubusercontent.com/33303153/190057000-1cbd091d-cbe8-4b20-ad6c-a73483ed129e.png">

### PUT - Remind Approver
> {{host}}/shark-backend/quotation/cf/reminder
<details>
<summary>Payload</summary>

```
{
  "quotationId": "Q220076012"
}
```
</details>

### PUT - Reject Approval
> {{host}}/shark-backend/quotation/cf/approval
<details>
<summary>Payload</summary>

```
{
  "action": "REJECT",
  "id": "Q220076012",
  "notes": "mau reject"
}
```
</details>

### PUT - Approve Approval
> {{host}}/shark-backend/quotation/cf/approval
<details>
<summary>Payload</summary>

```
{
    "action": "APPROVE",
    "id": "Q220076012",
    "notes": "yes approve"
}
```
</details>

## Step 4: Checkout
Coming soon..
## Step 5: Order Process
Coming soon..
## Step 6: Order Completed
Coming soon..