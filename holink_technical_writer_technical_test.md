# Test 2: Feature and API Documentation

## Scenario

You are a technical writer at HoLink. A developer has just released the upgrade plan feature and sent you the Postman collection and the Jira ticket for it (see [Materials](#materials)).

* **Primary readers:** Web and mobile developers who will integrate these endpoints.
* **Secondary readers:** The product team, who need to understand the feature's business rules.

> **Note:** The feature, prices, and data in Test 2 are a fictional scenario for this test and do not reflect HoLink's actual system.

---

## Task

Write documentation for the upgrade plan feature and its endpoints. Structure, template, and format are up to you. Cover only the upgrade plan feature and the endpoints in the Materials.

### What to Submit

One PDF file containing:
1. **Documentation** for the feature and endpoints.
2. **Questions for the developer:** A list of questions you would ask the developer, if any.
3. **A short note (max. ½ page):** Who you consider the readers, why you chose this structure, and any assumptions you made.

---

## Materials

### Postman Collection: HoLink Billing API

#### Global Request Headers
All requests use these headers:

| Key | Value |
| :--- | :--- |
| `Authorization` | `Bearer {{token}}` |
| `Content-Type` | `application/json` |

---

### 1. Get Plans

* **Method & Endpoint:** `GET {{base_url}}/v1/plans`
* **Description:** List of available plans.

#### Response (`200 OK`)

```json
{
  "data": [
    {
      "plan_id": "pro_monthly",
      "price": 1000,
      "currency": "USD",
      "interval": "month"
    },
    {
      "plan_id": "pro_annual",
      "price": 9600,
      "currency": "USD",
      "interval": "year"
    }
  ]
}
```

---

### 2. Get Current Subscription

* **Method & Endpoint:** `GET {{base_url}}/v1/subscriptions/current`
* **Description:** Subscription of the logged-in user.

#### Response (`200 OK`)

```json
{
  "subscription_id": "sub_1042",
  "status": "active",
  "plan_id": "pro_monthly",
  "current_period_end": 1793174400
}
```

---

### 3. Upgrade Subscription

* **Method & Endpoint:** `POST {{base_url}}/v1/subscriptions/upgrade`
* **Description:** Upgrade the user's plan to `pro_annual`.

#### Additional Header

| Key | Value |
| :--- | :--- |
| `Idempotency-Key` | `{{idempotency_key}}` |

#### Request Body (`raw`, `JSON`)

```json
{
  "plan_id": "pro_annual",
  "payment_method": "card",
  "payment_token": "tok_8f2a91"
}
```

#### Responses

##### Example 1: Success (`200 OK`)

```json
{
  "subscription_id": "sub_1042",
  "status": "active",
  "plan_id": "pro_annual",
  "amount": 9600,
  "currency": "USD",
  "credit_applied": 300,
  "current_period_end": 1823932800,
  "created_at": "2026-10-19T08:00:00Z",
  "action_url": null
}
```

##### Example 2: 3DS Authentication Required (`200 OK`)

```json
{
  "subscription_id": "sub_1043",
  "status": "requires_action",
  "plan_id": "pro_annual",
  "amount": 9600,
  "currency": "USD",
  "credit_applied": 0,
  "current_period_end": 1823932800,
  "created_at": "2026-10-19T08:00:00Z",
  "action_url": "https://pay.example.com/3ds/sub_1043"
}
```

##### Error Responses
* **`402 Payment Required`** — *(no body saved)*
* **`409 Conflict`** — *(no body saved)*