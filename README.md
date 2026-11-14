# TrustShare — Secure File-Sharing System

TrustShare is a secure file-sharing platform that allows users to upload, store, and share files safely through encrypted access mechanisms.

It supports secure file uploads, server-side AES-256 encrypted storage, controlled sharing permissions, temporary access links, download tracking, audit logging, and authentication-based access control.

Built for organizations, educational institutions, businesses, secure document exchange, and enterprise collaboration.

---

## Table of Contents

- [Objective](#objective)
- [Architecture](#architecture)
- [Modules](#modules)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Roadmap](#project-roadmap)
- [Evaluation Criteria](#evaluation-criteria)
- [Performance Metrics](#performance-metrics)
- [Contributing](#contributing)
- [License](#license)

---

## Objective

Build a secure file-sharing and document management platform with the following outcomes:

- Authentication and role-based access control
- Secure file upload and encrypted storage workflows
- Secure sharing and temporary access management
- File activity monitoring and audit logging
- Notification and security alert systems
- Analytics dashboards for storage usage and activity monitoring
- Server-side AES-256 encryption and secure key management
- Deployment via Docker on AWS/Azure

---

## Architecture

### High-Level Architecture

- **Client Applications:** Web App (React/Next.js), Mobile App, Desktop Client, Admin Dashboard
- **Secure API Gateway:** SSL termination, authentication/authorization, request validation, rate limiting, audit logging, routing
- **Backend Services (FastAPI):** Auth Service, File Service, Encryption Service, Sharing Service, Notification Service, Analytics Service
- **Message Queue / Event Bus:** RabbitMQ / Kafka for asynchronous tasks, events, and notifications
- **Data Storage Layer:**
  - PostgreSQL — Users, metadata, and permissions
  - MongoDB — File metadata and activity logs
  - Redis — Cache, sessions, and tokens
  - AWS S3 / Azure Blob — Encrypted file storage
  - Audit Logs DB — Security and activity records
- **External Services:** SendGrid, Firebase Cloud Messaging (FCM), Cloudflare CAPTCHA
- **Monitoring & Security:** SIEM, IDS/IPS, alert engine, audit and compliance reports, ML-based anomaly detection
- **Infrastructure:** Docker, Kubernetes, NGINX, GitHub Actions, AWS/Azure, Prometheus, Grafana

### Encryption Workflow (Server-Side Encryption)

1. User uploads a file through the web application over HTTPS.
2. FastAPI validates the file type, size, and user permissions.
3. FastAPI generates a unique AES-256 encryption key for the file.
4. The file is encrypted on the server.
5. The encrypted file is stored in AWS S3 / Azure Blob Storage.
6. File metadata and permissions are stored in PostgreSQL.
7. Activity logs are stored in MongoDB.
8. Authorized users request access through secure sharing links.
9. FastAPI decrypts the file temporarily in memory.
10. The decrypted file is securely delivered to the authorized user.

### Key Management

- Unique encryption key per uploaded file
- Encryption keys managed securely on the server
- Keys are never exposed to users
- Periodic key rotation

---

## Modules

### 1. User Authentication

- User registration and login
- Multi-factor authentication (MFA)
- Password recovery
- Session management
- JWT authentication
- OAuth2 integration

### 2. File Management

- Secure file uploads
- File categorization
- Folder management
- Search and filtering
- File versioning
- Metadata management

### 3. Secure Sharing

- Secure shareable links
- Permission management
- Temporary access expiration
- Access-level configuration
- Download restrictions
- Share activity monitoring

### 4. Encryption & Security

- AES-256 encryption
- HTTPS/TLS communication
- JWT and OAuth2 authentication
- Role-Based Access Control (RBAC)
- Temporary secure sharing links
- Download tracking
- Audit logging
- Secure token generation
- Encryption key rotation

### 5. Access Monitoring

- Download tracking
- File access history
- Login activity monitoring
- Audit logs
- Security event monitoring
- Suspicious activity detection

### 6. Notifications

- File-sharing notifications
- Access alerts
- Security warnings
- Email notifications
- Download notifications
- Link expiration reminders

### 7. Analytics Dashboard

**File Analytics**
- Storage usage
- Upload reports
- Download analytics
- Sharing activity reports

**Security Dashboard**
- Login monitoring
- Unauthorized access attempts
- Security events
- Audit monitoring

**Admin Dashboard**
- User activity
- Storage utilization
- Security analytics
- Sharing reports
- System monitoring

---

## Tech Stack

### Backend
- Python
- FastAPI
- Uvicorn
- Cryptography Library
- Supabase Authentication

### Frontend
- React.js
- Tailwind CSS

### Database
- PostgreSQL

### Security & Encryption
- JWT Authentication
- AES-256 Encryption
- bcrypt Password Hashing
- HTTPS/TLS
- Secure Token Generation

### Cloud & Storage
- AWS S3
- Docker

### Development & Deployment Tools
- Visual Studio Code
- Git & GitHub
- Docker & Docker Compose
- AWS
- Postman
- Render
- Monitoring and Logging Tools

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- PostgreSQL
- Redis (or run through Docker Compose)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/<your-org>/trustshare.git
cd trustshare
```

**2. Set up the backend**

```bash
cd backend

python -m venv venv

# Activate virtual environment

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

**3. Set up the frontend**

```bash
cd ../frontend
npm install
```

### Environment Variables

Create a `.env` file inside the backend directory:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/trustshare
JWT_SECRET_KEY=change-me
```

Add other required environment variables according to your application configuration.

**Important:** Never commit your `.env` file, API keys, database credentials, or encryption secrets to GitHub.

### Running Locally

**Option 1: Using Docker Compose**

```bash
docker-compose up --build
```

**Option 2: Running Services Individually**

Backend:

```bash
uvicorn app.main:app --reload
```

Frontend:

```bash
npm run dev
```

---

## Project Roadmap

| Milestone | Timeline | Focus |
|---|---|---|
| 1 | Week 1–2 | Project initialization, architecture, database design, authentication, and core file management |
| 2 | Week 3–4 | AES-256 encryption, secure cloud storage, secure sharing, access control, and link expiration |
| 3 | Week 5–6 | Activity monitoring, audit logging, notifications, analytics dashboard, and anomaly detection |
| 4 | Week 7–8 | Security testing, UI improvements, Docker/cloud deployment, documentation, and demo |

---

## Evaluation Criteria

### Milestone 1 — Week 2

- Project initialization and architecture setup completed
- Authentication and file management implemented
- Secure upload workflows functional
- System design and UI planning completed

### Milestone 2 — Week 4

- Encryption and secure sharing workflows implemented
- Access control and permission management functional
- Temporary link expiration workflows working
- Secure storage integration completed

### Milestone 3 — Week 6

- Monitoring and notification system implemented
- Audit logging and activity tracking functional
- Analytics dashboard and reports generated
- Security monitoring workflows integrated

### Milestone 4 — Week 8

- Frontend and backend deployed
- Security testing and validation completed
- Documentation and presentation prepared
- Successful end-to-end platform demonstration

---

## Performance Metrics

### Security

- Encryption and decryption speed
- Unauthorized access detection accuracy
- Secure sharing reliability
- Key management efficiency

### File Management

- Upload speed
- Download response time
- Storage optimization
- File retrieval efficiency

### System Performance

- API response time
- Concurrent file-sharing handling
- Database query optimization
- Secure processing speed

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes with clear commit messages.
4. Push your branch to GitHub.
5. Open a Pull Request.
6. Ensure all tests and linting checks pass before requesting a review.

---

## License

This project is licensed under the [MIT License](LICENSE).
