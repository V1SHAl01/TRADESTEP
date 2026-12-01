# TRADESTEP

A beginner-first trading education and paper-trading website prototype.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

   ```bash
   npm install
   npm start
   ```

5. Open http://localhost:3000

## Included

- Responsive landing page
- Demo sign-up and login flow
- Learning dashboard and course modules
- Knowledge-check quizzes
- India and US example instrument lists
- Virtual buy/sell practice
- Portfolio and order history
- Demo support request inbox
- Browser-local demo profile persistence

## Important limitations

This is an educational prototype, not a production financial service.

- No real orders are placed.
- Prices are illustrative and are not live quotes.
- The US examples are quoted in USD but the simple demo wallet is denominated in INR; no FX conversion is performed.
- Demo account information is stored in browser localStorage. The demo password is not stored or verified. Do not use real passwords or sensitive personal data.
- The support form records requests in the current browser only. It does not contact a real support team.
- No broker, exchange, payment, KYC, demat, or real-money integration is included.
- Before production use, replace the demo account flow with secure server-side authentication, a database, session management, input validation, rate limiting, audit logs, privacy/security controls, and professional security review.
- Any future live trading feature requires appropriate broker integration, eligibility checks, and legal/regulatory review in every supported jurisdiction. Do not unlock live trading based only on profits.

## Deployment

The project can be deployed to a Node.js hosting provider that supports Express. Set the start command to `npm start`. The host will provide the public URL after deployment. You must create/authorize the hosting account and complete the deployment; this project does not contain hosting credentials.
