# Book a Cab API

## Overview
Use the Book a Cab API to create a new ride booking by sending passenger and pickup details via an HTTP `POST` request.

## Endpoint
```http
POST https://citycabs.in
```

## Request Body Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `pickup_location` | string | Yes | Address where the driver picks up the rider. |
| `promo_code` | string | No | Discount code applied to the ride. Defaults to `NONE`. |
| `passenger_count` | integer | Yes | Number of riders booking the cab. |
| `need_ac` | boolean | No | Turns air conditioning on or off. Defaults to `true`. |

## Example Request

```json
{
  "pickup_location": "BKC Mumbai",
  "promo_code": "FIRST50",
  "passenger_count": 2,
  "need_ac": true
}
```

## Responses & Error Codes

| Status Code | Meaning | Description |
| :--- | :--- | :--- |
| `201 Created` | Success | The cab booking was successfully created. |
| `400 Bad Request` | Client Error | The required `pickup_location` field is missing or invalid. |
| `404 Not Found` | Not Found | No cabs are available in the requested zone. |

