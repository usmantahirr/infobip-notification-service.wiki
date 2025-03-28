# Infobip Notification Service

A TypeScript-based service for sending email and SMS notifications using Infobip's API. This service provides a simple and secure way to integrate Infobip's messaging capabilities into your applications.

## 🌟 Current Features

- 📧 **Email Notifications**

  - Send emails with file attachments
  - HTML content support
  - File type validation
  - Size restrictions (2MB)

- 📱 **SMS Notifications**

  - Text message support
  - Phone number validation
  - Simple payload structure

- 🔒 **Security**

  - API key authentication
  - Rate limiting
  - Input validation
  - Security headers
  - CORS configuration

- 📝 **Documentation**
  - OpenAPI/Swagger documentation
  - Request/Response examples
  - Error handling guide

## 🚀 Quick Start

1. Install the package:

   ```bash
   npm install infobip-notification-service
   ```

2. Initialize the client:

   ```javascript
   const { NotificationService } = require("infobip-notification-service");

   const client = new NotificationService({
     apiKey: "YOUR_API_KEY",
     baseUrl: "YOUR_BASE_URL",
   });
   ```

3. Send notifications:

   ```javascript
   // Send SMS
   await client.sendSMS({
     recipient: "+1234567890",
     message: "Your verification code is: 123456",
   });

   // Send Email
   await client.sendEmail({
     recipient: "user@example.com",
     subject: "Welcome",
     message: "Welcome to our platform!",
   });
   ```

## 📚 Documentation

- [Architecture Overview](Architecture-Overview) - System design and components
- [API Documentation](API-Documentation) - API endpoints and usage
- [Deployment Guide](Deployment-Guide) - Deployment instructions
- [Contributing Guidelines](Contributing-Guidelines) - How to contribute
- [FAQ](FAQ) - Frequently asked questions

## 🛠️ Tech Stack

### Current

- **Runtime**: Node.js with TypeScript
- **Framework**: Express.js
- **Validation**: Zod
- **Documentation**: OpenAPI/Swagger
- **Logging**: Winston
- **Security**: Helmet, CORS
- **API**: Infobip

### Planned

- Message Queue (Redis/Bull)
- Database (PostgreSQL)
- Monitoring (Prometheus/Grafana)
- Testing (Jest)

## 🔧 Configuration

Create a `.env` file with your configuration:

```env
# Application
NODE_ENV=development
PORT=3000

# Infobip
INFOBIP_API_KEY=your_api_key
INFOBIP_BASE_URL=your_base_url
INFOBIP_SENDER_EMAIL=your_verified_sender_email
INFOBIP_SENDER_NUMBER=your_sender_number

# Rate Limiting
RATE_LIMIT_WINDOW=60000
RATE_LIMIT_MAX_REQUESTS=100
```

## 📦 Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/usmantahirr/infobip-notification-service.git
   cd infobip-notification-service
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up environment:

   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

4. Start the service:
   ```bash
   npm run dev
   ```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](Contributing-Guidelines) for details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- [GitHub Issues](https://github.com/usmantahirr/infobip-notification-service/issues)
- [Documentation](Home)
- [API Reference](API-Documentation)
- Email: support@your-domain.com

## 🙏 Acknowledgments

- Infobip for providing the messaging API
- Express.js for the web framework
- TypeScript for type safety
- Zod for runtime type validation
- All contributors to this project

## 🔄 Planned Improvements

### High Priority

- Message queue integration for reliable delivery
- Database integration for notification tracking
- Enhanced error handling and retries

### Medium Priority

- Caching layer for rate limiting
- Health check endpoints
- Metrics collection

### Low Priority

- Advanced monitoring
- A/B testing capabilities
- Analytics dashboard

---

<div align="center">
  <p>Built with ❤️ by Usman Tahir</p>
  <p>Last updated: March 2025</p>
</div>
