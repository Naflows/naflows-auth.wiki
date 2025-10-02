# NAFLOWS Authentication Service System

## ⚠️ Important Information
This wiki documents the internal architecture and core systems of NASS, not the public API.

**Are you a developer building an application or service?**<br />
→ Visit the API documentation at [nass.naflows.com/docs](https://nass.naflows.com/docs/)

This wiki is for:
* Developers working on NASS core development or with it
* Maintainers and internal team members
* Those interested in understanding NASS internals


***

## 💻 About the NASS
NAFLOWS Authentication Service System (NASS) handles user registration, login, and session management for the NAFLOWS platform.

NASS will be offered as a paid, hosted service by Naflows. As an open-source project, developers can either:
* Deploy their own self-hosted instance
* Use the official Naflows-hosted version



## ⚠️ Critical: .env File Protection
### ℹ️ Security Rules
The `.env`  file contains sensitive configuration parameters that must not be modified without proper authorization and careful consideration.

Key Security Rules:
* Only administrators should have access to .env files
* Files must be protected with appropriate filesystem permissions
* Never commit sensitive .env files to version control
* Disabling security tunnels puts the entire system at risk by allowing unauthenticated access

### 🔒 Root .env (Docker Container)
This file is not included in the repository for security reasons.
Required variables:

Database: MONGO_INITDB_ROOT_USERNAME, MONGO_INITDB_ROOT_PASSWORD, MONGO_URL
Authentication: AUTH_API_URL
Email System: SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_SECURE

### ⚙️ Backend .env
Available on [GitHub](https://github.com/Naflows/naflows-auth/blob/dev/backend/.env) for customization settings.<br />
→ See the [Customization with Environment Variables](https://github.com/Naflows/naflows-auth/wiki/Customization-with-environment-variables) wiki page for details.