# KHAIBAR STORE SYSTEM

Independent repository for the Khaibar digital store. This project is intentionally isolated from the Qayyum Library and its repositories, databases, credentials, and deployment.

## Current stage
Static Persian RTL demo storefront. It supports local demo-order creation, local tracking, category filters, and CSV export. Demo records are stored in the browser's localStorage only.

## Safety / production boundary
- No real payments are enabled.
- No supplier account credentials or customer secrets belong in this repository.
- No supplier API integration is claimed until official merchant documentation and access are verified.
- Prices and stock remain unlisted until confirmed from supplier sources.
- A demo order is not sent to Pooori, Zeus Shop, PUBG, or any other supplier.
- Real payment onboarding and financial account ownership must be handled by an eligible adult/guardian and the relevant provider.

## Planned architecture
1. Static storefront (this repository).
2. Separate server-side API and database, with secrets stored only in server environment variables.
3. Server-side payment verification with an approved Iranian payment provider.
4. Supplier adapters for Pooori, Zeus Shop, and other suppliers only where official merchant APIs/webhooks are available.
5. Admin order review and audit log.
6. Customer order status based only on trusted payment/supplier confirmations.

## Deploy
The GitHub Actions workflow attempts to enable GitHub Pages and publish the root directory on each push to main. The first deployment still depends on the repository's Pages permissions and GitHub account settings.
