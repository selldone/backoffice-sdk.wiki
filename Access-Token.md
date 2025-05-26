## 🔐 Getting Your Access Token in Selldone

To access Selldone's Backoffice API, you need a valid access token. Depending on your use case (internal tools, integrations, or public apps), there are different methods to generate and manage your tokens.

---

### 1. 🔑 Personal Access Token (Not Recommended)

* **Best for:** Internal tools, admin usage.
* **Steps:**

  1. Go to the [[Developer Panel](https://selldone.com/developer/access)](https://selldone.com/developer/access).
  2. Generate a new Personal Access Token.
* **⚠️ Warning:** This token gives access to *all shops* under your account. Not safe for 3rd-party integrations.

---

### 2. 🔐 OAuth2 Access Token (Advanced)

* **Best for:** Third-party applications that require user authorization.
* **Steps:**

  1. Visit [[OAuth Client Panel](https://selldone.com/developer/access)](https://selldone.com/developer/access).
  2. Create a new OAuth2 client.
  3. Follow the standard OAuth2 flow to obtain access and refresh tokens.

---

### 3. 🪄 ERP Bridge (Recommended ✅✅✅)

* **Best for:** Direct API integrations for inventory, ERP, or fulfillment tools.
* **Steps:**

  1. Share the following link with the shop owner:

```
https://selldone.com/auth/erp?scopes[]=selldone:identification&scopes[]=backoffice:shop:read&scopes[]=backoffice:product:read&scopes[]=backoffice:product:write&scopes[]=backoffice:category:read
```


![](https://github.com/selldone/erp/blob/master/_doc/select-shop.png)

2. They will select the shop and receive a copyable token.

* **💡 Tip:** You can customize the link to request additional scopes (see below).
* **Docs:** [[GitHub: ERP Auth](https://github.com/selldone/erp)](https://github.com/selldone/erp)

---

### 4. 🔌 Connect Bridge (Advanced)

* **Best for:** Fully integrated Selldone apps with built-in auth (like Stripe Connect).
* **No token copy/paste required!**
* **Docs:** [[Sample Connect Provider](https://github.com/selldone/sample-connect-provider)](https://github.com/selldone/sample-connect-provider)

---

## 📚 Full List of Scopes

Here’s a comprehensive list of scopes you can include in your access link to define permissions:

| Scope                               | Description                   |
| ----------------------------------- | ----------------------------- |
| backoffice\:order\:read             | Read orders                   |
| backoffice\:order\:write            | Modify orders                 |
| backoffice\:support-tickets         | Access support tickets        |
| backoffice\:shop\:read              | Read shop details             |
| backoffice\:shop\:write             | Modify shop details           |
| backoffice\:shop\:add               | Add a new shop                |
| backoffice\:shop\:delete            | Delete a shop                 |
| backoffice\:giftcard\:write         | Create/edit gift cards        |
| backoffice\:giftcard\:read          | Read gift cards               |
| backoffice\:faq\:write              | Create/edit FAQ entries       |
| backoffice\:faq\:read               | Read FAQ entries              |
| backoffice\:category\:write         | Create/edit categories        |
| backoffice\:category\:read          | Read categories               |
| backoffice\:product\:write          | Create/edit products          |
| backoffice\:product\:read           | Read products                 |
| backoffice\:report\:read            | Read reports                  |
| backoffice\:finance\:write          | Manage financial records      |
| backoffice\:finance\:read           | Read financial records        |
| backoffice\:page\:write             | Create/edit pages             |
| backoffice\:page\:read              | Read pages                    |
| backoffice\:logistic\:write         | Manage logistics              |
| backoffice\:logistic\:read          | Read logistics details        |
| backoffice\:staff\:write            | Manage staff accounts         |
| backoffice\:staff\:read             | Read staff details            |
| backoffice\:business-profile\:write | Edit business profile         |
| backoffice\:business-profile\:read  | Read business profile         |
| backoffice\:discount-code\:write    | Manage discount codes         |
| backoffice\:discount-code\:read     | Read discount codes           |
| backoffice\:wallet\:write           | Manage user wallets/accounts  |
| backoffice\:wallet\:read            | Read user wallets/accounts    |
| backoffice\:notifications           | Access notifications          |
| backoffice\:coupon\:write           | Manage coupons                |
| backoffice\:coupon\:read            | Read coupons                  |
| backoffice\:offer\:write            | Manage offers                 |
| backoffice\:offer\:read             | Read offers                   |
| backoffice\:cashback\:write         | Manage cashback programs      |
| backoffice\:cashback\:read          | Read cashback programs        |
| backoffice\:lottery\:write          | Manage lottery programs       |
| backoffice\:lottery\:read           | Read lottery programs         |
| backoffice\:community\:write        | Manage community posts        |
| backoffice\:community\:read         | Read community posts          |
| backoffice\:customer\:write         | Manage customer data          |
| backoffice\:customer\:read          | Read customer data            |
| backoffice\:ribbon\:write           | Manage ribbons                |
| backoffice\:ribbon\:read            | Read ribbons                  |
| backoffice\:ai\:write               | Manage AI settings            |
| backoffice\:ai\:read                | Read AI settings              |
| backoffice\:vendor-payment\:write   | Manage vendor payments        |
| backoffice\:vendor-payment\:read    | Read vendor payments          |
| backoffice\:company\:write          | Manage company data           |
| backoffice\:company\:read           | Read company data             |
| backoffice\:note\:write             | Manage notes                  |
| backoffice\:note\:read              | Read notes                    |
| backoffice\:affiliate\:write        | Manage affiliates             |
| backoffice\:affiliate\:read         | Read affiliates               |
| backoffice\:print\:write            | Manage print-related settings |
| backoffice\:print\:read             | Read print-related settings   |
| backoffice\:reviews\:write          | Manage reviews                |
| backoffice\:reviews\:read           | Read reviews                  |
| backoffice\:property-set\:write     | Manage property sets          |


### Vendor Panel Scopes
Scope | Description
-- | --
vendor-read | Grants read access to vendors and their related assets within the vendor panel.
vendor-write | Grants write access to vendors and their related assets within the vendor panel.



---

You can include any of these scopes as query parameters in the ERP Bridge link like this:

```
https://selldone.com/auth/erp?scopes[]=backoffice:order:read&scopes[]=backoffice:product:write
```

🛡️ The more specific your scope list, the safer and more secure your integration will be.

---

Need help building your access link? Reach out to Selldone Support or visit our [[Developer GitHub](https://github.com/selldone)](https://github.com/selldone) for working samples.