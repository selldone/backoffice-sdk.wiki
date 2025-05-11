# Basic Work with Products API to Sync and Update Inventory and Products

Synchronizing and managing product inventory through APIs simplifies operations, automates workflows, and ensures data accuracy. This article provides a comprehensive guide to using Selldone's Product API to retrieve and update your product information effectively.

---

## Getting Your Access Token

Before accessing the APIs, you'll need an access token for authentication. Selldone provides several methods to obtain one:

### 1. Personal Access Token (Not Recommended)

* **Recommended Use:** Internal/admin usage.
* **How:**
  1. Go to the [Developer Panel](https://selldone.com/developer/access).
  2. Generate a Personal Access Token.
* **Note:** This token has access to **all your shops** — avoid using it for single-shop integrations.

### 2. OAuth2 Access Token (Advanced)

* **Recommended Use:** Third-party services requiring user authentication.
* **How:**
  1. Visit [OAuth Client Creation](https://selldone.com/developer/access).
  2. Create an OAuth Client and follow the standard OAuth2 flow.

### 3. 🪄ERP Bridge (Recommended✅✅✅)

* **Recommended Use:** Simple integrations for clients or partners.
* **How:**
  1. Share this link:

```
https://selldone.com/auth/erp?scopes[]=selldone:identification&scopes[]=backoffice:shop:read&scopes[]=backoffice:product:read&scopes[]=backoffice:product:write&scopes[]=backoffice:category:read
```

2. The user selects a shop and gets an access token.

* **Tip:** Add or remove scopes as needed. [See the GitHub docs](https://github.com/selldone/erp) for more.

### 4. Connect Bridge (Advanced)

* **Recommended Use:** Embed your service into Selldone.
* **How:** No token creation required. See [Sample Connect Provider](https://github.com/selldone/sample-connect-provider).

---

## API Endpoints & Parameters

### 📦 Retrieve Full Product List

* **Endpoint:**

```
GET https://api.selldone.com/shops/{shop_id}/products/all-admin?dir=*&products_only=true&with_total=true&offset=0&limit=10
```

#### Essential Query Parameters:

| Parameter    | Description                                       |
| ------------ | ------------------------------------------------- |
| `offset`     | Starting index for pagination.                    |
| `limit`      | Max items per request (up to 250 - Use 100 max for safe).                |
| `updated_at` | ISO timestamp to get only recently updated items. |


#### Example:

```http
GET https://api.selldone.com/shops/12345/products/all-admin?dir=*&products_only=true&with_total=true&offset=0&limit=10&updated_at=2024-01-01T00:00:00Z
Authorization: Bearer YOUR_ACCESS_TOKEN
```

[**More about Fetch Products List API**](https://github.com/selldone/backoffice-sdk/wiki/Fetch-Products-List)


---

### 🔍 Retrieve Single Product Data

* **Endpoint:**

```
GET https://api.selldone.com/shops/{shop_id}/products/{product_id}/admin
```

* **Usage:** Retrieve all internal metadata for a product including its pricing, images, inventory, categories, and configuration options.
* **Query Parameters:** None required.

#### Example:

```http
GET https://api.selldone.com/shops/12345/products/9876/admin
Authorization: Bearer YOUR_ACCESS_TOKEN
```

---

### ✏️ Update Product Information

* **Endpoint:**

```
POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit
```

#### Some Body Parameters:

| Parameter   | Type    | Description        |
| ----------- | ------- | ------------------ |
| `title`     | string  | Product name       |
| `quantity` | integer | Inventory stock    |
| `price`     | float   | Selling price      |
| `sku`       | string  | Stock Keeping Unit |


🚨 **IMPORTANT:** When editing a product, you only need to send the fields you want to update. The system **should not** reset or nullify other fields you don't include.
If you notice any field being changed or cleared without you sending it (e.g., `SKU` gets removed), please report it to support immediately.
For example, if you're only updating the `SKU`, just send the `SKU`—nothing else is required.





#### Example:

```http
POST https://api.selldone.com/shops/12345/products/9876/edit
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json

{
  "title": "Eco-Friendly Yoga Mat",
  "available": 50,
  "price": 19.95,
  "sku": "YOGA-2024-ECO",
  "category_id": 12,
  "status": "active",
  "condition": "new",
  "brand": "ZenMotion"
}
```


[**More about Edit Product API**](https://github.com/selldone/backoffice-sdk/wiki/Edit-Product)


---

## ✅ Best Practices

* 🔄 Use `updated_at` to reduce sync overhead when polling.
* 📑 Use pagination (`offset` & `limit`) in product lists.
* 🔒 Rotate tokens regularly and store them securely.
* 🧪 Always test on sandbox or test shops before deploying updates.

