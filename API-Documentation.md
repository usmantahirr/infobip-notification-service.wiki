# API Documentation

## Overview

The Infobip Notification Service provides a RESTful API for sending various types of notifications. This document outlines the available endpoints, request/response formats, and authentication requirements.

## Base URL

```
https://api.your-domain.com/v1
```

## Authentication

All API requests require authentication using an API key. Include your API key in the request header:

```
Authorization: Bearer YOUR_API_KEY
```

## Rate Limiting

- 100 requests per minute per API key
- 1000 requests per hour per API key
- Rate limit headers are included in responses:
  ```
  X-RateLimit-Limit: 100
  X-RateLimit-Remaining: 95
  X-RateLimit-Reset: 1616789012
  ```

## Endpoints

### Send SMS

```http
POST /notifications/sms
Content-Type: application/json

{
  "recipient": "+1234567890",
  "message": "Your verification code is: 123456",
  "sender": "YourApp",
  "validityPeriod": 3600,
  "callbackUrl": "https://your-domain.com/webhook"
}
```

#### Response

```json
{
  "id": "notification-123",
  "status": "PENDING",
  "timestamp": "2024-03-28T12:00:00Z",
  "recipient": "+1234567890",
  "message": "Your verification code is: 123456"
}
```

### Send Email

```http
POST /notifications/email
Content-Type: multipart/form-data

{
  "recipient": "user@example.com",
  "subject": "Important Notification",
  "message": "This is an important email notification.",
  "htmlContent": "<h1>Hello</h1><p>This is HTML content</p>",
  "attachments": [
    {
      "filename": "document.pdf",
      "content": "base64_encoded_content",
      "contentType": "application/pdf"
    }
  ]
}
```

#### Response

```json
{
  "id": "notification-124",
  "status": "PENDING",
  "timestamp": "2024-03-28T12:00:00Z",
  "recipient": "user@example.com",
  "subject": "Important Notification"
}
```

### Send WhatsApp Message

```http
POST /notifications/whatsapp
Content-Type: application/json

{
  "recipient": "+1234567890",
  "message": "Hello from WhatsApp!",
  "template": "welcome_message",
  "language": "en",
  "parameters": {
    "name": "John",
    "code": "123456"
  }
}
```

#### Response

```json
{
  "id": "notification-125",
  "status": "PENDING",
  "timestamp": "2024-03-28T12:00:00Z",
  "recipient": "+1234567890",
  "template": "welcome_message"
}
```

### Get Notification Status

```http
GET /notifications/{notificationId}
```

#### Response

```json
{
  "id": "notification-123",
  "status": "DELIVERED",
  "timestamp": "2024-03-28T12:00:00Z",
  "deliveryTimestamp": "2024-03-28T12:00:05Z",
  "recipient": "+1234567890",
  "message": "Your verification code is: 123456",
  "error": null
}
```

### List Notifications

```http
GET /notifications
Query Parameters:
  - page: 1
  - limit: 20
  - status: DELIVERED
  - startDate: 2024-03-01
  - endDate: 2024-03-28
```

#### Response

```json
{
  "notifications": [
    {
      "id": "notification-123",
      "status": "DELIVERED",
      "timestamp": "2024-03-28T12:00:00Z",
      "recipient": "+1234567890",
      "message": "Your verification code is: 123456"
    }
  ],
  "pagination": {
    "total": 100,
    "page": 1,
    "limit": 20,
    "totalPages": 5
  }
}
```

## Error Responses

### 400 Bad Request

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid request parameters",
    "details": {
      "recipient": ["Invalid phone number format"]
    }
  }
}
```

### 401 Unauthorized

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or missing API key"
  }
}
```

### 429 Too Many Requests

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded",
    "retryAfter": 60
  }
}
```

### 500 Internal Server Error

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred"
  }
}
```

## Webhooks

### Notification Status Updates

The service sends webhook notifications for status updates. Configure your webhook URL in the dashboard or via API.

#### Webhook Payload

```json
{
  "event": "notification.status",
  "timestamp": "2024-03-28T12:00:00Z",
  "data": {
    "id": "notification-123",
    "status": "DELIVERED",
    "recipient": "+1234567890",
    "message": "Your verification code is: 123456",
    "deliveryTimestamp": "2024-03-28T12:00:05Z"
  }
}
```

## SDK Examples

### Node.js

```javascript
const { NotificationService } = require("infobip-notification-service");

const client = new NotificationService({
  apiKey: "YOUR_API_KEY",
  baseUrl: "https://api.your-domain.com/v1",
});

// Send SMS
await client.sendSMS({
  recipient: "+1234567890",
  message: "Your verification code is: 123456",
});

// Send Email
await client.sendEmail({
  recipient: "user@example.com",
  subject: "Important Notification",
  message: "This is an important email notification.",
});
```

### Python

```python
from infobip_notification_service import NotificationService

client = NotificationService(
    api_key='YOUR_API_KEY',
    base_url='https://api.your-domain.com/v1'
)

# Send SMS
client.send_sms(
    recipient='+1234567890',
    message='Your verification code is: 123456'
)

# Send Email
client.send_email(
    recipient='user@example.com',
    subject='Important Notification',
    message='This is an important email notification.'
)
```

---

<div align="center">
  <p>Last updated: March 2024</p>
</div>
