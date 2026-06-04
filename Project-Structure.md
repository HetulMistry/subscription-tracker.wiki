# Project Structure
Relevant source files
- [app.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js)
- [database/mongodb.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js)
- [eslint.config.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/eslint.config.js)
- [package.json](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json)

This page details the directory layout and architectural organization of the Subscription Tracker API. The project follows a modular, layered architecture built on the **Express.js** framework using the **ESM (ECMAScript Modules)** system.

## Architectural Overview

The codebase is organized into functional directories that separate concerns between configuration, business logic, data persistence, and middleware processing.

### Directory Layout

| Directory | Purpose |
| --- | --- |
| `config/` | Centralized configuration for environment variables and third-party services (Arcjet, Upstash, Nodemailer, Swagger). |
| `controllers/` | Request handlers that contain business logic and interact with models. |
| `database/` | Database connection logic and configuration (MongoDB/Mongoose). |
| `middlewares/` | Custom Express middleware for security, authentication, and global error handling. |
| `models/` | Mongoose schemas and data validation logic. |
| `routes/` | API route definitions and versioning, mapping endpoints to controllers. |
| `utils/` | Shared utility functions, helper classes, and email templates. |
| `public/` | Static assets, including custom CSS/JS for Swagger and the browser-based test client. |

**Sources:**

- [app.js5-14](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L5-L14)
- [app.js24-31](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L24-L31)

---

## Module System and Entry Point

The project uses the modern **ESM (ECMAScript Modules)** system, as specified by `"type": "module"` in `package.json`[package.json5](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json#L5-L5) This allows for the use of `import` and `export` statements instead of CommonJS `require`.

### Entry Point: `app.js`

The `app.js` file serves as the primary entry point and assembly layer for the application. Its responsibilities include:

1. **Server Initialization**: Instantiates the Express application and sets up the port listener [app.js16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L16-L16)[app.js53-59](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L53-L59)
2. **Global Middlewares**: Configures standard middlewares like `cors`, `json` parsing, `cookie-parser`, and static file serving [app.js20-24](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L20-L24)
3. **Security Integration**: Mounts the `arcjetMiddleware` globally to protect all incoming requests [app.js25](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L25-L25)
4. **Routing**: Mounts domain-specific routers (Auth, Users, Subscriptions, Workflows) under the `/api/v1` namespace [app.js27-31](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L27-L31)
5. **Documentation**: Serves the Swagger UI at `/api-docs/v1/`[app.js32-40](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L32-L40)
6. **Database Connection**: Triggers the MongoDB connection via `connectDb()` when the server starts [app.js58](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L58-L58)

**Sources:**

- [app.js1-61](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L1-L61)
- [package.json5-9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json#L5-L9)

---

## Data Flow and Component Interaction

The following diagram illustrates how a request flows through the project structure, from the entry point to the data layer.

### Request Pipeline Flow

[Flowchart Diagram]

**Sources:**

- [app.js20-31](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L20-L31)
- [app.js42](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L42-L42)
- [database/mongodb.js8-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L8-L16)

---

## Folder Details

### `config/`

Contains service-specific configurations. By centralizing these, the application ensures that environment variables are validated and shared consistently across modules. Key files include `env.js` for environment validation and `arcjet.js` for security rules.

### `routes/` and `controllers/`

The application implements a strict separation between routing and logic.

- **Routes**: Define the HTTP methods and paths. They apply specific middleware (like `authorize`) before passing the request to a controller.
- **Controllers**: Contain the actual logic for processing the request, interacting with the database, and returning responses.

### `database/`

Encapsulates the connection logic. The `mongodb.js` file uses `mongoose.connect()` to establish a connection to the URI provided in the environment variables [database/mongodb.js8-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L8-L16) It also handles connection errors by terminating the process to prevent the app from running in an unstable state [database/mongodb.js14](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L14-L14)

### `public/`

Used for serving static files. This includes `test.html`, which provides a UI for interacting with the API, and custom styling for the Swagger documentation [app.js24](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L24-L24)[app.js36-37](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L36-L37)

### Component Mapping

The following diagram bridges the conceptual folders to specific code entities within the project.

[Flowchart Diagram]

**Sources:**

- [app.js7-14](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L7-L14)
- [app.js25](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L25-L25)
- [app.js42](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L42-L42)
- [database/mongodb.js1-18](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L1-L18)