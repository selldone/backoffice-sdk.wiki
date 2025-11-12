# Image Uploads (Products & Variants)

_Base URL: `https://api.selldone.com`_

This page shows exactly how to upload images via the Selldone REST API — focusing only on product images (main and gallery, including per‑variant) and blog category icons.

---

### 🖼️ Upload Product Main Image

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit/upload/icon`

Use this endpoint to set the **main image** of a product. Send the file as `multipart/form-data` with the `photo` field.

---

#### ✅ Body (multipart/form-data)

| Field   | Type | Description                |
|---------|------|----------------------------|
| `photo` | file | **Required.** Image file. |

---

#### 🧱 File Constraints

| Constraint | Value |
|-----------|-------|
| Max size  | `3072 KB` (≈ 3 MB) |
| MIME types | `jpg`, `jpeg`, `png`, `gif`, `webp`, `svg` |

> Tip: When sending `multipart/form-data`, **do not** manually set the `Content-Type` header; let your HTTP client set the boundary automatically.

---

#### 📘 Access Requirements

Authenticated request with write access to the shop’s products (Backoffice).  
Header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/edit/upload/icon"   -H "Authorization: Bearer ${TOKEN}"   -F "photo=@/absolute/path/to/image.webp"
```

---

### 🖼️ Upload Product Gallery Image (All Variants)

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit/upload/cover`

Use this endpoint to add an image to the **product gallery** visible for **all variants** of the product.

---

#### ✅ Body (multipart/form-data)

| Field   | Type | Description                |
|---------|------|----------------------------|
| `photo` | file | **Required.** Image file. |

---

#### 🧱 File Constraints

| Constraint | Value |
|-----------|-------|
| Max size  | `3072 KB` (≈ 3 MB) |
| MIME types | `jpg`, `jpeg`, `png`, `gif`, `webp`, `svg` |

---

#### 📘 Access Requirements

Authenticated request with write access to the shop’s products (Backoffice).  
Header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/edit/upload/cover"   -H "Authorization: Bearer ${TOKEN}"   -F "photo=@/absolute/path/to/gallery-1.jpg"
```

---

### 🖼️ Upload Product Gallery Image (Specific Variant)

**Endpoint:**  
`POST https://api.selldone.com/shops/{shop_id}/products/{product_id}/edit/upload/cover/{variant_id}`

Use this endpoint to add an image to the **gallery of a specific variant**.  
If you want the image to appear for **all variants**, use the previous endpoint without `{variant_id}`.

---

#### ✅ Path Parameter

| Parameter     | Type   | Description                        |
|---------------|--------|------------------------------------|
| `variant_id`  | string | Target variant ID (required here). |

---

#### ✅ Body (multipart/form-data)

| Field   | Type | Description                |
|---------|------|----------------------------|
| `photo` | file | **Required.** Image file. |

---

#### 🧱 File Constraints

| Constraint | Value |
|-----------|-------|
| Max size  | `3072 KB` (≈ 3 MB) |
| MIME types | `jpg`, `jpeg`, `png`, `gif`, `webp`, `svg` |

---

#### 📘 Access Requirements

Authenticated request with write access to the shop’s products (Backoffice).  
Header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
PRODUCT_ID="67890"
VARIANT_ID="abcde12345"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/products/${PRODUCT_ID}/edit/upload/cover/${VARIANT_ID}"   -H "Authorization: Bearer ${TOKEN}"   -F "photo=@/absolute/path/to/variant-image.png"
```

---

#### 📘 Access Requirements

Authenticated request with write access to Blog/Content (Backoffice).  
Header: `Authorization: Bearer YOUR_ACCESS_TOKEN`

---

#### ✅ Example Request (cURL)

```bash
TOKEN="YOUR_ACCESS_TOKEN"
SHOP_ID="12345"
CATEGORY_ID="999"

curl -X POST   "https://api.selldone.com/shops/${SHOP_ID}/blog/categories/${CATEGORY_ID}/icon"   -H "Authorization: Bearer ${TOKEN}"   -F "photo=@/absolute/path/to/category.svg"
```
