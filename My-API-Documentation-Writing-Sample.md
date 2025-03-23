# Balance
* **{{baseUrl}}/v1/balance**
The Balance function allows users to view their credit card balance using the **GET** operation.

## Request Example
**GET** https://api.stripe.com/v1/balance Authorization: Bearer YOUR_API_KEY

## Response Example
A successful response will return a JSON object containing the account's balance information. The example below shows a typical response:
```json
{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "gbp",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "gbp",
      "source_types": {
        "card": 0
      }
    }
  ]
}
```
## Response Codes
* 200: The request was successful, and the balance information was retrieved.
* 400: The request was invalid. This could happen if there’s an issue with the format or parameters.

## Parameters
The balance endpoint does not require any parameters.







