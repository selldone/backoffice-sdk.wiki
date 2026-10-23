# Selldone Backoffice API and SDK

![Selldone Backoffice SDK](https://raw.githubusercontent.com/selldone/backoffice-sdk/main/_doc/images/banner-backoffice-sdk.jpg)

Welcome to the documentation for the **Selldone Backoffice API** and its JavaScript client,
[`@selldone/sdk-backoffice`](https://www.npmjs.com/package/@selldone/sdk-backoffice). The Backoffice API is the admin
API of [Selldone®](https://selldone.com) Business OS. Use it to build integrations and tools that manage shops,
products, inventory, categories, vendors and more: ERP and PIM sync jobs, internal tools, or a complete custom
dashboard.

## Start here

- **Calling the REST API from a server or script?** Read the [Fast Start](Fast-Start) guide. It shows how to
  authenticate, fetch products, update a product and make your first authenticated call in about five minutes.
- **Building a browser dashboard in JavaScript or TypeScript?** Read [Getting Started](Getting-Started), then the
  [JavaScript SDK](JavaScript-SDK) reference.
- **Need a token?** See [Access Token](Access-Token) for personal tokens, OAuth2, the ERP Bridge and the full scope list.

## Core guides

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Install the SDK, configure it and make your first SDK and REST calls |
| [Fast Start](Fast-Start) | Sync and update products and inventory with the REST API |
| [Access Token](Access-Token) | Authenticate with the ERP Bridge, OAuth2 or personal tokens |
| [JavaScript SDK](JavaScript-SDK) | Every `window.$backoffice` namespace and method |
| [Rate Limits](Rate-Limits) | Request budgets and retry strategy |
| [Building a Custom Dashboard](Building-a-Custom-Dashboard) | Rebuild the full dashboard in any framework with the guideline pack |
| [FAQ](FAQ) | Common questions and troubleshooting |

## Products and catalog

| Page | Endpoint |
|---|---|
| [Fetch Products List](Fetch-Products-List) | `GET /shops/{shop_id}/products/all-admin` |
| [Edit Product](Edit-Product) | `PUT /shops/{shop_id}/products/{product_id}/edit` |
| [Edit Product's Variant](Edit-Product's-Variant) | Variant edit, price and quantity endpoints |
| [Add Images to Products/Variants](Add-Images-to-Products-Variants) | `POST /shops/{shop_id}/products/{product_id}/edit/upload/...` |
| [Upload Products Category Image](Upload-Products-Category-Image) | `POST /shops/{shop_id}/categories/{category_id}/edit/upload` |

## Vendor product management (multi-vendor marketplaces)

If you run a **multi-vendor marketplace**, some product attributes are **vendor-specific**: price, inventory
(quantity), lead time and variant availability. Editing a product with the global [Edit Product](Edit-Product)
endpoint does **not** change how each vendor lists or manages that product. To control vendor-specific data, use
these endpoints:

| Page | Endpoint | Purpose |
|---|---|---|
| [Get Vendors List](Get-Vendors-List) | `GET /shops/{shop_id}/vendors` | Retrieve all vendors of the shop. |
| [Vendor Products List](Vendor-Products-List) | `GET /shops/{shop_id}/products/{product_id}/vendors` | Retrieve all vendor-specific offers for a product. |
| [Vendor Product Add](Vendor-Product-Add) | `POST /shops/{shop_id}/products/{product_id}/vendors` | Assign a vendor to a product or variant, with price, quantity and lead time. |
| [Vendor Product Update](Vendor-Product-Update) | `PUT /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}` | Change an existing offer: price, inventory, discount and more. |
| [Vendor Product Delete](Vendor-Product-Delete) | `DELETE /shops/{shop_id}/products/{product_id}/vendors/{vendor_product_id}` | Remove a vendor's offer for a product or variant. |

This vendor-specific layer keeps stock accurate per vendor, allows flexible pricing and supports decentralized
fulfillment. Vendors independently manage what they sell, how much they stock, which variants they offer and which
delivery time they commit to, while sharing one global product listing.

These endpoints are for the **marketplace owner**. Vendors manage their own offers from a vendor panel built with the
[Vendor SDK](https://github.com/selldone/vendor-sdk/wiki).

## Planned guides

- Managing orders (until then, see the [ERP guide](https://github.com/selldone/erp) for order endpoints)
- Custom reports via API
- Automation hooks
- ERP and CRM integrations
- Webhooks and callback listeners

## Where it fits

The Backoffice SDK is the admin-side client of the Selldone open-source ecosystem. It builds on
[Selldone Core](https://github.com/selldone/core) and powers the backoffice widgets in
[Components](https://github.com/selldone/components).

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

- [Vendor SDK](https://github.com/selldone/vendor-sdk/wiki): vendor panels for multi-vendor marketplaces
- [Storefront SDK](https://github.com/selldone/storefront-sdk/wiki): the customer-facing API client
- [Components](https://github.com/selldone/components/wiki): Vue 3 storefront and backoffice components
- [ERP](https://github.com/selldone/erp): connect ERP software to Selldone orders
- [Sample Connect Provider](https://github.com/selldone/sample-connect-provider): embed your service with the Connect Bridge
- [Clone Sheet](https://github.com/selldone/clone-sheet): clone shop data into MariaDB/MySQL
- [All Selldone repositories](https://github.com/selldone)
