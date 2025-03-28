# Frequently Asked Questions (FAQ)

## General Questions

### What is the Infobip Notification Service?

The Infobip Notification Service is a robust TypeScript-based service for sending various types of notifications (SMS, Email, WhatsApp) using Infobip's API. It provides a simple and secure way to integrate Infobip's messaging capabilities into your applications.

### What are the main features?

- 📧 Email notifications with file attachments
- 📱 SMS notifications
- 💬 WhatsApp messaging
- 🔒 Input validation using Zod
- 📝 OpenAPI/Swagger documentation
- 🚦 Rate limiting
- 📊 Request logging
- 🔍 Error handling and monitoring

### What are the system requirements?

- Node.js v14 or higher
- npm or yarn
- An Infobip account with API credentials
- Redis (for rate limiting and caching)
- PostgreSQL (for data storage)

## Technical Questions

### How do I get started with the service?

1. Clone the repository:

   ```bash
   git clone https://github.com/usmantahirr/infobip-notification-service.git
   cd infobip-notification-service
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure environment variables:

   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

4. Start the service:
   ```bash
   npm run dev
   ```

### How do I send an SMS notification?

```javascript
const { NotificationService } = require("infobip-notification-service");

const client = new NotificationService({
  apiKey: "YOUR_API_KEY",
  baseUrl: "YOUR_BASE_URL",
});

await client.sendSMS({
  recipient: "+1234567890",
  message: "Your verification code is: 123456",
});
```

### How do I send an email with attachments?

```javascript
await client.sendEmail({
  recipient: "user@example.com",
  subject: "Important Document",
  message: "Please find the attached document.",
  attachments: [
    {
      filename: "document.pdf",
      content: "base64_encoded_content",
      contentType: "application/pdf",
    },
  ],
});
```

### What file types are supported for email attachments?

- PDF (.pdf)
- Word documents (.doc, .docx)
- Images (.jpg, .jpeg, .png)
- Maximum file size: 2MB per attachment

## Configuration Questions

### How do I configure rate limiting?

In your `.env` file:

```env
RATE_LIMIT_WINDOW=60000  # 1 minute in milliseconds
RATE_LIMIT_MAX_REQUESTS=100
```

### How do I set up webhooks for delivery status?

1. Configure webhook URL in your environment:

   ```env
   WEBHOOK_URL=https://your-domain.com/webhook
   ```

2. Implement webhook endpoint:
   ```javascript
   app.post("/webhook", async (req, res) => {
     const { event, data } = req.body;
     if (event === "notification.status") {
       // Handle status update
       console.log(`Notification ${data.id} status: ${data.status}`);
     }
     res.status(200).send();
   });
   ```

## Deployment Questions

### How do I deploy to production?

See our [Deployment Guide](Deployment-Guide) for detailed instructions. The basic steps are:

1. Build the application:

   ```bash
   npm run build
   ```

2. Deploy using Docker:
   ```bash
   docker build -t infobip-notification-service:latest .
   docker run -d -p 3000:3000 infobip-notification-service:latest
   ```

### What monitoring tools are recommended?

- Application monitoring: OpenTelemetry
- Logging: Winston
- Metrics: Prometheus
- Alerting: Grafana

## Troubleshooting

### What should I do if notifications aren't being delivered?

1. Check the logs:

   ```bash
   docker logs notification-service
   ```

2. Verify API credentials:

   ```bash
   curl -X GET https://api.infobip.com/account/1/api-keys \
     -H "Authorization: Bearer YOUR_API_KEY"
   ```

3. Check rate limits:
   ```bash
   curl -X GET http://localhost:3000/health/rate-limits
   ```

### How do I handle failed notifications?

The service implements automatic retries with exponential backoff:

```javascript
const retryConfig = {
  maxRetries: 3,
  initialDelay: 1000,
  maxDelay: 10000,
};
```

Failed notifications are logged and can be retried manually through the API.

## Security Questions

### How are API keys stored?

- API keys are stored securely in environment variables
- Never commit API keys to version control
- Use secret management services in production

### What security measures are in place?

- Rate limiting
- Input validation
- HTTPS encryption
- API key authentication
- Request logging
- Error handling

## Integration Questions

### How do I integrate with my existing application?

1. Install the package:

   ```bash
   npm install infobip-notification-service
   ```

2. Import and initialize:

   ```javascript
   const { NotificationService } = require("infobip-notification-service");

   const client = new NotificationService({
     apiKey: process.env.INFOBIP_API_KEY,
     baseUrl: process.env.INFOBIP_BASE_URL,
   });
   ```

3. Use the service:

   ```javascript
   // Send SMS
   await client.sendSMS({
     recipient: "+1234567890",
     message: "Hello from your app!",
   });

   // Send Email
   await client.sendEmail({
     recipient: "user@example.com",
     subject: "Welcome",
     message: "Welcome to our platform!",
   });
   ```

### What SDKs are available?

Currently available SDKs:

- Node.js
- Python
- Java (coming soon)
- Go (coming soon)

## Support

### Where can I get help?

- [GitHub Issues](https://github.com/usmantahirr/infobip-notification-service/issues)
- [Documentation](Home)
- [API Reference](API-Documentation)
- Email: support@your-domain.com

### How do I report a bug?

1. Check existing issues
2. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Environment details

---

<div align="center">
  <p>Last updated: March 2024</p>
</div>
