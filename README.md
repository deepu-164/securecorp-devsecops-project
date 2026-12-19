# SecureCorp API

A secure user management REST API built with Node.js, Express.js and PostgreSQL. It covers authentication, access control, audit logging, and automated security scanning in CI.

## Features

### Authentication and access control
- JWT access tokens (15 minutes) and refresh tokens (7 days)
- Role-based access control for admin routes
- Password hashing with bcrypt
- Account lockout for 15 minutes after repeated failed logins
- Password reset by email

### Security and monitoring
- Rate limiting on sensitive routes
- Security headers with Helmet
- Registration input validation
- Audit logs with search and pagination
- Request and error logging with Winston and Morgan

### Admin
- User search, update, soft delete and restore
- Dashboard statistics

## CI/CD
GitHub Actions workflows:
- **Semgrep** and **SonarCloud:** code analysis
- **Gitleaks:** secret scanning
- **Trivy:** Docker image scanning
- **OWASP Dependency Check:** vulnerable dependencies
- **Deployment:** AWS EC2 over SSH

## Tech stack
Node.js, Express.js, PostgreSQL, Docker, Nginx, GitHub Actions, AWS EC2, Swagger

## API documentation
With the app running, open `http://localhost:3000/api-docs`.
