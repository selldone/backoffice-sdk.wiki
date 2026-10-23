# Vendor Product Delete

Delete a vendor-specific offer for a product in a multi-vendor marketplace. This removes the vendor's association with
the product or variant; the product itself and other vendors' offers are not affected.

> **Base URL:** `https://api.selldone.com`
> **Auth header:** `Authorization: Bearer YOUR_ACCESS_TOKEN`

## Endpoint

```
DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}
```

SDK URL builder: `window.API.DELETE_PRODUCT_VENDOR(...)`.

## Permissions

This endpoint is restricted to **marketplace owners**: the token needs the `backoffice:product:write` scope and access
to the shop's **Marketplace** permission region. Vendors cannot delete their own offers through this API.

## Path parameters

| Name | Type | Description |
|---|---|---|
| `shop_id` | integer | ID of the shop. |
| `product_id` | integer | ID of the product. |
| `vendor_product_id` | integer | ID of the vendor's product offering. |

## Example request

```http
DELETE https://api.selldone.com/shops/123/products/456/vendors/789
Authorization: Bearer YOUR_ACCESS_TOKEN
```

## Example response

```json
{
  "success": true,
  "message": "Vendor offer deleted successfully."
}
```

## Possible errors

| Error message | Reason |
|---|---|
| `Vendor product not found!` | Invalid `vendor_product_id`, or it is not linked to this product. |
| `Only marketplace owner can delete this` | Token scope restriction, or a vendor tried to delete the offer. |

## Related endpoints

- [Vendor Products List](Vendor-Products-List): `GET /shops/{shop_id}/products/{product_id}/vendors`
- [Vendor Product Add](Vendor-Product-Add): `POST /shops/{shop_id}/products/{product_id}/vendors`
- [Vendor Product Update](Vendor-Product-Update): `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
