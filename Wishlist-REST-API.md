# Wishlist REST API

## Table of contents

| Method       | URL                                                   | Description                                         | Docs                                                          |
| ------------ | ----------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------- |
| **`POST`**   | `/rest/V1/wishlist/me/product`                        | Add product to my wishlist                          | [view](#add-product-to-my-wishlist-)                          |
| **`POST`**   | `/rest/V1/wishlist/:id/product`                       | Add product to wishlist by id                       | [view](#add-product-to-wishlist-by-id-)                       |
| **`POST`**   | `/rest/V1/wishlist/customer/:customerId/product`      | Add product to wishlist by customer id              | [view](#add-product-to-wishlist-by-customer-id-)              |
| **`GET`**    | `/rest/V1/wishlist/me`                                | Get my wishlist                                     | [view](#get-my-wishlist-)                                     |
| **`GET`**    | `/rest/V1/wishlist/:id`                               | Get wishlist by id                                  | [view](#get-wishlist-by-id-)                                  |
| **`GET`**    | `/rest/V1/wishlist/customer/:customerId`              | Get wishlist by customer id                         | [view](#get-wishlist-by-customer-id-)                         |
| **`GET`**    | `/rest/V1/wishlist/sharing/:sharingCode`              | Get wishlist by sharing code                        | [view](#get-wishlist-by-sharing-code-)                        |
| **`DELETE`** | `/rest/V1/wishlist/:id`                               | Delete wishlist by id                               | [view](#delete-wishlist-by-id-)                               |
| **`DELETE`** | `/rest/V1/wishlist/:id/item/:itemId`                  | Delete item by item id from wishlist by id          | [view](#delete-item-by-item-id-from-wishlist-by-id-)          |
| **`DELETE`** | `/rest/V1/wishlist/customer/:customerId/item/:itemId` | Delete item by item id from wishlist by customer id | [view](#delete-item-by-item-id-from-wishlist-by-customer-id-) |
| **`DELETE`** | `/rest/V1/wishlist/me/item/:itemId`                   | Delete item by item id from my wishlist             | [view](#delete-item-by-item-id-from-my-wishlist-)             |

---

## Docs

### Add product to my wishlist [↥](#wishlist-rest-api)

**Role:** Customer

**URL:** `/rest/V1/wishlist/me/product`

**Example response**

```json

```

### Add product to wishlist by id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/:id/product`

**Example response**

```json

```

### Add product to wishlist by customer id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/customer/:customerId/product`

**Example response**

```json

```

### Get my wishlist [↥](#wishlist-rest-api)

**Role:** Customer

**URL:** `/rest/V1/wishlist/me`

**Example response**

```json

```

### Get wishlist by id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/:id`

**Example response**

```json

```

### Get wishlist by customer id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/customer/:customerId`

**Example response**

```json

```

### Get wishlist by sharing code [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/sharing/:sharingCode`

**Example response**

```json

```

### Delete wishlist by id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/:id`

**Example response**

```json

```

### Delete item by item id from wishlist by id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/:id/item/:itemId`

**Example response**

```json

```

### Delete item by item id from wishlist by customer id [↥](#wishlist-rest-api)

**Role:** Admin

**URL:** `/rest/V1/wishlist/customer/:customerId/item/:itemId`

**Example response**

```json

```

### Delete item by item id from my wishlist [↥](#wishlist-rest-api)

**Role:** Customer

**URL:** `/rest/V1/wishlist/me/item/:itemId`

**Example response**

```json

```
