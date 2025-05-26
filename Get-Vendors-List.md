### 🧾 Retrieve Vendor List

**Endpoint:**
`GET https://api.selldone.com/shops/{shop_id}/vendors`


Use this endpoint to fetch a list of vendors for a specific shop. You can filter, search, and format the results using the query parameters below.

---

#### ✅ Essential Query Parameters

| Parameter     | Type     | Description                                                        |
|---------------|----------|--------------------------------------------------------------------|
| `offset`      | integer  | Pagination offset (default: `0`).                                 |
| `limit`       | integer  | Max vendors to return (default: `10`, max: `200`).                |
| `sortBy`      | string   | Sort by column (default: `created_at`).                           |
| `sortDesc`    | boolean  | Sort descending if `true`; ascending if `false`.                  |

---

#### 🔍 Filtering & Search Parameters

| Parameter      | Type     | Description                                                                 |
|----------------|----------|-----------------------------------------------------------------------------|
| `search`       | string   | Search by name, description, address, phone, bank info, or linked user info. |
| `active_only`  | boolean  | Return only active (`enable=true`) vendors.                                 |
| `with_trashed` | boolean  | Include soft-deleted (trashed) vendors.                                     |
| `updated_at`   | integer  | Load vendors updated after this UNIX timestamp.                             |
| `contain`      | integer  | Ensure a specific vendor ID is included in the result.                      |
| `compact`      | boolean  | Load only basic info (used in UI dropdowns and performance optimization).   |


---

#### 📘 Access Requirements

You need the following token scope:
`backoffice:shop:read`


In compact mode, having access to `PRODUCTS` region (e.g., to assign vendors) is also sufficient.

---

#### ✅ Example Request

```http
GET https://api.selldone.com/shops/12345/vendors?offset=0&limit=20&search=handmade&sortBy=created_at&sortDesc=true&compact=false
Authorization: Bearer YOUR_ACCESS_TOKEN



