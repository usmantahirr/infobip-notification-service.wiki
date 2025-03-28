# Deployment Guide

## Overview

This guide provides detailed instructions for deploying the Infobip Notification Service in various environments, from development to production.

## Prerequisites

- Node.js v14 or higher
- Docker and Docker Compose
- Kubernetes cluster (for production)
- Infobip account and API credentials
- Domain name and SSL certificate

## Environment Setup

### 1. Development Environment

1. Clone the repository:

   ```bash
   git clone https://github.com/usmantahirr/infobip-notification-service.git
   cd infobip-notification-service
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create environment file:

   ```bash
   cp .env.example .env
   ```

4. Configure environment variables:

   ```env
   NODE_ENV=development
   PORT=3000
   INFOBIP_API_KEY=your_api_key
   INFOBIP_BASE_URL=your_base_url
   DATABASE_URL=your_database_url
   REDIS_URL=your_redis_url
   ```

5. Start development server:
   ```bash
   npm run dev
   ```

### 2. Staging Environment

1. Build the application:

   ```bash
   npm run build
   ```

2. Run tests:

   ```bash
   npm test
   ```

3. Deploy using Docker:
   ```bash
   docker build -t infobip-notification-service:staging .
   docker run -p 3000:3000 infobip-notification-service:staging
   ```

### 3. Production Environment

#### Docker Deployment

1. Build production image:

   ```bash
   docker build -t infobip-notification-service:latest .
   ```

2. Run with production configuration:
   ```bash
   docker run -d \
     -p 3000:3000 \
     -e NODE_ENV=production \
     -e INFOBIP_API_KEY=your_api_key \
     -e INFOBIP_BASE_URL=your_base_url \
     -e DATABASE_URL=your_database_url \
     -e REDIS_URL=your_redis_url \
     infobip-notification-service:latest
   ```

#### Kubernetes Deployment

1. Create Kubernetes namespace:

   ```bash
   kubectl create namespace notification-service
   ```

2. Create secrets:

   ```bash
   kubectl create secret generic notification-service-secrets \
     --namespace notification-service \
     --from-literal=INFOBIP_API_KEY=your_api_key \
     --from-literal=INFOBIP_BASE_URL=your_base_url \
     --from-literal=DATABASE_URL=your_database_url \
     --from-literal=REDIS_URL=your_redis_url
   ```

3. Deploy application:
   ```bash
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   kubectl apply -f k8s/ingress.yaml
   ```

## Infrastructure Requirements

### 1. Compute Resources

- Minimum:
  - 2 CPU cores
  - 4GB RAM
  - 20GB storage
- Recommended:
  - 4 CPU cores
  - 8GB RAM
  - 50GB storage

### 2. Network Configuration

- Open ports:
  - 80 (HTTP)
  - 443 (HTTPS)
  - 3000 (Application)
  - 6379 (Redis)
  - 5432 (PostgreSQL)

### 3. SSL/TLS Configuration

1. Obtain SSL certificate:

   ```bash
   certbot certonly --standalone -d your-domain.com
   ```

2. Configure Nginx:

   ```nginx
   server {
       listen 443 ssl;
       server_name your-domain.com;

       ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
       ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

       location / {
           proxy_pass http://localhost:3000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

## Monitoring and Logging

### 1. Application Monitoring

1. Install monitoring tools:

   ```bash
   npm install @opentelemetry/api @opentelemetry/sdk-node
   ```

2. Configure monitoring:

   ```javascript
   const { NodeSDK } = require("@opentelemetry/sdk-node");
   const {
     getNodeAutoInstrumentations,
   } = require("@opentelemetry/auto-instrumentations-node");

   const sdk = new NodeSDK({
     instrumentations: [getNodeAutoInstrumentations()],
   });

   sdk.start();
   ```

### 2. Logging Setup

1. Configure logging:

   ```javascript
   const winston = require("winston");

   const logger = winston.createLogger({
     level: "info",
     format: winston.format.json(),
     transports: [
       new winston.transports.File({ filename: "error.log", level: "error" }),
       new winston.transports.File({ filename: "combined.log" }),
     ],
   });
   ```

## Backup and Recovery

### 1. Database Backup

1. Configure automated backups:

   ```bash
   # Daily backup script
   pg_dump -U postgres -d notification_db > backup_$(date +%Y%m%d).sql
   ```

2. Store backups securely:
   ```bash
   # Upload to S3
   aws s3 cp backup_20240328.sql s3://your-backup-bucket/
   ```

### 2. Disaster Recovery

1. Create recovery plan:

   ```markdown
   # Recovery Steps

   1. Restore database from backup
   2. Deploy application from latest image
   3. Verify system health
   4. Resume operations
   ```

2. Test recovery process:
   ```bash
   # Restore database
   psql -U postgres -d notification_db < backup_20240328.sql
   ```

## Scaling

### 1. Horizontal Scaling

1. Configure load balancer:

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: notification-service
   spec:
     type: LoadBalancer
     ports:
       - port: 80
         targetPort: 3000
     selector:
       app: notification-service
   ```

2. Scale deployment:
   ```bash
   kubectl scale deployment notification-service --replicas=3
   ```

### 2. Vertical Scaling

1. Update resource limits:
   ```yaml
   resources:
     limits:
       cpu: "4"
       memory: "8Gi"
     requests:
       cpu: "2"
       memory: "4Gi"
   ```

## Maintenance

### 1. Regular Updates

1. Update dependencies:

   ```bash
   npm update
   ```

2. Security patches:
   ```bash
   npm audit fix
   ```

### 2. Health Checks

1. Configure health check endpoint:

   ```javascript
   app.get("/health", (req, res) => {
     res.status(200).json({ status: "healthy" });
   });
   ```

2. Monitor health:
   ```bash
   curl http://your-domain.com/health
   ```

## Troubleshooting

### 1. Common Issues

1. Application won't start:

   ```bash
   # Check logs
   docker logs notification-service

   # Check environment variables
   docker exec notification-service env
   ```

2. Database connection issues:
   ```bash
   # Test connection
   psql -U postgres -d notification_db -c "\l"
   ```

### 2. Performance Issues

1. Monitor resources:

   ```bash
   # CPU and memory usage
   top

   # Disk usage
   df -h
   ```

2. Check logs:

   ```bash
   # Application logs
   tail -f logs/combined.log

   # Error logs
   tail -f logs/error.log
   ```

---

<div align="center">
  <p>Last updated: March 2024</p>
</div>
