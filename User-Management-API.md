# User Management API
Relevant source files
- [controllers/user.controller.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js)
- [middlewares/auth.middleware.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js)
- [routes/user.routes.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js)

The User Management API provides a set of RESTful endpoints to manage user profiles within the Subscription Tracker system. It handles standard CRUD (Create, Read, Update, Delete) operations, ensuring data integrity through Mongoose models and security via JWT-based authorization.

## API Overview

The user routes are defined in `userRouter` and prefixed under the `/api/v1/users` namespace [routes/user.routes.js11-141](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L11-L141) Access to most endpoints is restricted by the `authorize` middleware, which validates the request's Bearer token [middlewares/auth.middleware.js5-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L5-L35)

### Request Pipeline Flow

The following diagram illustrates how a request moves from the route definition to the controller logic, passing through security guards.

**User Request Flow Architecture**

[Flowchart Diagram]

Sources: [routes/user.routes.js27-139](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L27-L139)[controllers/user.controller.js1-89](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L1-L89)[middlewares/auth.middleware.js5-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L5-L35)

## Endpoint Specifications

### 1. Get All Users

- **Endpoint**: `GET /api/v1/users`
- **Auth Required**: Yes (`authorize`) [routes/user.routes.js27](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L27-L27)
- **Implementation**: Calls `User.find()` to retrieve every document in the collection [controllers/user.controller.js5](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L5-L5)
- **Response**: Returns a JSON object with `success: true` and an array of user objects [controllers/user.controller.js6-9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L6-L9)

### 2. Get User by ID

- **Endpoint**: `GET /api/v1/users/:id`
- **Auth Required**: Yes (`authorize`) [routes/user.routes.js52](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L52-L52)
- **Security**: Explicitly excludes the password field using `.select("-password")`[controllers/user.controller.js17](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L17-L17)
- **Error Handling**: If the ID does not exist, it throws a 404 error with the message "User not found" [controllers/user.controller.js19-23](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L19-L23)

### 3. Create User

- **Endpoint**: `POST /api/v1/users`
- **Auth Required**: No [routes/user.routes.js81](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L81-L81)
- **Implementation**: Instantiates a new `User` model with `name`, `email`, and `password` from `req.body` and calls `.save()`[controllers/user.controller.js36-38](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L36-L38)
- **Response**: Returns 201 Created on success [controllers/user.controller.js39](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L39-L39)

### 4. Update User

- **Endpoint**: `PUT /api/v1/users/:id`
- **Auth Required**: Yes (`authorize`) [routes/user.routes.js115](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L115-L115)
- **Logic**:

- Dynamically builds an `updateFields` object to avoid overwriting fields with `undefined`[controllers/user.controller.js51-54](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L51-L54)
- Uses `findByIdAndUpdate` with `{ new: true, runValidators: true }` to return the modified document and enforce schema validation [controllers/user.controller.js55-58](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L55-L58)
- **Security**: Excludes password from the returned document [controllers/user.controller.js59](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L59-L59)

### 5. Delete User

- **Endpoint**: `DELETE /api/v1/users/:id`
- **Auth Required**: Yes (`authorize`) [routes/user.routes.js139](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L139-L139)
- **Implementation**: Executes `findByIdAndDelete`[controllers/user.controller.js76](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L76-L76)
- **Error Handling**: Throws a 404 error if the user record is not found [controllers/user.controller.js77-81](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L77-L81)

Sources: [routes/user.routes.js1-141](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/routes/user.routes.js#L1-L141)[controllers/user.controller.js1-90](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L1-L90)

## Security and Data Privacy

### Password Exclusion

The API enforces strict data privacy by ensuring password hashes are never leaked in read or update operations. This is handled via the Mongoose `.select("-password")` projection.

**Data Sanitization Map**

[Flowchart Diagram]

Sources: [controllers/user.controller.js17](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L17-L17)[controllers/user.controller.js59](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L59-L59)

### Authorization Guard

The `authorize` middleware acts as a gatekeeper for the User API. It performs the following steps:

1. Extracts the Bearer token from the `Authorization` header [middlewares/auth.middleware.js9-10](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L9-L10)
2. Verifies the token using `jwt.verify` and the `JWT_SECRET`[middlewares/auth.middleware.js17](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L17-L17)
3. Fetches the user from the database to ensure the account still exists [middlewares/auth.middleware.js19](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L19-L19)
4. Attaches the user object to `req.user` for downstream use in controllers [middlewares/auth.middleware.js26](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L26-L26)

Sources: [middlewares/auth.middleware.js5-35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L5-L35)

## Error Handling

The User Management API utilizes a centralized error handling pattern. Controllers are wrapped in `try-catch` blocks that pass exceptions to the `next()` function [controllers/user.controller.js11-87](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L11-L87)

| Condition | Status Code | Error Message | Source |
| --- | --- | --- | --- |
| Missing/Invalid Token | 401 | "Unauthorized" | `authorize` middleware |
| User Not Found | 404 | "User not found" | `getUser`, `updateUser`, `deleteUser` |
| Validation Failure | 400 (via Global Handler) | Varies (e.g., "Invalid email") | Mongoose Schema |

Sources: [controllers/user.controller.js20-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/user.controller.js#L20-L22)[middlewares/auth.middleware.js12-15](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L12-L15)[middlewares/auth.middleware.js21-24](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/auth.middleware.js#L21-L24)