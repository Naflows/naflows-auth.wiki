## ℹ️ About 
Naflows' tries to offer the widest range of customizable parameters for the NASS while still ensuring high-level security for its system.
<br />All the core functionalities can be enabled or disabled depending on your use of the system.

## 🔐 Tunnels Environment Variables
Environment variable documentation for the tunnels has been organized into separate wiki pages:
* [Connection Validation](https://github.com/Naflows/naflows-auth/wiki/NASS'-SCV-System) – Validating incoming services
* [Session Validation](https://github.com/Naflows/naflows-auth/wiki/NASS'-SSV-System) – Validating user sessions
* [Token Validation](https://github.com/Naflows/naflows-auth/wiki/NASS'-STV-System) – Validating user permissions

### 🔐 Security Tunnels Configuration
Control security features through these environment variables:
Variable | Description | Default
-- | -- | --
NASS_UCR_ENABLED | Enable type checking of incoming requests | true
NASS_RATES_LIMIT_ENABLED | Enable request rate limiting | true
NASS_SERVICE_FILTER | Filter incoming services by validity | true
NASS_SSV_ENABLED | Enable Secure Session Validation | true
NASS_STV_ENABLED | Enable Secure Token Validation | true
NASS_BLACKLIST_ENABLED | Enable blacklist filtering | true

### ⚠️ Critical Variables
**Do not disable these in production** – they are essential for NASS core functionality:
Variable | Description | Default | Reason
-- | -- | -- | --
NASS_STC_ENABLED | Enable Secure Tokenization for Client | true | Required for token renewal and secure data tunnels; prevents unauthorized access and data theft

