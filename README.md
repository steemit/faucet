# Steem Faucet

A web application for Steem account registration and management.

## Prerequisites

- Node.js >= 20
- pnpm (package manager)
- MySQL database
- SMTP server (for email sending)
- Twilio account (for SMS verification, Deprecated)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/steemit/faucet.git
cd faucet
```

2. Install dependencies:
```bash
pnpm install
```

## Database Setup

### Initialize Database

Set up and run migrations using Sequelize CLI:

```bash
pnpm run db:migrate
```

The migration command uses the `DATABASE_URL` environment variable from your `.env` file.

**Note**: If your local database server does not support SSL, you can modify the `ssl` option in `db/config/config.json` to set `rejectUnauthorized: false` for the `local` environment.

### Seed Database

To seed the database with initial data:

```bash
env $(tr "\\n" " " < .env) sequelize-cli db:seed:all --config db/config/config.json --migrations-path db/migrations --seeders-path db/seeders --models-path db/models
```

Seed data can be added at: `db/seeders/`

### Reset Database

To start fresh (⚠️ **Warning**: This will delete all data):

```bash
env $(tr "\\n" " " < .env) sequelize-cli db:migrate:undo:all --config db/config/config.json --migrations-path db/migrations --seeders-path db/seeders --models-path db/models
```

#### Example One-liner

Reset and reinitialize the database:

```bash
env $(tr "\\n" " " < .env) sequelize-cli db:migrate:undo:all --config db/config/config.json --migrations-path db/migrations --seeders-path db/seeders --models-path db/models && pnpm run db:migrate && env $(tr "\\n" " " < .env) sequelize-cli db:seed:all --config db/config/config.json --migrations-path db/migrations --seeders-path db/seeders --models-path db/models
```

## Configuration

1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Edit `.env` with your configuration values. See [Environment Variables](#environment-variables) section below for details.

## Environment Variables

### Database Configuration

- **`DATABASE_URL`** (required)
  - MySQL connection string
  - Format: `mysql://username:password@hostname:port/database`
  - Example: `mysql://root:password@localhost:3306/faucet`

- **`DATABASE_EXPIRY`** (optional, default: `60`)
  - Number of days to keep database records before cleanup
  - Used for automatic cleanup of old actions and users

- **Connection pool** (set in `db/config/config.json`, not by an environment variable)
  - Each application process holds at most `pool.max` (`20`) connections; the block used is the one `DATABASE_NAME` selects
  - Every instance adds up to that many, so leave room for all of them within the database's `max_connections`

### Mail Configuration

Emails are sent through AWS SES (API v2) by default, using the AWS SDK default
credential chain — on EC2 this is the instance role, so no static keys are
needed. The legacy SMTP transport is kept as a fallback for local development
and rollback.

#### SES Variables (default transport)

- **`MAIL_TRANSPORT`** (optional, default: `ses`)
  - `ses` — send via the AWS SES v2 API (`SendEmail` with simple content)
  - `smtp` — use the legacy SMTP transport (see the SMTP variables below)

- **`MAIL_FROM`** (required when `MAIL_TRANSPORT=ses`)
  - Sender address used by the SES transport
  - Falls back to `SMTP_FROM` if unset
  - Example: `Steemit <noreply@example.com>`

- **`AWS_REGION`** (optional, default: `us-east-1`)
  - AWS region for the SES endpoint

- **`AWS_SES_CREDENTIALS_FILE`** (optional)
  - Path to a JSON file holding short-lived SES credentials; when set, the
    SDK uses it instead of the default credential chain
  - The file is re-read automatically before the token in it expires, so a
    host-side refresher can rotate it without restarting the app
  - Expected schema (`Version` must be `1`, `Expiration` is ISO-8601 UTC —
    the same shape the AWS CLI `credential_process` uses):

    ```json
    {
      "Version": 1,
      "AccessKeyId": "ASIA...",
      "SecretAccessKey": "...",
      "SessionToken": "...",
      "Expiration": "2026-12-22T12:00:00Z"
    }
    ```

  - In production this file is written by the EB prebuild hook
    (`07-setup-ses-creds.sh`, which runs `sts:AssumeRole` to a SES-only role)
    and mounted read-only into the container (IN-1837, for hosts running with
    IMDSv2 hop limit 1, where the container cannot reach IMDS itself)
  - Never point it at a file with static long-lived keys — see the note below

- **AWS credentials**
  - Never set `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` for this app
  - Credentials are resolved by the AWS SDK default chain; in production this
    is the EC2 instance role, which must be allowed `ses:SendEmail` on the
    sending identity
  - The app logs a warning if static AWS keys are detected, because they
    would silently override the instance role

#### SMTP Variables (only used when `MAIL_TRANSPORT=smtp`)

- **`SMTP_HOST`** (required)
  - SMTP server hostname
  - Example: `email-smtp.us-east-1.amazonaws.com` (AWS SES)
  - Example: `smtp.gmail.com` (Gmail)

- **`SMTP_PORT`** (optional, default: `587`)
  - SMTP server port
  - Common values:
    - `587` - STARTTLS (recommended, most common)
    - `465` - Direct SSL/TLS
    - `25` - Unencrypted (not recommended)

- **`SMTP_USER`** (required)
  - SMTP authentication username
  - For AWS SES: IAM user access key ID
  - For Gmail: your email address

- **`SMTP_PASS`** (required)
  - SMTP authentication password
  - For AWS SES: IAM user secret access key
  - For Gmail: app-specific password

- **`SMTP_FROM`** (optional)
  - Email address to use as the sender
  - Defaults to `SMTP_USER` if not set
  - Example: `noreply@example.com`

#### Optional SMTP Variables

- **`SMTP_SECURE`** (optional, auto-detected)
  - Whether to use direct SSL/TLS connection
  - Values: `'true'` / `'1'` for SSL/TLS (port 465), `'false'` / `'0'` for STARTTLS (port 587)
  - If not set, automatically detects based on port:
    - Port `465` → `secure: true` (direct SSL/TLS)
    - Other ports → `secure: false` (STARTTLS)
  - **Note**: Port 587 requires STARTTLS (`secure: false`). If you set `SMTP_SECURE=true` with port 587, it will be automatically overridden.

- **`SMTP_REJECT_UNAUTHORIZED`** (optional, default: `true`)
  - Whether to verify SSL/TLS certificates
  - Values: `'false'` / `'0'` to skip certificate validation, any other value or unset to verify certificates
  - Default: `true` (verify certificates for security)
  - **Security Note**: Only set to `false` for self-signed certificates or internal servers. For production services like AWS SES, Gmail, etc., keep the default `true` to ensure secure connections.

#### SMTP Configuration Examples

**AWS SES via the SMTP interface**
```bash
MAIL_TRANSPORT=smtp
SMTP_HOST=email-smtp.us-east-1.amazonaws.com
SMTP_PORT=587
SMTP_USER=YOUR_SMTP_USERNAME
SMTP_PASS=YOUR_SMTP_PASSWORD
SMTP_FROM=noreply@example.com
# Optional: SMTP_SECURE is auto-detected (false for port 587)
# Optional: SMTP_REJECT_UNAUTHORIZED defaults to true (verify certificates)
```

**Gmail**
```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=YOUR_APP_SPECIFIC_PASSWORD
SMTP_FROM=your-email@gmail.com
```

**Internal Server with Self-Signed Certificate**
```bash
SMTP_HOST=smtp.internal.example.com
SMTP_PORT=587
SMTP_USER=internal-user
SMTP_PASS=YOUR_INTERNAL_PASSWORD
SMTP_REJECT_UNAUTHORIZED=false
```

#### Testing SMTP Configuration

You can test your SMTP configuration using the provided test script:

```bash
pnpm run test:smtp
```

This will verify your SMTP connection and display the configuration being used.

### Steem/Blockchain Configuration

- **`STEEMJS_URL`** (required)
  - Steem RPC node URL
  - Example: `https://api.steemit.com`

- **`CONVEYOR_POSTING_WIF`** (required)
  - Private posting key for conveyor account

- **`CONVEYOR_USERNAME`** (required)
  - Conveyor account username

- **`CREATE_USER_SECRET`** (required)
  - Secret key for create user API

- **`CREATE_USER_URL`** (required)
  - URL for create user API endpoint
  - Example: `https://steemit.com/api/create_user`

### Application Configuration

- **`PORT`** (optional, default: `3001`)
  - Port number for the HTTP server

- **`NODE_ENV`** (optional, default: `development`)
  - Environment mode: `development`, `production`, or `staging`

- **`LOG_LEVEL`** (optional, default: `info`)
  - Logging level: `debug`, `info`, `warn`, `error`

- **`JWT_SECRET`** (required)
  - Secret key for JWT token signing

- **`DEFAULT_REDIRECT_URI`** (required)
  - Default redirect URI after account creation
  - Example: `https://steemit.com/login.html#account={{username}}`

### Reverse Proxy Configuration

The app trusts `X-Forwarded-For` for at most two hops: the direct peer (the
load balancer, which must be on a loopback or private address) and the edge in
front of it, which is trusted only when it is inside Cloudflare's IP ranges or
an `EXTRA_TRUSTED_PROXIES` entry. The first address that is not trusted is
taken as the client, so a request that reaches the load balancer from anywhere
else is attributed to its real peer and forged entries further left are
ignored. When a third Cloudflare hop sits in front (for example a Cloudflare
Worker), that Cloudflare address is reported as the client instead. Cloudflare's
ranges are fetched from their HTTPS endpoint at startup and every 24 hours;
when a fetch fails the list currently in use (the built-in one at first) is
kept.

- **`EXTRA_TRUSTED_PROXIES`** (optional)
  - Comma-separated CIDRs or single IP addresses of additional reverse proxies
    in front of the load balancer
  - Invalid entries are ignored with a warning; `/0` ranges count as invalid
    because they would trust every address
  - Example: `10.0.0.0/8,2001:db8::/32`

- **`CLOUDFLARE_IP_REFRESH`** (optional, default: `ON`)
  - Set to `OFF` to disable the periodic Cloudflare IP range refresh and rely
    on the built-in list only

### Client-Side Configuration

These variables are exposed to the client-side React application:

- **`TURNSTILE_SWITCH`** (required)
  - Enable/disable Cloudflare Turnstile captcha
  - Values: `ON` or `OFF`

- **`TURNSTILE_SITE_KEY`** (required)
  - Cloudflare Turnstile site key

- **`TURNSTILE_SECRET`** (required)
  - Cloudflare Turnstile secret key (server-side only)

- **`REACT_DISABLE_ACCOUNT_CREATION`** (required)
  - Disable account creation in UI
  - Values: `true` or `false`

- **`PENDING_CLAIMED_ACCOUNTS_THRESHOLD`** (required)
  - Threshold for pending claimed accounts
  - Default: `100`

- **`CREATOR_INFO`** (required)
  - Creator account information (pipe-separated)
  - Example: `steem|steemcurator01|steemcurator02`

- **`GOOGLE_ANALYTICS_ID`** (optional)
  - Google Analytics tracking ID

### Newsletter Configuration

- **`NEWSLETTER_URL`** (required)
  - Newsletter subscription API URL
  - Example: `https://newsletter.example.com/api/subscribe`

- **`NEWSLETTER_LIST`** (required)
  - Newsletter list identifier
  - Example: `steem-faucet-users`

### Other Configuration

- **`DEBUG_MODE`** (optional)
  - Enable debug mode (mocks external services)
  - Set to any value to enable

- **Config table: `white_email_domain` / `private_white_email_domain`**
  - `white_email_domain`: Global email domain whitelist used when requesting email verification codes. Stored in the `config` table as JSON array string, for example: `["gmail.com"]`.
  - `private_white_email_domain`: Higher-priority private email domain whitelist checked before `white_email_domain`. Also stored in the `config` table as JSON array string, for example: `["corp.example.com", "partner.org"]`.
  - Configuration example in `config` table:
    - `c_key = 'white_email_domain'`, `c_val = '["gmail.com"]'`
    - `c_key = 'private_white_email_domain'`, `c_val = '["corp.example.com", "partner.org"]'`
  - If an email domain is present in `private_white_email_domain`, it is accepted even if not listed in `white_email_domain`. If it is in neither list, the API responds with the same `error_api_email_domain` error and `white_email_domain` data as before.

## Running the Application

### Development Mode

Build the frontend and start the development server:

```bash
pnpm run build-dev
pnpm run start-dev
```

Or use the one-liner:

```bash
env $(tr "\\n" " " < .env) pnpm run start-dev
```

The development server includes:
- Hot module replacement (HMR)
- Webpack dev middleware
- Automatic rebuilds on file changes
- Pretty-printed logs with `pino-pretty`

### Production Mode

1. Build the frontend:
```bash
pnpm run build
```

2. Start the server:
```bash
NODE_ENV=production pnpm start
```

## Docker

A Dockerfile is provided for containerized deployment.

### Building the Docker Image

```bash
BRANCH="$(git rev-parse --abbrev-ref HEAD)"
docker build -t="$USER/faucet:$BRANCH" .
```

### Running the Docker Container

```bash
docker run -it -p 3000:3001 --env-file=.env "$USER/faucet:$BRANCH"
```

**Note**: The Dockerfile exposes port 3001 internally, but you can map it to any external port (e.g., 3000) using the `-p` flag.

**Important**: When running the Docker image locally, you may need to bind your MySQL server to not only localhost but also the IP used in Docker's network. You can then specify this IP in `DATABASE_URL`.

### GitHub Actions CI/CD

The project includes GitHub Actions workflows for automated testing and Docker image building.

#### PR Testing

When a pull request is created or updated, the `pnpm test` command will automatically run to ensure code quality. The `integration-mysql` job of the same workflow runs the [MySQL integration tests](#mysql-integration-tests) against a `mysql:8.0` service container.

#### Docker Build and Push

When code is pushed to the `master` branch, a Docker image will be automatically built and pushed to Docker Hub with two tags:
- `latest` - Always points to the latest master branch build
- `latest-{commit_sha}` - Tagged with the first 7 characters of the commit SHA (e.g., `latest-abc1234`)

**Setup Docker Hub Secrets**

To enable automatic Docker image pushing, you need to configure the following secrets in your GitHub repository:

1. Go to your repository on GitHub
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Configure the following secrets (inherited from organization secrets or set at repository level):
   - `DOCKERHUB_USERNAME`: Docker Hub username or organization namespace
   - `DOCKERHUB_TOKEN`: Docker Hub access token (not your password)

To create a Docker Hub access token:
1. Log in to [Docker Hub](https://hub.docker.com/)
2. Go to **Account Settings** → **Security** (or organization **Access tokens**)
3. Click **New Access Token**
4. Give it a name (e.g., "GitHub Actions") and set appropriate permissions
5. Copy the token and add it as `DOCKERHUB_TOKEN` secret in GitHub

The Docker image will be pushed to: `steemit/faucet:latest` and `steemit/faucet:latest-{commit_sha}`

## Testing

The test suite includes linting, unit tests, and integration tests:

```bash
pnpm test
```

This command runs:
1. ESLint static analysis (`pnpm run lint`)
2. Jest unit and integration tests (`pnpm run jest`)

**Note**: You need to supply dummy values for required environment variables. Use the `.env.example` file:

```bash
env $(grep -v '^#' .env.example | grep -v '^$' | tr "\\n" " ") pnpm test
```

### Individual Test Commands

- Run linting only:
```bash
pnpm run lint
```

- Run tests only:
```bash
pnpm run jest
```

- Fix linting issues automatically:
```bash
pnpm run lint-fix
```

### MySQL Integration Tests

Suites named `*.integration.test.js` need a real MySQL and are skipped otherwise. They drop and recreate every table in the database that `TEST_DATABASE_URL` points at, which is why its name has to contain `test`.

```bash
docker run -d --rm --name faucet-test-mysql \
  -e MYSQL_ROOT_PASSWORD=test -e MYSQL_DATABASE=faucet_test \
  -p 127.0.0.1:3306:3306 mysql:8.0

# once `docker exec faucet-test-mysql mysqladmin ping -h 127.0.0.1 -ptest` succeeds:
TEST_DATABASE_URL=mysql://root:test@127.0.0.1:3306/faucet_test pnpm run test:integration
```

## Debugging

### VSCode Configuration

Add the following to `.vscode/launch.json` in the `configurations` array:

```json
{
  "type": "node",
  "request": "launch",
  "name": "nodemon",
  "runtimeExecutable": "${workspaceRoot}/node_modules/nodemon/bin/nodemon.js",
  "program": "${workspaceFolder}/bin/www",
  "restart": true,
  "sourceMaps": true,
  "outFiles": [],
  "console": "integratedTerminal",
  "internalConsoleOptions": "neverOpen",
  "args": [
    "--ignore",
    "src",
    "|",
    "bunyan",
    "-o",
    "short"
  ],
  "envFile": "${workspaceFolder}/.env"
}
```

## Project Structure

```
faucet/
├── bin/              # Server entry point
├── db/               # Database models, migrations, seeders
│   ├── config/       # Sequelize configuration
│   ├── migrations/   # Database migrations
│   ├── models/       # Sequelize models
│   └── seeders/      # Database seeders
├── helpers/          # Utility functions and helpers
├── public/           # Static assets (CSS, images, etc.)
├── routes/           # Express routes
├── src/              # React frontend source code
│   ├── components/   # React components
│   ├── containers/   # React containers
│   ├── features/     # Feature modules
│   ├── locales/      # i18n translation files
│   └── utils/        # Frontend utilities
├── views/            # Handlebars templates
├── webpack/          # Webpack configuration
└── app.js            # Express application setup
```

## Features

- User account registration with email/SMS verification
- Cloudflare Turnstile captcha integration
- IP-based geolocation using MaxMind GeoIP2
- Automatic database cleanup of old records
- Integration with Steem blockchain for account creation
- Newsletter subscription support
- Activity tracking and analytics
- Multi-language support (i18n)

## License

MIT

## Support

For issues and questions, please visit: https://github.com/steemit/faucet/issues
