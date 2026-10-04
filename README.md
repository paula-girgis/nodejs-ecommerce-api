# Node.js E-commerce API

An e-commerce backend source project using Node.js, Express, MongoDB/Mongoose and JWT. This repository preserves the supplied project code. The upload was prepared on 4 October 2026; functional repairs are deferred at the owner's request.

## Implemented modules

- Account registration, email activation, login and password recovery.
- JWT authentication and administrator authorization middleware.
- Category, subcategory, brand and product endpoints.
- Cloudinary image upload integration.
- User shopping carts and coupon administration.
- Joi request validation, product pagination and field selection.
- A sanitized Postman collection for exploring the endpoints.

The supplied project is a backend API. It does not include a storefront, checkout, orders or payment processing.

## Local setup

1. Install Node.js and MongoDB, or configure a MongoDB Atlas database.
2. Run `npm ci`.
3. Copy `.env.example` to `.env` and fill in your own JWT, email and Cloudinary settings.
4. The intended entry point is `node index.js` after the issues below are corrected.

The original entry point reads lowercase `port`. The example includes both `PORT` and `port` so the current code's configuration is explicit. Email activation links currently target `http://localhost:3000`.

## API groups

| Prefix | Purpose |
| --- | --- |
| `/auth` | Registration, activation, login, password recovery |
| `/category` | Categories and nested subcategories |
| `/subcategory` | Subcategories |
| `/brand` | Brands |
| `/product` | Products and catalog queries |
| `/cart` | User cart |
| `/coupon` | Coupon administration |

Import `ecommerce.postman_collection.json` into Postman, set `baseUrl`, and paste your own login JWT into the `token` variable. Original database dumps and exported authentication tokens are deliberately excluded.

## Current status and known issues

**Source uploaded; application behavior has not been verified. Do not deploy this snapshot as a production service.**

The initial review found:

- The auth-router import in `src/app.router.js` contains a trailing space, which prevents module loading.
- Some handlers pass status options to `next()` rather than the `Error` constructor, so HTTP statuses are incorrect.
- Validation has a misspelled `abortEarly` option and its ObjectId helper returns `true` instead of the validated ID.
- Cart update/removal use `findByIdAndUpdate` with a filter object; the update handler also lacks a response.
- Password reset must bind a reset code to its email, enforce expiration and await session invalidation.
- Upload file filtering, image cleanup, some ownership comparisons and model references need correction.
- The server starts without awaiting a successful database connection.
- There is no working automated test suite. `npm test` is the original placeholder script.
- The original lockfile's dependency audit reported 17 findings (1 critical, 11 high, 2 moderate, 3 low) on 4 October 2026. Dependency updates and regression tests are deferred.

## Privacy and source notes

Real environment files, user/database exports, JWTs, dependencies and local upload paths are excluded from this repository. Use your own service credentials. Existing training/example code and email-template attribution remain in the source; review the configured sender before sending real mail.
