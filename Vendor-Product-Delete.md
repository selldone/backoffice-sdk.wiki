## 📌 Base API URL

```
https://api.selldone.com
```

## ❌ Remove Vendor Product

Delete a vendor-specific offer for a product in a multi-vendor marketplace. This will remove the vendor's association with the product or variant.

### `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`

---

### 🔐 Permissions

This endpoint is restricted to **marketplace owners**.
🚫 Vendors cannot delete their own offers directly through the API.

---

### 📥 Path Parameters

| Name                | Type    | Description                         |
| ------------------- | ------- | ----------------------------------- |
| `shop_id`           | integer | ID of the shop                      |
| `product_id`        | integer | ID of the product                   |
| `vendor_product_id` | integer | ID of the vendor’s product offering |

---

### ✅ Example Request

```http
DELETE /shops/123/products/456/vendors/789
```

---

### ✅ Example Response

```json
{
  "success": true,
  "message": "Vendor offer deleted successfully."
}
```

---

### ❌ Possible Errors

| Error Message                            | Reason                                             |
| ---------------------------------------- | -------------------------------------------------- |
| `Vendor product not found!`              | Invalid `vendor_product_id` or not linked          |
| `Only marketplace owner can delete this` | Token scope restriction or vendor trying to delete |

---

### 🔗 Related Endpoints

* [`[List Vendor Offers for a Product](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list) — `GET /shops/{shop_id}/products/{product_id}/vendors`
* [`[Update Vendor Offer](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
* [`[Remove Vendor Offer](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete)`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`

