# Dazli

Dazli is a premium Iraqi delivery and multi-service mobile web app serving five districts of Dhi Qar province.

## Run & Operate

*   **Customer App**: `pnpm -F @dazli/app dev` (Port 22828)
*   **Courier Portal**: `pnpm -F @dazli/courier dev` (Port 18374)
*   **Admin Dashboard**: `pnpm -F @dazli/admin dev` (Port 25308)
*   **API Server**: `pnpm -F @dazli/api-server dev` (Port 8080)
*   **Build all**: `pnpm run build`
*   **Typecheck all**: `pnpm run typecheck`
*   **Codegen**: `pnpm run generate:db` (Drizzle ORM)
*   **DB Push**: `pnpm run db:push`
*   **Environment Variables**: Refer to `artifacts/api-server/.env.example` for required API server variables, and `artifacts/dazli/.env.example` for frontend variables. Key variables include `ZAINCASH_MSISDN`, `ZAINCASH_KEY`, `ZAINCASH_MERCHANT_ID`, `OTPIQ_API_KEY`, `SESSION_SECRET`, `FIREBASE_SERVICE_ACCOUNT` (for FCM).

## Stack

*   **Frontend**: React + Vite
*   **Backend**: Express.js (Node.js)
*   **Database**: PostgreSQL (Drizzle ORM)
*   **Validation**: Zod (_Populate as you build_)
*   **Build Tool**: pnpm

## Where things live

*   **Customer App**: `artifacts/dazli/`
*   **Courier Portal**: `artifacts/dazli-courier/`
*   **Admin Dashboard**: `artifacts/dazli-admin/`
*   **API Server**: `artifacts/api-server/`
*   **Database Schema**: `lib/db/src/schema/`
*   **Security Middleware**: `artifacts/api-server/src/middleware/security.ts`
*   **Crypto Utilities**: `artifacts/api-server/src/lib/crypto.ts`
*   **Device ID Generation**: `lib/deviceId.ts`
*   **WebSocket Hub**: `lib/wsHub.ts`
*   **FCM Hooks**: `useFCM.ts` (in frontend apps)

## Architecture decisions

*   **3-App Split**: Separate React+Vite applications for Customer, Courier, and Admin to optimize performance and maintainability for distinct user roles.
*   **Arabic RTL First**: Designed with Arabic RTL as the default, offering English LTR toggle, reflecting the primary user base.
*   **Map Technologies**: Utilizes MapLibre GL JS with OpenFreeMap for immersive tracking and Leaflet.js for order placement with dynamic district centering, balancing detail and flexibility.
*   **OTP System Migration**: Fully transitioned from Firebase Phone Auth to OTPIQ for SMS/WhatsApp OTPs, centralizing authentication logic and improving regional SMS delivery.
*   **Real-time Communication**: Switched from SSE to Socket.io for all real-time order updates, enabling more granular control via user and driver-type specific rooms.
*   **Multi-District Geo-fencing**: Implemented Haversine formula for precise user district detection and service filtering based on seeded Dhi Qar district coordinates.

## Product

*   **Core Services**: Delivery (packages, medication, shopping), Ride-hailing (TukTuk, Taxi, Intercity lines), Doctor appointments, Garage tickets, Home Maintenance.
*   **User Roles**: Customer, Courier, Admin, Vendor (Store owner), Technician.
*   **Admin Capabilities**: Full management of orders, stores, couriers, pricing, jobs, doctors, garages, offers, user registrations, wallet top-ups, and maintenance requests.
*   **Vendor Portal**: Allows store owners to manage store info, products, and stories via a dedicated login.
*   **Wallet System**: Supports top-ups (ZainCash, bank transfer receipt upload) and withdrawals with referral bonuses and admin approval workflows.
*   **Subscription Model**: Couriers, TukTuk, Taxi, Doctors, and Stores operate on a subscription basis, configurable by the admin.
*   **AI Customer Support**: OpenAI streaming chatbot for customer inquiries, with conversation history.
*   **PWA Support**: All three frontend applications are Progressive Web Apps for offline-first capabilities and improved user experience.

## User preferences

*   I prefer simple language.
*   I like functional programming.
*   I want iterative development.
*   Ask before making major changes.
*   I prefer detailed explanations.
*   Do not make changes to the `lib/db` folder.
*   Do not make changes to the `artifacts/dazli-admin` folder except for bug fixes or explicit feature requests.

## Gotchas

*   **Admin PIN**: The admin PIN `6842` is required for sensitive operations. The default PIN for accessing admin features in the customer app is `1122`.
*   **OTP Encryption**: OTP codes are AES-256-GCM encrypted at rest; ensure `SESSION_SECRET` is properly set.
*   **Referral Bonus**: Signup bonus is only credited after the *first delivered* order and is device-locked to prevent abuse.
*   **Security Configuration**: All security features (rate limiting, Helmet, XSS sanitizer, SQL injection detector, input length guard, suspicious request blocker, CORS hardening) are critical; do not disable or modify without careful consideration.
*   **ZainCash Integration**: Requires specific environment variables (`ZAINCASH_MSISDN`, `ZAINCASH_KEY`, `ZAINCASH_MERCHANT_ID`) for live mode.

## Pointers

*   **Drizzle ORM Documentation**: [https://orm.drizzle.team/docs/overview](https://orm.drizzle.team/docs/overview)
*   **MapLibre GL JS Documentation**: [https://maplibre.org/maplibre-gl-js/docs/](https://maplibre.org/maplibre-gl-js/docs/)
*   **Leaflet.js Documentation**: [https://leafletjs.com/reference.html](https://leafletjs.com/reference.html)
*   **Socket.io Documentation**: [https://socket.io/docs/v4/](https://socket.io/docs/v4/)
*   **Express.js Documentation**: [https://expressjs.com/](https://expressjs.com/)
*   **OpenAI API Documentation**: [https://platform.openai.com/docs/api-reference](https://platform.openai.com/docs/api-reference)
*   **Google Fonts (Almarai, Cairo, Tajawal)**: [https://fonts.google.com/](https://fonts.google.com/)