# API Documentation

## Overview

The Infobip Notification Service provides RESTful APIs for sending email and SMS notifications. All endpoints require authentication using an API key.

## Authentication

All API requests require an API key to be included in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

## Rate Limiting

- Rate limit: 100 requests per minute
- Rate limit headers are included in responses:
  - `X-RateLimit-Limit`: Maximum requests per window
  - `X-RateLimit-Remaining`: Remaining requests in current window
  - `X-RateLimit-Reset`: Time when the rate limit window resets

## Endpoints

### Send Email

```http
POST /api/v1/notifications/email
```

#### Request Body

```json
{
  "recipient": "user@example.com",
  "subject": "Welcome Email",
  "message": "Welcome to our platform!",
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
  "success": true,
  "messageId": "123456789",
  "timestamp": "2025-03-20T10:00:00Z"
}
```

#### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email address",
    "details": {
      "recipient": ["Invalid email format"]
    }
  }
}
```

### Send SMS

```http
POST /api/v1/notifications/sms
```

#### Request Body

```json
{
  "recipient": "+1234567890",
  "message": "Your verification code is: 123456"
}
```

#### Response

```json
{
  "success": true,
  "messageId": "123456789",
  "timestamp": "2025-03-20T10:00:00Z"
}
```

#### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid phone number",
    "details": {
      "recipient": ["Invalid phone number format"]
    }
  }
}
```

## Error Codes

| Code                   | Description                |
| ---------------------- | -------------------------- |
| `VALIDATION_ERROR`     | Request validation failed  |
| `AUTHENTICATION_ERROR` | Invalid or missing API key |
| `RATE_LIMIT_ERROR`     | Rate limit exceeded        |
| `INFOBIP_ERROR`        | Error from Infobip API     |
| `INTERNAL_ERROR`       | Internal server error      |

## Request Validation

### Email Validation

- Recipient must be a valid email address
- Subject is required and max 100 characters
- Message is required
- Attachments:
  - Max file size: 2MB
  - Allowed types: PDF, DOC, DOCX, JPG, PNG
  - Max 5 attachments per request

### SMS Validation

- Recipient must be a valid phone number with country code
- Message is required and max 160 characters
- No special characters in message

## Response Format

All responses follow this format:

```json
{
  "success": boolean,
  "data": object | null,
  "error": {
    "code": string,
    "message": string,
    "details": object | null
  } | null
}
```

## Example Usage

### cURL

```bash
# Send Email
curl -X POST https://api.example.com/api/v1/notifications/email \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "recipient": "user@example.com",
    "subject": "Welcome",
    "message": "Welcome to our platform!"
  }'

# Send SMS
curl -X POST https://api.example.com/api/v1/notifications/sms \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "recipient": "+1234567890",
    "message": "Your verification code is: 123456"
  }'
```

### JavaScript

```javascript
const { NotificationService } = require("infobip-notification-service");

const client = new NotificationService({
  apiKey: "YOUR_API_KEY",
  baseUrl: "https://api.example.com",
});

// Send Email
await client.sendEmail({
  recipient: "user@example.com",
  subject: "Welcome",
  message: "Welcome to our platform!",
});

// Send SMS
await client.sendSMS({
  recipient: "+1234567890",
  message: "Your verification code is: 123456",
});
```

## Best Practices

1. **Error Handling**

   - Always check the `success` field in responses
   - Handle all possible error codes
   - Implement retry logic for transient errors

2. **Rate Limiting**

   - Monitor rate limit headers
   - Implement exponential backoff for retries
   - Consider implementing a queue for high-volume scenarios

3. **Validation**

   - Validate data before sending
   - Handle file size and type restrictions
   - Sanitize message content

4. **Security**
   - Keep API keys secure
   - Use HTTPS for all requests
   - Implement proper error logging

## OpenAPI Specification

The complete OpenAPI specification is available at `/api-docs` endpoint when running the service.

---

<div align="center">
  <p>Last updated: March 2025</p>
</div>
