![Naflows Logo](https://github.com/Naflows/naflows-auth/blob/main/assets/NAFLOWS_LOGO.png)

# NAFLOWS Authentication Service System

## About `auth.naflows.com`
`auth.naflows.com` is the authentication service of NAFLOWS, responsible for user registration, login, and session management. It plays a critical role in securing access to the NAFLOWS platform, providing a robust and safe environment for both developers and their projects.

Also known as the NAFLOWS Authentication Service System (NASS), this service will be offered as a paid product by Naflows. NASS enables user, data, and custom API management through a unified and secure interface.

As the project is fully open-source, developers will have the flexibility to either:
* Deploy their own custom version of NASS, tailored to their infrastructure,
* Or use the official Naflows-hosted version, backed by our servers and databases for a reliable and scalable experience.

## Security Considerations
The `.env` file contains sensitive parameters that are not to be modified without proper authorization AND consideration. 

Disabling security tunnels puts the whole system at risk, as it allows unauthenticated access to the service. This should only be done in a controlled environment for testing purposes. Only administrators should have access to the `.env` file, and it should be protected with appropriate permissions.

Please note that:
* The .env file for the whole Docker container is hidden because of security considerations. Should includes the following variables for the database / authentication system: `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `AUTH_API_URL`, `MONGO_URL` ; and the following variable sfor the mailing system: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_SECURE`.
* The .env file for the `backend` system is available directly on [Github](https://github.com/Naflows/naflows-auth/blob/dev/backend/.env), and contains multiple customization settings (see the [wiki page](https://github.com/Naflows/naflows-auth/wiki/Customization-with-environment-variables) for more informations.

## Production Notice
See the following file before production deployment:
* [`./mongo-init/init.js`](./mongo-init/init.js) - Contains dummy data that can cause security issues if not removed or modified before going live.
* [`./.env`](./.env) - Contains sensitive environment variables that should be configured correctly for production use.
* [`./TODO.TODO`](./TODO.TODO) - Contains a list of tasks that need to be completed before production deployment.
* [`stv.ts`](./middleware/process/stv.ts) - The line `token.id === "3"` is a temporary condition to test the frozen token feature. This should be removed or modified before production deployment. It is made to exclude the other tokens from being frozen, and make the tests work.
* [`ssv.ts`](./middleware/process/ssv.ts) - The variable `allInformationsCorrect` are to be compared with the **hashed values** in the database. This can be done later. 