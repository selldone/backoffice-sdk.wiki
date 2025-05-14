# Selldone Backoffice API

Welcome to the official documentation for the **Selldone Backoffice API** — your gateway to building powerful integrations and tools for managing shops, products, orders, and more inside the Selldone ecosystem.

---

## 📘 Start Here

👉 [**Fast Start Guide**](Fast-Start) — Learn how to get an access token, fetch products, update a product, and make your first authenticated API request in under 5 minutes.

---

## 📂 Core Guides

- 🔐 [**Access Token**](Access-Token) — Understand how to authenticate using ERP Bridge, OAuth2, or Personal Tokens.
- 📦 [**Fetch Products List**](Fetch-Products-List) — Retrieve product data using filters, pagination, and search options.
- 📝 [**Edit Product**](Edit-Product) — Update product details using flexible and secure field-based logic.


---

## 🔄 Related Vendor Product Endpoints

If you're running a **multi-vendor marketplace**, keep in mind that certain product fields — such as **price**, **inventory (quantity)**, **variant availability**, and **lead time** — are **vendor-specific**.

This means the global `Edit Product` endpoint does **not** affect how each vendor offers the product individually.
To manage vendor-specific data, you must use the following endpoints:

---

### 🛠 Vendor Management Endpoints

* [`List Vendor Offers for a Product`](https://github.com/selldone/backoffice-sdk/wiki/vendor-products-list) — `GET /shops/{shop_id}/products/{product_id}/vendors`
  Fetch a paginated list of all vendor-specific offerings for a product.

* [`Add Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-add) — `POST /shops/{shop_id}/products/{product_id}/vendors`
  Assign a vendor to a product (and optionally to a specific variant), setting initial price, quantity, and lead time.

* [`Update Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-update) — `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
  Modify the price, quantity, availability, discount, or variant association of an existing vendor offer.

* [`Remove Vendor Offer`](https://github.com/selldone/backoffice-sdk/wiki/vendor-product-delete) — `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}`
  Detach a vendor from a product or variant.

---

### 🧠 Why This Matters

Each vendor in a marketplace may:

* Set different prices and discounts
* Hold their own inventory
* Offer specific variants only
* Define different shipping lead times

This separation ensures accurate inventory tracking, pricing flexibility, and support for vendor-managed fulfillment systems.


---

## 🔧 Advanced Topics (coming soon)

- 📄 Managing Orders
- 📈 Custom Reports via API
- 🧠 AI Automation Hooks
- 🧰 ERP and CRM integrations
- 🌐 Webhooks and Callback Listeners

