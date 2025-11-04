# Naflows Authentication System - Setup Guide

## Prerequisites

- Git
- Node.js and npm
- Docker and Docker Compose
- Git Bash (for Windows users) or a Unix-like terminal

## Installation Steps

### Step 1: Clone the Repository

Clone the repository using Git:

```bash
git clone https://github.com/Naflows/naflows-auth.git
cd naflows-auth
```

### Step 2: Remove Business-Specific Components

The repository contains an `./api` folder intended exclusively for Naflows business use. If you're setting up your own instance, remove this folder and its references:

1. Delete the `./api` folder
2. Remove any references to it in `docker-compose.yml`

### Step 3: Install Dependencies

Install the required dependencies for both backend and frontend:

```bash
cd backend && npm install
cd ../frontend && npm install
cd ..
```

### Step 4: Configure Environment Variables

> Create a `.env` file in the **root directory** of the project with the following configuration:

```env
## Database Configuration
MONGO_INITDB_ROOT_USERNAME=myname
MONGO_INITDB_ROOT_PASSWORD=mypass
MONGO_URL='mongodb://{MONGO_INITDB_ROOT_USERNAME}:{MONGO_INITDB_ROOT_PASSWORD}@mongo-nass:27017/NASS?authSource=admin'

## Authentication Service
AUTH_API_URL=http://auth-api-1:3000

## Email System (Optional - only required for custom email notifications)
SMTP_HOST=ssl0.ovh.net              # Update based on your email provider
SMTP_PORT=465                        # Update based on your email provider
SMTP_USER=your@email.com            # Your email address
SMTP_PASS=emailpassword             # Your email password
SMTP_SECURE=true                     # Set to true for SSL/TLS, false otherwise
```

> Create a `.env` file in the **/api** directory with the following configuration:
```env
AUTH_API_URL_DEV=http://auth-api-1:3000
``` 


**Important:** Replace the placeholder values with your actual credentials, especially:
- `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`
- Email configuration if you plan to use the email system

### Step 5: Set Execute Permissions

Make the run script executable:

```bash
chmod +x ./run.sh
```

### Step 6: Run the Application

Start the Docker container and development server:

```bash
./run.sh no-test false && cd frontend && npm run dev
```

This command will:
1. Build and start the Docker containers
2. Launch the frontend development server

The application should now be accessible at [http://localhost:8080/](http://localhost:8080)

## `run.sh` Command Reference

The `run.sh` script follows this pattern:

```bash
./run.sh [test_mode] [reset_env]
```

### Parameters

**`test_mode`** - Specifies which tests to run:
- `no-test` - Skip all tests (default for development)
- `global` - Run basic tunneling and user verification tests
- `all` - Run the complete test suite

**`reset_env`** - Controls database persistence:
- `false` - Rebuild containers while preserving database volumes (recommended for development)
- `true` - Complete reset: removes all containers, volumes, and data (use with caution)

### Examples

```bash
# Standard development startup (no tests, preserve data)
./run.sh no-test false

# Run with basic tests, preserve data
./run.sh global false

# Complete reset with all tests
./run.sh all true
```

## Troubleshooting

### Permission Issues
If you encounter permission errors with `run.sh`, ensure you've run `chmod +x ./run.sh`

### Docker Issues
Make sure Docker Desktop is running before executing `run.sh`

### Port Conflicts
Check that ports 3000 (backend) and the frontend dev port aren't already in use by other applications

### Database Connection Issues
Verify that your MongoDB credentials in `.env` match those used in `docker-compose.yml`

## Next Steps

After successful setup, refer to the project documentation for:
- API endpoints and usage
- Authentication flow
- Customization options
- Deployment guidelines