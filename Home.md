# Selldone Backoffice API

Welcome to the official documentation for the **Selldone Backoffice API** — your gateway to building powerful integrations and tools for managing shops, products, orders, vendors, and more within the Selldone ecosystem.

---

## 📘 Start Here

👉 Begin with the [**Fast Start Guide**](Fast-Start) to learn how to authenticate, fetch product data, update a product, and make your first authenticated API call — all in under 5 minutes.

---

## 📂 Core Guides

* 🔐 [**Access Token**](Access-Token): Learn how to authenticate using ERP Bridge, OAuth2, or Personal Tokens.
* 📦 [**Fetch Products List**](Fetch-Products-List): Retrieve product listings with filters, pagination, and search capabilities.
* 📝 [**Edit Product**](Edit-Product): Update global product details using a flexible, secure field-based structure.

---

## 🔄 Vendor Product Management (for Multi-Vendor Marketplaces)

If you're building a **multi-vendor marketplace**, keep in mind that certain product attributes — such as **price**, **inventory (quantity)**, **lead time**, and **variant availability** — are **vendor-specific**. Editing the product via the global `Edit Product` endpoint will **not** affect how each vendor lists or manages the product.
To control vendor-specific data, you must use the following endpoints:

* [`Get Vendors List`](https://github.com/selldone/backoffice-sdk/wiki/Get-Vendors-List) — `GET /shops/{shop_id}/vendors`
  Retrieve all vendors.

* [`Get Vendor Product List`](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list) — `GET /shops/{shop_id}/products/{product_id}/vendors`
  Retrieve all vendor-specific offers associated with a product.

* [`Create Vendor Product`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-add) — `POST /shops/{shop_id}/products/{product_id}/vendors`
  Assign a vendor to a product or variant, including pricing, quantity, and lead time.

* [`Update Vendor Product`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
  Modify an existing vendor-specific offer — such as price, inventory, or discount details.

* [`Delete Vendor Product`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
  Remove a vendor's offer for a product or variant.

This vendor-specific layer ensures accurate stock tracking per vendor, allows pricing flexibility, and supports decentralized fulfillment. Vendors can independently manage what they sell, how much they stock, which variants they offer, and what delivery time they commit to — all while sharing a single global product listing.

---

## 🔧 Advanced Topics (coming soon)

* 📄 Managing Orders
* 📈 Custom Reports via API
* 🧠 AI Automation Hooks
* 🧰 ERP and CRM Integrations
* 🌐 Webhooks and Callback Listeners
