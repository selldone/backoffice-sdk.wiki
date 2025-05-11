<html><body>
<!--StartFragment--><html><head></head><body><h1>Basic Work with Products API to Sync and Update Inventory and Products</h1>
<p>Synchronizing and managing product inventory through APIs simplifies operations, automates workflows, and ensures data accuracy. This article provides a comprehensive guide to using Selldone's Product API to retrieve and update your product information effectively.</p>
<hr>
<h2>Getting Your Access Token</h2>
<p>Before accessing the APIs, you'll need an access token for authentication. Selldone provides several methods to obtain one:</p>
<h3>1. Personal Access Token (Not Recommended)</h3>
<ul>
<li>
<p><strong>Recommended Use:</strong> Internal/admin usage.</p>
</li>
<li>
<p><strong>How:</strong></p>
<ol>
<li>
<p>Go to the <a href="https://selldone.com/developer/access">Developer Panel</a>.</p>
</li>
<li>
<p>Generate a Personal Access Token.</p>
</li>
</ol>
</li>
<li>
<p><strong>Note:</strong> This token has access to <strong>all your shops</strong> — avoid using it for single-shop integrations.</p>
</li>
</ul>
<h3>2. OAuth2 Access Token (Advanced)</h3>
<ul>
<li>
<p><strong>Recommended Use:</strong> Third-party services requiring user authentication.</p>
</li>
<li>
<p><strong>How:</strong></p>
<ol>
<li>
<p>Visit <a href="https://selldone.com/developer/access">OAuth Client Creation</a>.</p>
</li>
<li>
<p>Create an OAuth Client and follow the standard OAuth2 flow.</p>
</li>
</ol>
</li>
</ul>
<h3>3. 🪄 ERP Bridge (Recommended ✅)</h3>
<ul>
<li>
<p><strong>Recommended Use:</strong> Simple integrations for clients or partners.</p>
</li>
<li>
<p><strong>How:</strong></p>
<ol>
<li>
<p>Share this link:</p>
</li>
</ol>
</li>
</ul>
<pre><code>https://selldone.com/auth/erp?scopes[]=selldone:identification&amp;scopes[]=backoffice:shop:read&amp;scopes[]=backoffice:product:read&amp;scopes[]=backoffice:product:write&amp;scopes[]=backoffice:category:read
</code></pre>
<ol start="2">
<li>
<p>The user selects a shop and gets an access token.</p>
</li>
</ol>
<ul>
<li>
<p><strong>Tip:</strong> Add or remove scopes as needed. <a href="https://github.com/selldone/erp">See the GitHub docs</a> for more.</p>
</li>
</ul>
<h3>4. Connect Bridge (Advanced)</h3>
<ul>
<li>
<p><strong>Recommended Use:</strong> Embed your service into Selldone.</p>
</li>
<li>
<p><strong>How:</strong> No token creation required. See <a href="https://github.com/selldone/sample-connect-provider">Sample Connect Provider</a>.</p>
</li>
</ul>
<hr>
<h2>API Endpoints &amp; Parameters</h2>
<h3>📦 Retrieve Full Product List</h3>
<ul>
<li>
<p><strong>Endpoint:</strong></p>
</li>
</ul>
<pre><code>GET https://api.selldone.com/shops/{shop_id}/products/all-admin
</code></pre>
<h4>Essential Query Parameters:</h4>

Parameter | Description
-- | --
offset | Starting index for pagination.
limit | Max items per request (up to 250).
updated_at | ISO timestamp to get only recently updated items.


<h4>Example:</h4>
<pre><code class="language-http">POST https://api.selldone.com/shops/12345/products/9876/edit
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
</code></pre>
<hr>
<h2>✅ Best Practices</h2>
<ul>
<li>
<p>🔄 Use <code>updated_at</code> to reduce sync overhead when polling.</p>
</li>
<li>
<p>📑 Use pagination (<code>offset</code> &amp; <code>limit</code>) in product lists.</p>
</li>
<li>
<p>🔒 Rotate tokens regularly and store them securely.</p>
</li>
<li>
<p>🧪 Always test on sandbox or test shops before deploying updates.</p>
</li>
</ul>
<hr>
<p>By following this comprehensive guide, developers and ERP integrators can fully manage product data inside Selldone. With fine-grained filtering and flexible update options, it's easier than ever to sync inventory, change product details, and build reliable backend systems.</p></body></html><!--EndFragment-->
</body>
</html># Basic Work with Products API to Sync and Update Inventory and Products

Synchronizing and managing product inventory through APIs simplifies operations, automates workflows, and ensures data accuracy. This article provides a comprehensive guide to using Selldone's Product API to retrieve and update your product information effectively.

---

## Getting Your Access Token

Before accessing the APIs, you'll need an access token for authentication. Selldone provides several methods to obtain one:

### 1. Personal Access Token

* **Recommended Use:** Internal/admin usage.
* **How:**

  1. Go to the [[Developer Panel](https://selldone.com/developer/access)](https://selldone.com/developer/access).
  2. Generate a Personal Access Token.
* **Note:** This token has access to **all your shops** — avoid using it for single-shop integrations.

### 2. OAuth2 Access Token (Advanced)

* **Recommended Use:** Third-party services requiring user authentication.
* **How:**

  1. Visit [[OAuth Client Creation](https://selldone.com/developer/access)](https://selldone.com/developer/access).
  2. Create an OAuth Client and follow the standard OAuth2 flow.

### 3. ERP Bridge (Recommended)

* **Recommended Use:** Simple integrations for clients or partners.
* **How:**

  1. Share this link:

```
https://selldone.com/auth/erp?scopes[]=selldone:identification&scopes[]=backoffice:shop:read&scopes[]=backoffice:product:read&scopes[]=backoffice:product:write&scopes[]=backoffice:category:read
```

2. The user selects a shop and gets an access token.

* **Tip:** Add or remove scopes as needed. [[See the GitHub docs](https://github.com/selldone/erp)](https://github.com/selldone/erp) for more.

### 4. Connect Bridge (Advanced)

* **Recommended Use:** Embed your service into Selldone.
* **How:** No token creation required. See [[Sample Connect Provider](https://github.com/selldone/sample-connect-provider)](https://github.com/selldone/sample-connect-provider).

---

## API Endpoints & Parameters

### 📦 Retrieve Full Product List

* **Endpoint:**

```
GET https://api.selldone.com/shops/{shop_id}/products/all-admin
```

#### Essential Query Parameters:

| Parameter    | Description                                       |
| ------------ | ------------------------------------------------- |
| `offset`     | Starting index for pagination.                    |
| `limit`      | Max items per request (up to 250).                |
| `updated_at` | ISO timestamp to get only recently updated items. |

#### Advanced Query Parameters:

| Parameter                       | Description                                |
| ------------------------------- | ------------------------------------------ |
| `search`, `search_type`         | Search term and type.                      |
| `statuses`, `types`, `tags`     | Filter by status, type, or tags.           |
| `sort`, `sortDesc`, `dir`       | Sorting options.                           |
| `vendor`, `vendor_id`           | Filter by vendor.                          |
| `with_*` flags                  | Include related data like translations.    |
| `pos_mode`, `only_dropshipping` | Point-of-sale mode or dropshipping filter. |
| `map`, `bounds`, `surrounded`   | Geo-based filtering.                       |

#### Example:

```http
GET https://api.selldone.com/shops/12345/products/all-admin?offset=0&limit=100&updated_at=2024-01-01T00:00:00Z
Authorization: Bearer YOUR_ACCESS_TOKEN
```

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

#### Essential Body Parameters:

| Parameter   | Type    | Description        |
| ----------- | ------- | ------------------ |
| `title`     | string  | Product name       |
| `available` | integer | Inventory stock    |
| `price`     | float   | Selling price      |
| `sku`       | string  | Stock Keeping Unit |

#### Advanced Body Parameters:

| Parameter                         | Type         | Description                            |
| --------------------------------- | ------------ | -------------------------------------- |
| `status`, `type`                  | string       | Set product visibility and type        |
| `category_id`, `tags`             | string       | Categorization and tagging             |
| `brand`, `style`                  | string       | Product branding and design            |
| `condition`                       | string       | Product condition (e.g., new, used)    |
| `price_label`, `price_input`      | string/float | Additional pricing controls            |
| `hsn`, `gpc`, `gtin`, `mpn`       | string       | Product codes                          |
| `map_id`, `map`, `bounds`         | geo          | Location-based availability            |
| `video`, `blog`, `guide_id`       | string       | Related content/media                  |
| `warranty_id`, `return_policy_id` | int          | Service & return policies              |
| `with_*` flags                    | boolean      | Toggle loading of additional relations |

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

---

## ✅ Best Practices

* 🔄 Use `updated_at` to reduce sync overhead when polling.
* 📑 Use pagination (`offset` & `limit`) in product lists.
* 🔒 Rotate tokens regularly and store them securely.
* 🧪 Always test on sandbox or test shops before deploying updates.

---

By following this comprehensive guide, developers and ERP integrators can fully manage product data inside Selldone. With fine-grained filtering and flexible update options, it's easier than ever to sync inventory, change product details, and build reliable backend systems.