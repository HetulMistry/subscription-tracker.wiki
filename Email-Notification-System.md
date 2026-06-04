# Email Notification System
Relevant source files
- [config/nodemailer.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js)
- [controllers/workflow.controller.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js)
- [utils/email-template.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js)
- [utils/send-email.js](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js)

The Email Notification System is responsible for dispatching automated renewal reminders to users. It integrates with the Brevo SMTP relay and is triggered by the Upstash Workflow engine to ensure reliable, scheduled delivery of HTML-formatted notifications at specific intervals before a subscription's renewal date.

## SMTP Configuration

The system uses `nodemailer` as the primary transport library, configured to communicate with the Brevo (formerly Sendinblue) SMTP relay. The configuration is centralized in `config/nodemailer.js` and includes specific timeouts and diagnostic logging to ensure reliability in cloud environments like Render.

### Transporter Settings

The `transporter` object is initialized with the following parameters:

| Parameter | Value | Description |
| --- | --- | --- |
| **Host** | `smtp-relay.brevo.com` | Brevo SMTP endpoint [config/nodemailer.js14](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L14-L14) |
| **Port** | `587` | Standard SMTP port for STARTTLS [config/nodemailer.js15](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L15-L15) |
| **Secure** | `false` | Uses STARTTLS rather than implicit SSL [config/nodemailer.js16](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L16-L16) |
| **Authentication** | `BREVO_LOGIN`, `BREVO_SMTP_KEY` | Credentials loaded from environment [config/nodemailer.js17-20](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L17-L20) |
| **Timeouts** | 5s - 10s | Short timeouts to prevent hanging processes [config/nodemailer.js23-25](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L23-L25) |

### Health Checks

The system provides a `verifyTransporter` function that wraps `transporter.verify()`. This is used to validate the connection to the SMTP server during the email dispatch sequence [config/nodemailer.js32-44](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L32-L44)

**Sources:**

- [config/nodemailer.js13-30](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L13-L30)
- [config/nodemailer.js32-44](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L32-L44)

---

## Email Dispatch Pipeline

The dispatch pipeline bridges the gap between the asynchronous workflow engine and the SMTP relay. It handles data formatting, template selection, and error logging.

### The `sendReminderEmail` Utility

Defined in `utils/send-email.js`, this function is the primary entry point for sending notifications. It performs the following steps:

1. **Validation**: Ensures recipient email and template type are provided [utils/send-email.js9](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L9-L9)
2. **Template Lookup**: Matches the `type` parameter against the `emailTemplates` array [utils/send-email.js11](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L11-L11)
3. **Data Preparation**: Formats subscription data (e.g., using `dayjs` for dates) into a `mailInfo` object [utils/send-email.js15-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L15-L22)
4. **Generation**: Calls the template's generator functions to produce the final HTML and Subject line [utils/send-email.js24-25](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L24-L25)
5. **Execution**: Performs a pre-send verification before calling `transporter.sendMail()`[utils/send-email.js38-47](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L38-L47)

### Email Workflow Integration

The following diagram illustrates how the `sendReminders` workflow interacts with the email utility and the SMTP transporter.

**Email Pipeline Flow**

[Flowchart Diagram]

**Sources:**

- [utils/send-email.js8-59](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L8-L59)
- [controllers/workflow.controller.js47-57](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L47-L57)

---

## Email Templates

The system supports four specific reminder intervals defined in `utils/email-template.js`. All templates share a common responsive HTML layout generated by the `generateEmailTemplate` function.

### Reminder Intervals

The `emailTemplates` array defines the logic for different stages of the renewal cycle:

| Label | Subject Line Prefix | Days Left |
| --- | --- | --- |
| `7 days before reminder` | 📅 Reminder: Your... | 7 |
| `5 days before reminder` | ⏳ ...Renews in 5 Days | 5 |
| `2 days before reminder` | 🚀 2 Days Left! | 2 |
| `1 days before reminder` | ⚡ Final Reminder: | 1 |

### Data Mapping

The templates expect a `mailInfo` object containing:

- `userName`: The recipient's name [utils/email-template.js2](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js#L2-L2)
- `subscriptionName`: The name of the service [utils/email-template.js3](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js#L3-L3)
- `renewalDate`: Formatted date string [utils/email-template.js4](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js#L4-L4)
- `price`: Combined string of currency, amount, and frequency [utils/send-email.js20](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L20-L20)

**Sources:**

- [utils/email-template.js1-11](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js#L1-L11)
- [utils/email-template.js69-94](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/email-template.js#L69-L94)
- [utils/send-email.js15-22](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L15-L22)

---

## Implementation Details

### Data Flow: From Model to Inbox

The following diagram maps the transformation of data from the `Subscription` model through the email generation logic.

**Data Mapping: Model to Template**

[Flowchart Diagram]

### Error Handling and Diagnostics

The system is designed to be "fail-vocal" to assist in troubleshooting:

- **Verification Logs**: `verifyTransporter` logs the status of the SMTP connection [config/nodemailer.js35](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L35-L35)
- **Detailed Error Catching**: In `sendReminderEmail`, the catch block logs the error message, code, and response from the SMTP server before re-throwing the error to the workflow engine for potential retries [utils/send-email.js50-58](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L50-L58)
- **Execution Timing**: The system logs the elapsed time for each email sent to monitor performance [utils/send-email.js49](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L49-L49)

**Sources:**

- [config/nodemailer.js32-44](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/config/nodemailer.js#L32-L44)
- [utils/send-email.js34-58](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/utils/send-email.js#L34-L58)
- [controllers/workflow.controller.js51-55](https://github.com/HetulMistry/subscription-tracker/blob/f319bd12/controllers/workflow.controller.js#L51-L55)