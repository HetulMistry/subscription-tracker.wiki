# Glossary
Relevant source files
- [.env.example](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/.env.example)
- [app.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js)
- [config/arcjet.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js)
- [config/nodemailer.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js)
- [config/upstash.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/upstash.js)
- [controllers/subscription.controller.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/subscription.controller.js)
- [controllers/workflow.controller.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js)
- [middlewares/arcjet.middleware.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js)
- [middlewares/error.middleware.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/error.middleware.js)
- [models/subscription.model.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js)
- [models/user.model.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/user.model.js)
- [package.json](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json)
- [utils/email-template.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js)

This page provides definitions for codebase-specific terms, architectural concepts, and third-party integrations used within the Subscription Tracker. It serves as a reference for onboarding engineers to understand the domain language and how it maps to specific code entities.

## Domain Concepts

### Subscription Lifecycle

The state and timing of a user's recurring payment.

- **Renewal Date**: The calculated date when the next payment is due. It is automatically generated if not provided, based on the `frequency` (daily, weekly, monthly, yearly) [models/subscription.model.js70-81](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L70-L81)
- **Status**: The current state of the subscription. Possible values include `active`, `inactive`, `canceled`, `pending`, and `expired`[models/subscription.model.js35-39](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L35-L39)
- **Expiration**: A subscription is automatically marked as `expired` during a pre-save hook if the `renewalDate` is in the past [models/subscription.model.js83-84](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L83-L84)

### Reminders

Automated notifications sent to users before their subscription renews. The system follows a fixed schedule of `[7, 5, 2, 1]` days before the `renewalDate`[controllers/workflow.controller.js8](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L8-L8)

## Technical Terms & Integrations

### Arcjet

A security layer used as middleware to protect API routes.

- **Shield**: WAF-like protection against common attacks [config/arcjet.js9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L9-L9)
- **Bot Detection**: Identifies and blocks automated agents, while allowing search engines [config/arcjet.js10-13](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L10-L13)
- **Token Bucket**: A rate-limiting algorithm. The system is configured with a capacity of 10 and a refill rate of 5 every 10 seconds [config/arcjet.js14-19](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L14-L19)

### Upstash Workflow

A durable execution engine used to manage long-running subscription reminders.

- **Workflow Client**: The interface used to trigger new workflows upon subscription creation [controllers/subscription.controller.js22-31](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/subscription.controller.js#L22-L31)
- **Context (context.run / context.sleepUntil)**: Upstash-specific methods to ensure steps are idempotent and the execution can pause for days without consuming server resources [controllers/workflow.controller.js36-44](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L36-L44)

### Brevo (formerly Sendinblue)

The SMTP provider used for dispatching reminder emails. Configuration involves a `transporter` using host `smtp-relay.brevo.com` on port 587 [config/nodemailer.js13-20](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L13-L20)

## Code Entity Mapping

The following diagrams illustrate the relationship between natural language concepts and the specific classes, functions, and files that implement them.

### Subscription Creation & Workflow Trigger

This diagram shows how a "Subscription Creation" request maps to the database and the asynchronous workflow engine.

[Flowchart Diagram]

**Sources:**[controllers/subscription.controller.js5-43](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/subscription.controller.js#L5-L43)[models/subscription.model.js3-68](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L3-L68)[app.js29](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L29-L29)

### Security & Request Filtering

This diagram maps "Security Protection" to the specific middleware and configuration entities.

[Flowchart Diagram]

**Sources:**[middlewares/arcjet.middleware.js3-36](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L3-L36)[config/arcjet.js4-21](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L4-L21)[app.js25](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L25-L25)

## Key Abbreviations

| Abbreviation | Full Term | Context in Codebase |
| --- | --- | --- |
| **JWT** | JSON Web Token | Used for stateless authentication via the `authorize` middleware. |
| **WAF** | Web Application Firewall | Implemented via Arcjet's `shield` rule [config/arcjet.js9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L9-L9) |
| **SMTP** | Simple Mail Transfer Protocol | Used by `nodemailer` to connect to Brevo [config/nodemailer.js13-14](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L13-L14) |
| **ESM** | ECMAScript Modules | The module system used (`"type": "module"`) allowing `import/export`[package.json5](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json#L5-L5) |

## Implementation Reference Table

| Concept | File Pointer | Key Function/Variable |
| --- | --- | --- |
| **Global Error Handling** | [middlewares/error.middleware.js1-37](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/error.middleware.js#L1-L37) | `errorMiddleware` |
| **Database Connection** | [database/mongodb.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/database/mongodb.js) | `connectDb` |
| **Email Dispatch** | [utils/send-email.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js) | `sendReminderEmail` |
| **Workflow Entry Point** | [controllers/workflow.controller.js10-33](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L10-L33) | `sendReminders` |
| **Rate Limit Config** | [config/arcjet.js14-19](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L14-L19) | `tokenBucket` |
| **Subscription Schema** | [models/subscription.model.js3-68](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L3-L68) | `subscriptionSchema` |

**Sources:**[app.js1-61](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/app.js#L1-L61)[package.json1-37](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/package.json#L1-L37)[middlewares/arcjet.middleware.js1-38](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/arcjet.middleware.js#L1-L38)[controllers/subscription.controller.js1-167](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/subscription.controller.js#L1-L167)[config/nodemailer.js1-47](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L1-L47)[config/arcjet.js1-23](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/arcjet.js#L1-L23)[middlewares/error.middleware.js1-37](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/middlewares/error.middleware.js#L1-L37)[models/subscription.model.js1-88](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/subscription.model.js#L1-L88)[controllers/workflow.controller.js1-57](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L1-L57)[models/user.model.js1-30](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/models/user.model.js#L1-L30)