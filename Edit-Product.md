### ✏️ Update Product Information

**Endpoint:**

```
POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit
```

Use this endpoint to edit an existing product. Make sure your token has the correct `[shop-products](backoffice:product:write)` scope and permission.

---

#### ✅ Required Body Parameters

| Parameter   | Type    | Description                                      |
|-------------|---------|--------------------------------------------------|
| `title`     | string  | Product title (HTML tags will be stripped).      |
| `price`     | float   | Base price of the product.                       |
| `currency`  | string  | Currency code (e.g., `USD`, `RIAL`).             |
| `type`      | string  | Product type: `PHYSICAL`, `VIRTUAL`, `SERVICE`, `FILE`, `SUBSCRIPTION`. |
| `status`    | string  | `Open` or `Close` (other values like `Pending` only allowed in marketplace). |
| `condition` | string  | Product condition (e.g., `NEW`, `USED`, etc.).   |

---

#### 🛠️ Common Optional Parameters

| Parameter        | Type     | Description                                 |
|------------------|----------|---------------------------------------------|
| `sku`            | string   | Stock Keeping Unit.                         |
| `mpn`            | string   | Manufacturer Part Number.                   |
| `gtin`           | string   | Global Trade Item Number.                   |
| `hsn`            | string   | HSN code.                                   |
| `gpc`            | number   | Google Product Category.                    |
| `title_en`       | string   | English subtitle.                           |
| `category_id`    | integer  | Product category ID.                        |
| `brand`          | string   | Product brand.                              |
| `warranty`       | string   | Product warranty text.                      |
| `original`       | boolean  | Whether the product is original.            |
| `return_warranty`| boolean  | Return warranty availability.               |
| `lead`           | integer  | Lead time in hours.                         |
| `slug`           | string   | Custom URL slug (auto-generated from title).|
| `video`          | string   | Product video URL.                          |
| `blog`           | string   | External blog or info link.                 |
| `message`        | string   | Message for virtual products.               |
| `inputs`         | JSON     | Virtual product input fields.               |
| `outputs`        | JSON     | Virtual product output fields.              |

---

#### 💵 Pricing Controls

| Parameter        | Type         | Description                               |
|------------------|--------------|-------------------------------------------|
| `commission`     | float        | Commission to add on top of base price.   |
| `discount`       | float        | Discount amount.                          |
| `dis_start`      | datetime     | Discount start (UTC, `YYYY-MM-DD HH:mm:ss`). |
| `dis_end`        | datetime     | Discount end (UTC, `YYYY-MM-DD HH:mm:ss`). |
| `price_label`    | string       | Label displayed near price.               |
| `price_input`    | string       | Pricing mode: `DEFAULT`, `CUSTOM`.        |
| `pricing`        | string       | Pricing model (e.g., `FIX`, `DYNAMIC`).   |

---

#### 📦 Inventory & Shipping

| Parameter        | Type      | Description                              |
|------------------|-----------|------------------------------------------|
| `limit_min`      | int       | Minimum order quantity.                  |
| `limit_max`      | int       | Maximum order quantity.                  |
| `extra`          | JSON      | `weight`, `width`, `height`, `length`.   |
| `map_id`         | int       | Geo-tag (Map Tag ID).                    |
| `shipping_id`    | int       | Shipping profile ID.                     |
| `warranty_id`    | int       | Warranty profile ID.                     |
| `return_policy_id`| int      | Return policy profile ID.                |
| `guide_id`       | int       | Shopping guide profile ID.               |
| `tax_id`         | int       | Tax profile ID.                          |

---

#### 🧠 Additional Parameters

| Parameter             | Type    | Description                                  |
|------------------------|---------|----------------------------------------------|
| `style`               | JSON    | Product display style configuration.         |
| `action`              | string  | Product CTA (e.g., \"Buy Now\").             |
| `external`            | string  | External link (needs Company/Enterprise license). |
| `property_set_id`     | int     | Associated property set ID.                  |
| `shortcuts[]`         | array   | Up to 5 extra category shortcut IDs.         |
| `vendor_id`           | int     | Set vendor (Only in marketplace, and must follow rules). |

---

#### 🚫 Restrictions & Notes

- Cannot change product `type` after creation.
- Vendor permissions are strictly enforced.
- Changing `vendor_id` requires removing all existing vendors if multivendor.
- Setting `external` links requires special shop license.
- `Pending`/`Rejected` statuses are limited to marketplace workflows.

---

#### ✅ Example Request

```http
POST https://api.selldone.com/shops/12345/products/9876/edit
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json

{
  "title": "Eco-Friendly Yoga Mat",
  "price": 19.95,
  "currency": "USD",
  "type": "PHYSICAL",
  "status": "Open",
  "condition": "NEW",
  "sku": "YOGA-2024-ECO",
  "category_id": 12,
  "brand": "ZenMotion",
  "lead": 24,
  "original": true,
  "warranty": "12-month replacement",
  "return_warranty": true,
  "map_id": 7,
  "limit_min": 1,
  "limit_max": 5,
  "price_label": "Limited Offer",
  "discount": 5,
  "dis_start": "2025-06-01 00:00:00",
  "dis_end": "2025-06-10 23:59:59"
}
```
