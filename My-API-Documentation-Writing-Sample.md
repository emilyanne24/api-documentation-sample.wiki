# Introduction
The Stripe Balance API endpoint allows you to retrieve the current balance of your Stripe account. The balance includes both available and pending amounts, broken down by currency. This information is useful for tracking the financial state of your Stripe account and understanding which funds are ready for payout.

## Accessing the Stripe API
To interact with the Stripe API, use the following Base URL: https://api.stripe.com

## Authentication
A bearer token API Key is required for authentication. The token can be obtained from: https://dashboard.stripe.com/apikeys.
To include the key in your request, add the following header:
```
Bearer **YOUR_API_KEY**.
```
Make sure to replace 'YOUR_API_KEY' with your actual API Key.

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







