# 📦 Vendor Product Management API (Multi-Vendor Marketplace)

Manage vendor-specific product offerings in multi-vendor shops. Use this API to list, update, add, or remove vendor-specific product data (price, quantity, variant, etc.).

## 📌 Base API URL

```
https://api.selldone.com
```

---

## 🔍 Get Vendor Products List

Retrieve a paginated list of vendors offering a specific product in your marketplace.

### `GET /shops/{shop_id}/products/{product_id}/vendors`

### 🔧 Parameters

| Name        | Type    | Required | Description                                |
| ----------- | ------- | -------- | ------------------------------------------ |
| `offset`    | number  | No       | Starting index for pagination (default: 0) |
| `limit`     | number  | No       | Number of records to return (max: 200)     |
| `sortBy`    | string  | No       | Field to sort by (default: `created_at`)   |
| `sortDesc`  | boolean | No       | Sort descending if true (default: true)    |
| `search`    | string  | No       | Search vendors by name, description, etc.  |
| `vendor_id` | number  | No       | Filter results to a specific vendor        |

### ✅ Example Request

```bash
GET /shops/123/products/456/vendors?limit=10&sortDesc=true
```

### ✅ Example Response

```json
{
  "vendor_products": [
    {
      "id": 77,
      "vendor": {
        "id": 5,
        "name": "EcoMarket",
        "icon": "https://..."
      },
      "quantity": 40,
      "price": 9.99,
      "currency": "USD",
      "enable": true,
      "variant": {...},
      "pricing": {...},
      "product": {...}
    }
  ],
  "total": 1
}
```

---

## ✏️ Update Vendor Product

Update the pricing, availability, and metadata for a specific vendor's offering of a product.

### `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`

### 🔐 Permissions

Marketplace owners only. Vendors themselves **cannot** call this endpoint to update their product data.

### 🔧 Body Parameters

| Name         | Type    | Required | Description                                                   |
| ------------ | ------- | -------- | ------------------------------------------------------------- |
| `raw_price`  | number  | No       | Base price before commission or discounts                     |
| `price`      | number  | No       | Final price (will be auto-calculated if `pricing_id` is used) |
| `pricing_id` | integer | No       | Optional ID of a pricing plan to auto-calculate price         |
| `quantity`   | integer | No       | Available quantity for this vendor                            |
| `enable`     | boolean | No       | Enable or disable this offer                                  |
| `currency`   | string  | No       | ISO currency code (e.g., "USD")                               |
| `commission` | number  | No       | Vendor commission percentage                                  |
| `discount`   | number  | No       | Optional discount percentage                                  |
| `dis_start`  | date    | No       | Discount start date                                           |
| `dis_end`    | date    | No       | Discount end date                                             |
| `variant_id` | integer | No       | ID of the variant (only if not already set)                   |
| `lead`       | integer | No       | Lead time in days (can be -1 for unknown)                     |

### ⚠️ Notes

* You **cannot** change `variant_id` once it's set.
* If a `pricing_id` is provided, `price` will be automatically calculated as:
  `raw_price × (1 + commission%)`, rounded appropriately.

### ✅ Example Request

```bash
PUT /shops/123/products/456/vendors/789
Content-Type: application/json

{
  "raw_price": 8.5,
  "pricing_id": 2,
  "quantity": 50,
  "enable": true,
  "currency": "USD",
  "commission": 10,
  "lead": 3
}
```

### ✅ Example Response

```json
{
  "success": true,
  "vendor_product": {
    "id": 789,
    "price": 9.35,
    "quantity": 50,
    "enable": true,
    "currency": "USD",
    ...
  }
}
```

---


## 🧠 Tips

* Use this API when managing inventory and pricing **per vendor** on marketplaces.
* If you're a vendor, ask the shop owner to update your product info or use vendor panels.
* Always verify if `variant_id` is required before assigning a product to a vendor.

---

### 🔗 Related Endpoints

* [`Add Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-add) — `POST /shops/{shop_id}/products/{product_id}/vendors`
* [`Update Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
* [`Remove Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`



