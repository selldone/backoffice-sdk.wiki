### 📦 Retrieve Full Product List

**Endpoint:**

```
GET https://api.selldone.com/shops/{shop_id}/products/all-admin
```

You can use the following query parameters to filter, sort, and structure your results.

---

#### ✅ Essential Query Parameters

| Parameter    | Type     | Description                                                                 |
|--------------|----------|-----------------------------------------------------------------------------|
| `offset`     | integer  | Pagination offset (default: 0).                                             |
| `limit`      | integer  | Max items to return (default: 20, max: 250).                                |
| `updated_at` | ISO8601  | Filter products updated after this timestamp.                              |

---

#### 🔍 Common Filtering Parameters

| Parameter       | Type       | Description                                                   |
|------------------|------------|---------------------------------------------------------------|
| `search`         | string     | Search term (e.g. SKU, title, brand, etc.).                   |
| `search_type`    | string     | One of: `null`, `category`, `exact`, `quote`, `tax`, `valuation`, `new`. |
| `dir`            | int/string | Category ID or name. Load products inside this folder.        |
| `dirs[]`         | array      | Filter by multiple category IDs.                              |
| `statuses[]`     | array      | Product statuses to include (e.g., `Open`).                   |
| `types[]`        | array      | Product types to include (e.g., `PHYSICAL`, `SERVICE`).       |
| `available`      | boolean    | Only show in-stock or downloadable products.                  |

---

#### 🧠 Smart Options & Toggles

| Parameter                     | Type     | Description                                                         |
|-------------------------------|----------|---------------------------------------------------------------------|
| `with_total`                  | boolean  | Add total count of matching products.                               |
| `products_only`               | boolean  | Return only products, skip folders.                                 |
| `categories_only`             | boolean  | Return only folders/categories.                                     |
| `with_page`                   | boolean  | Include extra page data for the category.                           |
| `with_parent`                 | boolean  | Include full parent category hierarchy.                             |
| `with_category_translations` | boolean  | Include multi-language translations for folders.                    |
| `with_product_translations`  | boolean  | Include multi-language translations for products.                   |
| `with_product_variants`      | boolean  | Include product variants (digest version).                          |
| `need_full_variants`         | boolean  | Load full detail of product variants.                               |
| `with_extra_pricings`        | boolean  | Load product custom prices (admin only).                            |

---

#### 🗺️ Location & Geo Filters

| Parameter     | Type    | Description                                                             |
|---------------|---------|-------------------------------------------------------------------------|
| `map`         | int     | Filter by map tag ID.                                                   |
| `bounds[]`    | array   | Filter products inside `[lng1, lat1, lng2, lat2]`.                      |
| `surrounded`  | boolean | Show only selected categories if bounds and dirs are set.               |

---

#### 📊 Sorting Options

| Parameter    | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| `sort`       | One of: `most_visited`, `most_popular`, `newest`, `bestselling`, `cheapest`, `most_expensive`, `random`, `related`. |
| `sortBy`     | Any DB column (e.g., `created_at`, `price`, `sku`).                         |
| `sortDesc`   | `true` or `false` (descending or ascending).                                |

---

#### 🛍️ Vendor & Shop Modes

| Parameter            | Description                                             |
|----------------------|---------------------------------------------------------|
| `vendor_id`          | Show products for a specific vendor.                   |
| `vendor`             | Filter by current vendor context.                      |
| `pos_mode`           | Remove dropshipping items.                             |
| `only_dropshipping`  | Only show dropship-enabled (reselling) products.       |

---

#### 🧪 JSON `filter` Field (Advanced)

This parameter accepts a JSON object to filter with precision:

```json
{
  "only_is_original": true,
  "only_has_discount": true,
  "brands": ["Nike", "Adidas"],
  "limited_offer": 48,
  "prices": {
    "USD": [10, 100]
  },
  "selected_variants": {
    "color": ["Red", "Blue"]
  },
  "selected_spec": {
    "Material": ["Cotton", "Recycled"]
  }
}
```

---

#### ✅ Example Request

```http
GET https://api.selldone.com/shops/12345/products/all-admin?offset=0&limit=50&search=eco&sort=newest&available=true&with_total=true
Authorization: Bearer YOUR_ACCESS_TOKEN
```
---

### 🔗 Related Endpoints

* [`List Products in Shop`](https://github.com/selldone/backoffice-sdk/wiki/products-list) — `GET /shops/{shop_id}/products`
* [`Get Single Product`](https://github.com/selldone/backoffice-sdk/wiki/product-get) — `GET /shops/{shop_id}/products/{product_id}`
* [`Create New Product`](https://github.com/selldone/backoffice-sdk/wiki/product-create) — `POST /shops/{shop_id}/products`
* [`Update Product`](https://github.com/selldone/backoffice-sdk/wiki/product-update) — `PUT /shops/{shop_id}/products/{product_id}`
* [`Delete Product`](https://github.com/selldone/backoffice-sdk/wiki/product-delete) — `DELETE /shops/{shop_id}/products/{product_id}`

---
