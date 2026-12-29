---
title: Errors and other HTTP response codes
excerpt: >-
  HTTP response codes for troubleshooting: declines, invalid data, network
  problems, and more.
deprecated: false
hidden: false
metadata:
  robots: index
---
## Overview

Conventional HTTP response codes indicate the success or failure of an API request.

Responses are grouped into standard classes:

* Successful responses (200 – 299)
* Redirection messages (300 – 399)
* Client error responses (400 – 499)
* Server error responses (500 – 599)

## Standard Error Response Body

When an error occurs, the DigiTax UAE API returns a standardized JSON error envelope:

```json
{
  "code": "400",
  "message": "invalid tax category code",
  "metadata": {
    "field": "items[0].tax_category_code",
    "details": "Tax category 'X' is not valid in UAE PINT-AE specification."
  }
}
```

---

## DigiTax API HTTP Response Status Codes

For the interactive DigiTax UAE API, these are the primary HTTP response codes:

* **200 OK**: Request succeeded.
* **201 Created**: Resource created successfully.
* **400 Bad Request**: Request payload validation failed.
* **401 Unauthorized**: Authentication failed (missing or invalid `X-API-Key`).
* **403 Forbidden**: Authenticated business lacks permissions for this operation.
* **404 Not Found**: Resource or endpoint path not found.
* **409 Conflict**: Duplicate unique constraint (e.g., a `trader_invoice_number` or `item_code` your business has already used, or a party with the same country and TIN).
* **412 Precondition Failed**: Business logic precondition not met.
* **429 Too Many Requests**: Rate limit exceeded.
* **500 Internal Server Error**: Internal server issue.
* **503 Service Unavailable**: Temporary maintenance or downtime.

---

## Further Context and Action Points

### Successful Responses

| HTTP Status Code | Scenario in DigiTax API | Action |
| :--- | :--- | :--- |
| **200 OK** | Typical for successful **GET** and **PUT** requests | Use the API response data as needed |
| **201 Created** | Typical for successful **POST** creation requests | Use the newly created entity response |

### Client Error Responses

| HTTP Status Code | Scenario in DigiTax API | Context & Action |
| :--- | :--- | :--- |
| **400 Bad Request** | Schema or field validation failed | **Examples**: Invalid tax category code, missing mandatory address fields (`city_name`, `street_name`), invalid TRN format.<br/>**Action**: Fix the request body against the schema and retry. |
| **401 Unauthorized** | Missing, expired, or invalid API Key | Returned when `X-API-Key` header is missing or inactive (`{"message": "bad credentials"}`).<br/>**Action**: Verify your API Key from the DigiTax dashboard. |
| **403 Forbidden** | Insufficient permissions | The API Key does not have rights to access this branch or resource. |
| **404 Not Found** | Resource or route not found | **Action**: Check the URL path and ID parameter. |
| **409 Conflict** | Unique constraint violation | **Example**: `trader_invoice_number` must be unique within your business, across invoices, credit notes, self-billed invoices and self-billed credit notes. Items and parties have unique fields too.<br/>**Action**: Check whether the existing record is the one you meant to create before you send a new value. See **Duplicate numbers and safe retries** below. |
| **412 Precondition Failed** | Business state precondition failed | **Example**: In credit notes, `items sent are more than those in the original invoice`.<br/>**Action**: Verify that references to the original document match before issuing the credit note. |
| **429 Too Many Requests** | Rate limit quota reached | **Action**: Back off and retry requests with exponential backoff. |
| **5XX Server Errors** | Service interruption or upstream error | **Action**: Check DigiTax status advisories or reach out to [support@namiri.tech](mailto:support@namiri.tech). |

---

## Duplicate numbers and safe retries

There is no `Idempotency-Key` header. Instead, each record has fields that must be unique within your business. Repeating a request with the same values returns **409 Conflict** and does not create a second record.

| Record | Unique fields in the request | `message` in the 409 response | `metadata` in the 409 response |
| :--- | :--- | :--- | :--- |
| Invoices, credit notes and their self-billed versions | `trader_invoice_number` | `trader_invoice_number has already been used` | `trader_invoice_number`, `existing_invoice_id` |
| Items | `item_code` | `item_code has already been used` | Not returned |
| Parties | `address.country_code` and `tax_identification_number` (TIN) together | `party already exists` | Not returned |

### Invoices and credit notes

`trader_invoice_number` must be unique across invoices, credit notes, self-billed invoices and self-billed credit notes. Always send a non-empty number.

```json
{
  "message": "trader_invoice_number has already been used",
  "code": "409",
  "metadata": {
    "trader_invoice_number": "ACME-INV-2026-0042",
    "existing_invoice_id": "invoice_01KPWG8DW1CQBNYS34ZX7QG51T"
  }
}
```

If two requests with the same number arrive at almost the same moment, `metadata` may be missing. Send the request again to get it.

A document whose `overall_status` is `FAILED` keeps its number. Issue the corrected document with a new `trader_invoice_number`.

### Items

`POST /items` returns this when another item already has the same `item_code`:

```json
{
  "message": "item_code has already been used",
  "code": "409"
}
```

`PUT /items/{item_id}` returns the same response if you add an `item_code` that another item already has.

`item_code` is optional. Without one, repeating the request creates a second item, so send an `item_code` if you may need to retry.

The response does not include the existing item's ID. To find it, page through `GET /items` and match on `item_code`.

### Parties

`POST /parties` returns this when a party with the same `address.country_code` and `tax_identification_number` already exists:

```json
{
  "message": "party already exists",
  "code": "409"
}
```

The same TIN in a different country is a different party. `tax_registration_number` (TRN) is not part of the check.

The response does not include the existing party's ID. To find it, page through `GET /parties` and match on both fields.

The detailed endpoints, such as `POST /detailed-invoices`, do not return a 409 for an item or party that already exists. An existing item is updated with the details you send. An existing party is reused, and its saved name, address and contact details do not change.

### After a timeout or a 5XX error

For parties, and for items that have an `item_code`, send the same request again. A **409 Conflict** means the record already exists. For an item without an `item_code`, check `GET /items` before you retry.

For invoices and credit notes, the document may have been created. Send the same request again with the **same** `trader_invoice_number`:

| Response | Meaning | Action |
| :--- | :--- | :--- |
| **201 Created** | The first attempt was not saved | Use the new document |
| **409 Conflict** | The number is already in use | Fetch `existing_invoice_id` from the endpoint for its document type, such as `GET /invoices/{invoice_id}`, and check that it matches your request |
| Timeout or **5XX** | Still unknown | Wait, then retry with increasing delays |

Do not switch to a new number after a timeout, because that can create a second document.

The **Invoice Status Changed** callback also carries both `id` and `trader_invoice_number`, so you can match it to your request. Not receiving a callback does not prove that the document is missing.
