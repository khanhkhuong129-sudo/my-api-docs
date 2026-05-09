# Trading - Derivative# Derivative

### Authentication requirements

All routes under `/oapi/accounts/:accountId/orders/derivative` require `Authorization: Bearer <access_token>`.

Use the `access_token` and `otp_token` returned by [`POST /oapi/auth/gen-secret-key/derivative`](/phs-openapi-documents/authentication/derivative.md).

`GET` requests require the Bearer token only.

`POST`, `PUT`, and `DELETE` requests also require these headers:

* `x-lang: vi`
* `x-via: K`
* `x-otp-token: <otp_token>`

In sandbox, use the exact fixture OTP token: `2c897da51e69cd6f3a0701884ed706ac`.

### Place order

`POST /oapi/accounts/:accountId/orders/derivative`

Places a new derivative order for an account.

#### Required path parameters

* `accountId` — Trading account ID.

#### Required body parameters

* `instrument` — Instrument code. Example: `41BAG4000`
* `qty` — Order quantity. Example: `1`
* `side` — Order side. Example: `buy`
* `type` — Order type. Example: `LO`
* `limitPrice` — Limit price. Example: `1802`
* `timetype` — Time-in-force type. Example: `T`

#### Response fields

* `s` (`string`) — Request status. Example: `ok`
* `d.orderid` (`string`) — Created order ID.

#### cURL

{% code title="Create derivative order" %}

```bash
curl -X POST "$BASE_URL/oapi/accounts/$ACCOUNT_ID/orders/derivative" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-lang: vi" \
  -H "x-via: K" \
  -H "x-otp-token: $OTP_TOKEN" \
  -d '{
    "instrument": "41BAG4000",
    "qty": 1,
    "side": "buy",
    "type": "LO",
    "limitPrice": 1802,
    "timetype": "T"
  }'
```

{% endcode %}

#### Example response

{% code title="Create response" %}

```json
{
    "s": "ok",
    "d": {
        "orderid": "8000180326000220"
    }
}
```

{% endcode %}

### Update order

`PUT /oapi/accounts/:accountId/orders/derivative/:orderId`

Updates quantity and limit price for an existing derivative order.

#### Required path parameters

* `accountId` — Trading account ID.
* `orderId` — Order ID to update.

#### Required body parameters

* `qty` — Updated order quantity. Example: `1`
* `limitPrice` — Updated limit price. Example: `1802`

#### cURL

{% code title="Update derivative order" %}

```bash
curl -X PUT "$BASE_URL/oapi/accounts/$ACCOUNT_ID/orders/derivative/$ORDER_ID" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-lang: vi" \
  -H "x-via: K" \
  -H "x-otp-token: $OTP_TOKEN" \
  -d '{
    "qty": 1,
    "limitPrice": 1802
  }'
```

{% endcode %}

#### Example response

{% code title="Update response" %}

```json
{
    "s": "ok"
}
```

{% endcode %}

### Cancel order

`DELETE /oapi/accounts/:accountId/orders/derivative/:orderId?timeType=T&isbuyin=N&otp=e176078d1876e71a856f968b8864da22`

Cancels an existing derivative order.

#### Required path parameters

* `accountId` — Trading account ID.
* `orderId` — Order ID to cancel.

#### Required query parameters

* `timeType` — Time-in-force type. Example: `T`
* `isbuyin` — Buy-in flag. Example: `N`
* `otp` — OTP value passed in the query string. Example: `e176078d1876e71a856f968b8864da22`

#### Example body

* `qty` — Quantity used in the provided request example. Example: `1`
* `limitPrice` — Limit price used in the provided request example. Example: `1802`

#### cURL

{% code title="Cancel derivative order" %}

```bash
curl -X DELETE "$BASE_URL/oapi/accounts/$ACCOUNT_ID/orders/derivative/$ORDER_ID?timeType=T&isbuyin=N&otp=e176078d1876e71a856f968b8864da22" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-lang: vi" \
  -H "x-via: K" \
  -H "x-otp-token: $OTP_TOKEN" \
  -d '{
    "qty": 1,
    "limitPrice": 1802
  }'
```

{% endcode %}

#### Example response

{% code title="Cancel response" %}

```json
{
    "s": "ok"
}
```

{% endcode %}

{% hint style="info" %}
Replace `BASE_URL`, `ACCOUNT_ID`, `ACCESS_TOKEN`, `OTP_TOKEN`, and `ORDER_ID` with your values.
{% endhint %}


---

# Agent Instructions: Querying This Documentation

If you need additional information that is not directly available in this page, you can query the documentation dynamically by asking a question.

Perform an HTTP GET request on the current page URL with the `ask` query parameter:

```
GET https://phs-3.gitbook.io/phs-openapi-documents/trading/derivative.md?ask=<question>
```

The question should be specific, self-contained, and written in natural language.
The response will contain a direct answer to the question and relevant excerpts and sources from the documentation.

Use this mechanism when the answer is not explicitly present in the current page, you need clarification or additional context, or you want to retrieve related documentation sections.
