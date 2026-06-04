# Security Layer
Relevant source files
- [config/arcjet.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js)
- [controllers/user.controller.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js)
- [middlewares/arcjet.middleware.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js)
- [middlewares/auth.middleware.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js)

The Subscription Tracker API employs a multi-layered security strategy to protect against common web vulnerabilities, automated bot traffic, and unauthorized data access. The system is divided into two primary concerns: **Request-Level Protection** (via Arcjet) and **Identity-Level Authentication** (via JWT).

### Architecture Overview

The security stack operates as a series of Express middlewares. Every incoming request must first pass through the Arcjet security shield before reaching the authentication layer. This ensures that malicious traffic or rate-limited clients are rejected before the application spends resources verifying cryptographic tokens or querying the database.

#### Security Pipeline Flow

[Flowchart Diagram]

**Sources:**[middlewares/arcjet.middleware.js3-36](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L3-L36)[middlewares/auth.middleware.js5-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L5-L35)

---

### Request-Level Protection (Arcjet)

The system uses [Arcjet](https://arcjet.com/) to provide a Web Application Firewall (WAF) and bot detection capabilities. This layer is configured in `config/arcjet.js` and enforced via `middlewares/arcjet.middleware.js`.

The Arcjet integration provides three critical protections:

1. **Shield (WAF):** Detects and blocks common attacks like SQL injection and Cross-Site Scripting (XSS) [config/arcjet.js9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L9-L9)
2. **Bot Detection:** Identifies automated traffic while allowing verified search engines [config/arcjet.js10-13](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L10-L13)
3. **Rate Limiting:** Implements a token-bucket algorithm with a capacity of 10 tokens and a refill rate of 5 tokens every 10 seconds [config/arcjet.js14-19](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L14-L19)

The middleware is designed to be "fail-open," meaning if the Arcjet service itself encounters an error, the request is allowed to proceed to avoid service disruption [middlewares/arcjet.middleware.js32-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L32-L35)

For detailed configuration on exclusion logic and IP extraction, see **[Arcjet Security Middleware](/HetulMistry/subscription-tracker/4.1-arcjet-security-middleware)**.

**Sources:**[config/arcjet.js4-21](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L4-L21)[middlewares/arcjet.middleware.js12-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L12-L35)

---

### Identity-Level Authentication (JWT)

Once a request is deemed safe by the infrastructure layer, the `authorize` middleware in `middlewares/auth.middleware.js` verifies the identity of the requester.

This layer handles:

- **Token Extraction:** Retrieving the `Bearer` token from the `Authorization` header [middlewares/auth.middleware.js9-10](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L9-L10)
- **Verification:** Validating the token against the `JWT_SECRET`[middlewares/auth.middleware.js17](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L17-L17)
- **Context Population:** Fetching the user from MongoDB (excluding the password field) and attaching it to `req.user` for use in downstream controllers [middlewares/auth.middleware.js19-26](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L19-L26)

If the token is missing, expired, or the associated user no longer exists, the middleware terminates the request with a `401 Unauthorized` status [middlewares/auth.middleware.js12-15](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L12-L15)

For details on token verification and user lookup, see **[JWT Authentication Middleware](/HetulMistry/subscription-tracker/4.2-jwt-authentication-middleware)**.

**Sources:**[middlewares/auth.middleware.js5-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L5-L35)[controllers/user.controller.js17](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L17-L17)

---

### Security Entity Mapping

The following diagram bridges the conceptual security layers to the specific functions and files implemented in the codebase.

[Flowchart Diagram]

**Sources:**[config/arcjet.js4-21](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L4-L21)[middlewares/arcjet.middleware.js13-20](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L13-L20)[middlewares/auth.middleware.js17-19](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L17-L19)[controllers/user.controller.js1-2](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L1-L2)