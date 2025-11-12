### 🧩 Edit Variants — Full Edit vs Update Price & Quantity

Use the right endpoint for your task:
- If you need to change **multiple fields** of a variant (price, SKU, quantity, enable, labels, dimensions, etc.), use the **Full Variant Edit** endpoint.
- If you **only** need to change **price**, use the **Update Price** endpoint (simpler and safer).
- If you **only** need to change **quantity/stock**, use the **Update Quantity** endpoint (simpler and safer).

> Base URL: `https://api.selldone.com`  
> Auth header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### 🧭 Choosing the Right Endpoint

| Use Case | Endpoint | Method | Scope |
|---|---|---:|---|
| Full edit of a **single variant** (many fields) | `/shops/{shop_id}/products/{product_id}/variants/{variant_id}/edit` | POST | Write: Products |
| Update **price** only (product or specific variant) | `/shops/{shop_id}/products/{product_id}/edit/price/{variant_id?}` | PUT | Write: Products |
| Update **quantity** only (specific variant) | `/shops/{shop_id}/products/{product_id}/variants/{variant_id}/quantity` | POST | Write: Products |

> To update **many variants**, loop over your target variants and call the appropriate endpoint per variant. For bulk changes affecting multiple fields, prefer the **Full Variant Edit** endpoint.

---

### ✏️ Full Variant Edit

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/variants/{variant_id}/edit`

Use this endpoint when you need to update several attributes of a variant in a single request.

---

#### ✅ Path Parameters

| Parameter     | Type   | Description            |
|---------------|--------|------------------------|
| `shop_id`     | string | Target shop ID.        |
| `product_id`  | string | Target product ID.     |
| `variant_id`  | string | Target variant ID.     |

---

#### ✅ Body (JSON)

Send **only the fields you want to change**. All fields are optional unless otherwise noted by your business logic.

| Field          | Type      | Validation / Notes |
|----------------|-----------|--------------------|
| `currency`     | string    | `nullable`, must be in `Currency::GetCurrenciesList()`. |
| `pricing`      | boolean   | `nullable`, toggle variant-specific pricing. |
| `color`        | string    | `nullable`. |
| `commission`   | number    | `nullable`, `min:0`. |
| `dis_start`    | string    | `nullable`, date (ISO 8601). |
| `dis_end`      | string    | `nullable`, date (>= `dis_start`). |
| `discount`     | number    | `nullable`, `min:0`. |
| `enable`       | boolean   | `nullable`. |
| `lead`         | number    | `nullable`, `min:-1`. |
| `mpn`          | string    | `nullable`. |
| `price`        | number    | `nullable`, `min:0`. |
| `quantity`     | number    | `nullable`, `min:0`. |
| `sku`          | string    | `nullable`. |
| `price_label`  | string    | `nullable`. |
| `extra`        | object    | `nullable`, dimension & weight info. |
| `extra.weight` | number    | `nullable`, `min:0`. |
| `extra.width`  | number    | `nullable`, `min:0`. |
| `extra.length` | number    | `nullable`, `min:0`. |
| `extra.height` | number    | `nullable`, `min:0`. |

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"
VARIANT_ID="abcde12345"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/variants/${VARIANT_ID}/edit"   -H "Authorization: Bearer ${TOKEN}"   -H "Content-Type: application/json"   -d '{
    "enable": true,
    "sku": "TSHIRT-RED-S",
    "price": 19.99,
    "currency": "USD",
    "quantity": 42,
    "price_label": "Sale",
    "extra": { "weight": 0.3, "width": 20, "length": 25, "height": 2 }
  }'
```

---

### 💵 Update Price (Product or Variant)

**Endpoint:**  
`PUT https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit/price/{variant_id?}`

Use this endpoint to update price **only**.  
- If you **omit** `variant_id` → updates the **main product** price.  
- If you **include** `variant_id` → updates that **specific variant** price.

---

#### ✅ Body (JSON)

| Context | Fields | Validation / Notes |
|---|---|---|
| **Product-level** (no `variant_id`) | `price` (required), `currency` (required), `pricing` (optional) | `price`: numeric; `currency`: in `Currency::GetCurrenciesList()`; `pricing`: must be in `ProductPricing::All`. |
| **Variant-level** (with `variant_id`) | `price` (required), `currency` (required), `pricing` (optional) | `price`: `numeric|min:0`; `currency`: in `Currency::GetCurrenciesList()`; `pricing`: `nullable|boolean`. |

---

#### ✅ Example — Update Product Price (no variant_id)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"

curl -X PUT   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/edit/price"   -H "Authorization: Bearer ${TOKEN}"   -H "Content-Type: application/json"   -d '{
    "price": 24.90,
    "currency": "USD",
    "pricing": "SIMPLE"  # value from ProductPricing::All
  }'
```

#### ✅ Example — Update Variant Price

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"
VARIANT_ID="abcde12345"

curl -X PUT   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/edit/price/${VARIANT_ID}"   -H "Authorization: Bearer ${TOKEN}"   -H "Content-Type: application/json"   -d '{
    "price": 19.99,
    "currency": "USD",
    "pricing": true
  }'
```

---

### 📦 Update Variant Quantity

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/variants/{variant_id}/quantity`

Use this endpoint to update **stock/quantity** of a specific variant.

---

#### ✅ Body (JSON)

| Field       | Type   | Validation |
|-------------|--------|------------|
| `quantity`  | number | `required`, `numeric`, `min:0` |

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"
VARIANT_ID="abcde12345"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/variants/${VARIANT_ID}/quantity"   -H "Authorization: Bearer ${TOKEN}"   -H "Content-Type: application/json"   -d '{ "quantity": 120 }'
```

---

### 🧰 Optional — Delete / Restore Variant

**Delete Variant**  
`DELETE https://api.selldone.com/shops/{shop_id}/products/{product_id}/variants/{variant_id}/delete`

**Restore Variant**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/variants/{variant_id}/restore`

---

### 📘 Notes

- Send only the fields you actually want to update; unspecified fields remain unchanged.  
- `422 Unprocessable Entity` indicates validation errors (e.g., negative price/quantity, bad currency).  
- For enums like `ProductPricing::All` or currency lists, see the SDK references below.

**SDK & References**  
- Backoffice SDK: <https://github.com/selldone/backoffice-sdk>  
- Endpoints list: <https://github.com/selldone/backoffice-sdk/blob/main/apis/API.ts>
