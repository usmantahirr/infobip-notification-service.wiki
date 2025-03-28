# Infobip Notification Service

A robust TypeScript-based service for sending email and SMS notifications using Infobip's API. This service provides a simple and secure way to integrate Infobip's messaging capabilities into your applications.

## 🌟 Features

- 📧 **Email Notifications**

  - Send emails with file attachments
  - HTML content support
  - Template-based emails
  - Multiple recipients

- 📱 **SMS Notifications**

  - Bulk SMS sending
  - Delivery status tracking
  - Scheduled messages
  - Unicode support

- 💬 **WhatsApp Integration**

  - Template messages
  - Media attachments
  - Interactive messages
  - Business API support

- 🔒 **Security & Reliability**

  - API key authentication
  - Rate limiting
  - Input validation
  - Error handling
  - Retry mechanisms

- 📊 **Monitoring & Analytics**
  - Request logging
  - Delivery tracking
  - Performance metrics
  - Error reporting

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

- **Backend Framework**: Express.js with TypeScript
- **Message Service**: Infobip API
- **Database**: PostgreSQL
- **Caching**: Redis
- **Testing**: Jest
- **Documentation**: OpenAPI/Swagger
- **Monitoring**: OpenTelemetry
- **Logging**: Winston

## 🔧 Configuration

Create a `.env` file with your configuration:

```env
NODE_ENV=development
PORT=3000
INFOBIP_API_KEY=your_api_key
INFOBIP_BASE_URL=your_base_url
DATABASE_URL=your_database_url
REDIS_URL=your_redis_url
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

---

<div align="center">
  <p>Built with ❤️ by Usman Tahir</p>
  <p>Last updated: March 2024</p>
</div>
