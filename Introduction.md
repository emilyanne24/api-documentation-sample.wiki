# 1) Introduction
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
