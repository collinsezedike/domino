# Issues

## 1. Core Protocol Features (The MVP Sprint)

- Middleware Logic: Scoped issues to create the basic HTTP 402 interceptor for Node.js. This will detect a "payment required" state and return the correct Stellar headers (address, amount, network).
- Asset Support: Building the logic to accept USDC and XLM payments specifically, ensuring the server can verify a transaction on the Stellar Horizon API before releasing the requested data.
- Client-Side Handlers: Creating a simple JavaScript Intercepter that a browser or AI agent can use to automatically detect a 402 error and prompt a wallet for payment.

## 2. Documentation & Standard Setting (The Onboarding Sprint)

- Protocol Specification: Writing the initial Stellar x402 technical spec so other developers understand exactly how the headers should be formatted.
- "Hello World" Boilerplate: A scoped issue for a contributor to build an Express server that is protected by an x402 payment gate.
- API Reference: Setting up the initial documentation site (Docusaurus or GitBook) to house the implementation guides.

## 3. Testing & Validation (The Stability Sprint)

- Mock Horizon Server: Building a testing utility that simulates the Stellar network so contributors can test x402 payments without needing real testnet XLM.
- Header Validation Tests: Issues focused on unit testing the payment verification logic to ensure the server doesn't accidentally release data for free or for the wrong amount.
