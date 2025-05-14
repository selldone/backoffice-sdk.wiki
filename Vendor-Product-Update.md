## 📌 Base API URL

```
https://api.selldone.com
```

## ✏️ Update Vendor Product

Update a vendor-specific offer for a product in a multi-vendor marketplace. This includes price, stock, availability, discount period, and other vendor-level data.

### `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`

---

### 🔐 Permissions

This endpoint can only be used by the **marketplace owner**.
🚫 Vendors themselves **cannot** use this API to update their offers.

---

### 🔧 Request Body Parameters

| Name         | Type    | Required | Description                                               |
| ------------ | ------- | -------- | --------------------------------------------------------- |
| `raw_price`  | number  | No       | Base price before commission and pricing logic            |
| `price`      | number  | No       | Final price (auto-calculated if `pricing_id` is provided) |
| `pricing_id` | integer | No       | Optional pricing plan ID to auto-calculate price          |
| `quantity`   | integer | No       | Available inventory for this vendor offer                 |
| `enable`     | boolean | No       | Whether this offer is active or not                       |
| `currency`   | string  | No       | ISO currency code (e.g. `USD`)                            |
| `commission` | number  | No       | Custom commission percentage                              |
| `discount`   | number  | No       | Discount percentage                                       |
| `dis_start`  | date    | No       | Discount start date (`YYYY-MM-DD`)                        |
| `dis_end`    | date    | No       | Discount end date (`YYYY-MM-DD`)                          |
| `variant_id` | integer | No       | Product variant ID (⚠️ only allowed if not already set)   |
| `lead`       | integer | No       | Lead time in days (use `-1` if unknown)                   |

---

### ⚠️ Notes

* `variant_id` can only be set if it's currently `null`. Once set, it **cannot be changed**.
* If `pricing_id` is provided, the final `price` will be auto-calculated as:

```
price = raw_price × (1 + commission%)
```

rounded according to the selected currency’s rules.

---

### ✅ Example Request

```http
PUT /shops/123/products/456/vendors/789
Content-Type: application/json

{
  "raw_price": 9.0,
  "pricing_id": 2,
  "quantity": 50,
  "enable": true,
  "currency": "USD",
  "commission": 10,
  "discount": 5,
  "dis_start": "2025-05-15",
  "dis_end": "2025-06-01",
  "lead": 2
}
```

---

### ✅ Example Response

```json
{
  "success": true,
  "vendor_product": {
    "id": 789,
    "product_id": 456,
    "vendor_id": 10,
    "raw_price": 9.0,
    "price": 9.9,
    "currency": "USD",
    "quantity": 50,
    "enable": true,
    "discount": 5,
    "dis_start": "2025-05-15",
    "dis_end": "2025-06-01",
    "lead": 2,
    ...
  }
}
```

---

### ❌ Possible Errors

| Error Message                            | Reason                                                    |
| ---------------------------------------- | --------------------------------------------------------- |
| `You can not change this as the vendor!` | Only shop owners can update vendor offers                 |
| `Vendor product not found!`              | The `vendor_product_id` is invalid                        |
| `You can not change variant_id...`       | Attempted to change `variant_id` after it was already set |
| `This variant is already assigned...`    | The vendor already offers this variant                    |
| `Pricing plan not found!`                | Invalid `pricing_id` provided                             |

---

### 🔗 Related Endpoints

* [`[List Vendor Offers for a Product](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list) — `GET /shops/{shop_id}/products/{product_id}/vendors`
* [`[Update Vendor Offer](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
* [`[Remove Vendor Offer](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`

