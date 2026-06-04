# Database Connection
Relevant source files
- [.env.example](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/.env.example)
- [config/env.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js)
- [database/mongodb.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js)

This page describes the MongoDB connection infrastructure for the Subscription Tracker API. The application utilizes **Mongoose** as an Object Data Modeling (ODM) library to manage the lifecycle of the database connection, ensuring that the system is properly configured before handling any API requests.

## Connection Lifecycle and Validation

The database connection logic is encapsulated within `database/mongodb.js`. The process begins with environment validation and ends with a persistent connection to the MongoDB cluster.

### Startup Validation

Before attempting to connect, the module performs a critical check on the environment variables. If the `DB_URI` (the MongoDB connection string) is missing from the environment configuration, the application throws an immediate error to prevent it from running in an unstable state [database/mongodb.js4-6](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L4-L6)

### The Connection Function

The `connectDb` function is an asynchronous routine responsible for establishing the link between the Express server and the MongoDB database [database/mongodb.js8-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L8-L16)

1. **Mongoose Connect**: It calls `mongoose.connect(DB_URI)` using the URI provided via the environment configuration [database/mongodb.js10](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L10-L10)
2. **Success Logging**: Upon a successful connection, it logs the current environment mode (e.g., development or production) to the console [database/mongodb.js11](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L11-L11)
3. **Failure Handling**: If the connection fails (e.g., due to network issues or invalid credentials), the error is caught, logged, and the entire Node.js process is terminated using `process.exit(1)`[database/mongodb.js12-15](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L12-L15) This "fail-fast" approach ensures that the server does not attempt to process requests without a functional data layer.

**Sources:**

- [database/mongodb.js4-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L4-L16)
- [config/env.js8-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js#L8-L22)

---

## Architecture and Data Flow

The following diagrams illustrate how the database connection integrates with the application's configuration layer and its internal logic.

### Configuration to Connection Flow

This diagram shows how the environment variables are loaded and validated before the `connectDb` function executes.

[Flowchart Diagram]

**Sources:**

- [database/mongodb.js1-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L1-L16)
- [config/env.js1-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js#L1-L22)

### Code Entity Association

This diagram maps the natural language concepts of "Connection Management" to the specific code entities defined in the project.

[Flowchart Diagram]

**Sources:**

- [database/mongodb.js1-18](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L1-L18)
- [config/env.js8](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js#L8-L8)

---

## Configuration Reference

The connection relies on specific environment variables defined in the configuration layer.

| Variable | Source File | Description |
| --- | --- | --- |
| `DB_URI` | [.env.example3](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/.env.example#L3-L3) | The full MongoDB connection string (e.g., `mongodb+srv://...`) |
| `NODE_ENV` | [.env.example2](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/.env.example#L2-L2) | Determines which environment file is loaded (development/production) |

### Environment Loading

The `config/env.js` file uses the `dotenv` package to load variables from a file named `.env.[NODE_ENV].local`[config/env.js3](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js#L3-L3) This allows the `database/mongodb.js` module to dynamically receive the correct credentials based on the deployment environment [database/mongodb.js2](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L2-L2)

**Sources:**

- [config/env.js1-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/env.js#L1-L22)
- [database/mongodb.js1-6](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js#L1-L6)
- [.env.example1-16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/.env.example#L1-L16)