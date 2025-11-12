### 🗂️ Upload Category Image

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/categories/{category_id}/edit/upload`

Use this endpoint to upload or replace a **category image**. Send the file as `multipart/form-data` with the `photo` field.

---

#### ✅ Path Parameters

| Parameter      | Type   | Description           |
|----------------|--------|-----------------------|
| `shop_id`      | string | Target shop ID.       |
| `category_id`  | string | Target category ID.   |

---

#### ✅ Body (multipart/form-data)

| Field   | Type | Description                         |
|---------|------|-------------------------------------|
| `photo` | file | **Required.** The image to upload.  |

---

#### 🧱 File Constraints

| Constraint | Value |
|-----------|-------|
| Max size  | `2048 KB` (≈ 2 MB) |
| MIME types | `jpg`, `jpeg`, `png`, `gif`, `webp`, `svg` |

> Tip: When sending `multipart/form-data`, **do not** manually set the `Content-Type` header; let your HTTP client set the boundary automatically.

---

#### 📘 Access Requirements

Valid bearer token with write access to the shop’s **catalog/categories**.  
Header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
CATEGORY_ID="999"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/categories/${CATEGORY_ID}/edit/upload"   -H "Authorization: Bearer ${TOKEN}"   -F "photo=@/absolute/path/to/category-image.webp"
```

---

#### ✅ Example Request (JavaScript — Axios)

```js
import axios from "axios";

/**
 * Upload or replace a category image.
 * @param {Object} params
 * @param {string} params.token      - Bearer token
 * @param {string} params.shopId     - Shop ID
 * @param {string} params.categoryId - Category ID
 * @param {File|Blob} params.file    - Image file
 */
async function uploadCategoryImage({ token, shopId, categoryId, file }) {
  const url = \`https://api.selldone.com/shops/\${shopId}/categories/\${categoryId}/edit/upload\`;
  const fd = new FormData();
  fd.append("photo", file); // File | Blob

  const res = await axios.post(url, fd, {
    headers: { Authorization: \`Bearer \${token}\` },
  });
  return res.data;
}
```

---

#### 🔎 Notes & Best Practices

- Keep images optimized (e.g., **WebP** or compressed **JPEG**) to improve load speed.  
- Use descriptive names (e.g., `cat-home-decor.webp`) for easier asset management.  
- If you receive **413 Payload Too Large**, compress the image below **2 MB**.  
- If you receive **415/422**, ensure you used `multipart/form-data` and an allowed MIME type.
