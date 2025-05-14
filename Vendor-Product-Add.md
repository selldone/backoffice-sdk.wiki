<html><body>
<!--StartFragment--><html><head></head><body><p>Here’s the complete Markdown documentation for the <strong>Add Vendor Product</strong> endpoint in Selldone:</p>
<hr>
<h2>➕ Add Vendor Product</h2>
<p>Create a new vendor-specific offering for a product in a multi-vendor marketplace. Each vendor can offer a product (or variant) with their own price, quantity, and lead time.</p>
<h3><code>POST /shops/{shop_id}/products/{product_id}/vendors</code></h3>
<hr>
<h3>🔐 Permissions</h3>
<p>This endpoint is restricted to <strong>marketplace owners</strong>. Vendors <strong>cannot</strong> directly add product offers themselves via this API.</p>
<hr>
<h3>🔧 Request Body Parameters</h3>

Name | Type | Required | Description
-- | -- | -- | --
vendor_id | integer | ✅ Yes | ID of the vendor to assign the product to
variant_id | integer | Optional | Required if the product has variants
raw_price | number | ✅ Yes | Base price before applying pricing rules
price | number | ✅ Yes | Final sell price (ignored if pricing_id is used)
pricing_id | integer | Optional | ID of pricing plan to auto-calculate price
quantity | integer | ✅ Yes | Initial inventory quantity
lead | integer | ✅ Yes | Delivery lead time in days (-1 if unknown)
enable | boolean | Optional | Default: true — whether the offer is active
currency | string | Optional | Must match the product currency (e.g. USD)
commission | number | Optional | Optional vendor commission override
discount | number | Optional | Optional discount percentage
dis_start | date | Optional | Discount start date
dis_end | date | Optional | Discount end date


<hr>
<h3>🧠 Best Practice</h3>
<ul>
<li>
<p>Always validate whether the product has variants before submitting.</p>
</li>
<li>
<p>Use pricing plans (<code>pricing_id</code>) for consistent commission handling across vendors.</p>
</li>
<li>
<p>Use the <strong>Get Product Vendors List</strong> API to check for existing assignments before adding.</p>
</li>
</ul>
<hr>
<h3>🔗 Related Endpoints</h3>
<ul>
<li>
<p><a href="#get-vendor-products-list"><code>GET /shops/{shop_id}/products/{product_id}/vendors</code></a></p>
</li>
<li>
<p><a href="#update-vendor-product"><code>PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}</code></a></p>
</li>
<li>
<p><a href="#coming-soon"><code>DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}</code></a></p>
</li>
</ul>
<hr>
<p>Would you like me to continue with the <strong>DELETE</strong> endpoint next?</p></body></html><!--EndFragment-->
</body>
</html>Here’s the complete Markdown documentation for the **Add Vendor Product** endpoint in Selldone:

---

## ➕ Add Vendor Product

Create a new vendor-specific offering for a product in a multi-vendor marketplace. Each vendor can offer a product (or variant) with their own price, quantity, and lead time.

### `POST /shops/{shop_id}/products/{product_id}/vendors`

---

### 🔐 Permissions

This endpoint is restricted to **marketplace owners**. Vendors **cannot** directly add product offers themselves via this API.

---

### 🔧 Request Body Parameters

| Name         | Type    | Required | Description                                        |
| ------------ | ------- | -------- | -------------------------------------------------- |
| `vendor_id`  | integer | ✅ Yes    | ID of the vendor to assign the product to          |
| `variant_id` | integer | Optional | Required if the product has variants               |
| `raw_price`  | number  | ✅ Yes    | Base price before applying pricing rules           |
| `price`      | number  | ✅ Yes    | Final sell price (ignored if `pricing_id` is used) |
| `pricing_id` | integer | Optional | ID of pricing plan to auto-calculate price         |
| `quantity`   | integer | ✅ Yes    | Initial inventory quantity                         |
| `lead`       | integer | ✅ Yes    | Delivery lead time in days (-1 if unknown)         |
| `enable`     | boolean | Optional | Default: `true` — whether the offer is active      |
| `currency`   | string  | Optional | Must match the product currency (e.g. `USD`)       |
| `commission` | number  | Optional | Optional vendor commission override                |
| `discount`   | number  | Optional | Optional discount percentage                       |
| `dis_start`  | date    | Optional | Discount start date                                |
| `dis_end`    | date    | Optional | Discount end date                                  |

---

### ⚠️ Important Notes

* If the product has multiple variants, you **must** set `variant_id`.
* Duplicate entries (same vendor and variant) are not allowed.
* If a `pricing_id` is provided, `price` is auto-calculated as:
  `raw_price × (1 + commission%)`, rounded per currency format.
* Currency must match the product’s defined currency.

---

### ✅ Example Request

```bash
POST /shops/123/products/456/vendors
Content-Type: application/json

{
  "vendor_id": 10,
  "variant_id": 3,
  "raw_price": 12.0,
  "pricing_id": 2,
  "quantity": 20,
  "lead": 5,
  "enable": true,
  "currency": "USD"
}
```

---

### ✅ Example Response

```json
{
  "success": true,
  "vendor": {
    "id": 10,
    "name": "FreshBazaar"
  },
  "vendor_product": {
    "id": 88,
    "product_id": 456,
    "vendor_id": 10,
    "variant_id": 3,
    "raw_price": 12.0,
    "price": 13.2,
    "quantity": 20,
    "enable": true,
    "currency": "USD",
    "lead": 5,
    ...
  }
}
```

---

### ❌ Possible Errors

| Error                      | Description                                           |
| -------------------------- | ----------------------------------------------------- |
| `Vendor not found`         | Provided `vendor_id` does not exist                   |
| `Variant required`         | Product has variants, but none selected               |
| `Duplicate vendor-product` | Vendor already assigned to this product/variant       |
| `Currency mismatch`        | Vendor offer currency does not match product currency |
| `Pricing plan not found`   | `pricing_id` is invalid                               |

---

### 🧠 Best Practice

* Always validate whether the product has variants before submitting.
* Use pricing plans (`pricing_id`) for consistent commission handling across vendors.
* Use the **Get Product Vendors List** API to check for existing assignments before adding.

---

### 🔗 Related Endpoints


* [`List Vendor Offers for a Product`](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list) — `GET /shops/{shop_id}/products/{product_id}/vendors`
* [`Update Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
* [`Remove Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`


---

Would you like me to continue with the **DELETE** endpoint next?