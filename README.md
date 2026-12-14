# Harbourfront

### Ideas into Digital Experiences.

Harbourfront is a digital portfolio and project-inquiry platform for
showcasing software projects and connecting with people who want to
build digital products.

Visitors can explore the work presented on the site, subscribe with
their email address, or send a project inquiry with their name, email,
and message.

## What the platform does

-   **Project showcase:** presents full-stack and software projects with
    their details.
-   **Newsletter subscriptions:** collects visitor email addresses.
-   **Project inquiries:** provides a contact form for people to
    describe an idea or project.
-   **Email and notifications:** integrates with Amazon SES and Amazon
    SNS for application communications.
-   **Persistent storage:** uses PostgreSQL for contact submissions and
    subscriber records.
-   **Production configuration:** loads application configuration from
    AWS Systems Manager Parameter Store.

## Technology

  Area                 Technology
  -------------------- -------------------------------------
  Frontend             HTML, CSS, JavaScript
  Backend              Java, Vert.x
  Networking           Netty
  Database             PostgreSQL
  Email                Amazon SES
  Notifications        Amazon SNS
  Configuration        AWS Systems Manager Parameter Store
  Hosting              AWS EC2
  Process management   PM2
  Build                Maven
  Deployment           Bash, SSH, SCP
  Load testing         Node.js scripts

## Repository layout

``` text
harbourfront-digital/
├── public/
│   ├── confirmed.html
│   ├── index.html
│   ├── main.js
│   └── styles.css
├── server/
│   ├── src/main/java/com/harbourfront/
│   │   ├── database/
│   │   ├── handlers/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── AppRouter.java
│   │   ├── Log.java
│   │   ├── Main.java
│   │   └── MainVerticle.java
│   └── src/main/resources/database/
│       ├── tables/
│       └── triggers.sql
├── stressor/
│   ├── contacts.mjs
│   ├── page-load.mjs
│   ├── package.json
│   └── package-lock.json
├── deploy.sh
├── do.sh
├── ecosystem.config.js
├── env.sh
└── README.md
```

## Requirements

For local development, install:

-   Java (the Maven build is configured for Java 17 compatibility)
-   Maven
-   PostgreSQL
-   Git

Node.js and npm are needed to install or run the scripts in `stressor/`.

For production deployment, the server also needs:

-   An Ubuntu host accessible through the SSH alias used by `deploy.sh`
-   Java
-   PM2
-   AWS credentials or an attached IAM role with the required access to
    Parameter Store, SNS, and SES

## Configuration

The application uses the following configuration keys:

  Key                  Purpose
  -------------------- -------------------------------------
  `PORT`               HTTP server port
  `DB_HOST`            PostgreSQL hostname
  `DB_PORT`            PostgreSQL port
  `DB_NAME`            Database name
  `DB_USER`            PostgreSQL login role
  `DB_PASSWORD`        PostgreSQL password
  `AWS_REGION`         AWS region
  `SNS_TOPIC_ARN`      SNS topic used for notifications
  `SES_SENDER_EMAIL`   Verified sender address used by SES
  `APP_BASE_URL`       Public application URL

### Production configuration with AWS SSM

In production, the application loads configuration from AWS Systems
Manager Parameter Store. The parameter path used by this deployment is:

``` text
/harbourfront/prod/
```

The EC2 instance role must have permission to read the parameters
required by the application. The role also needs the relevant
permissions for any AWS services the application invokes.

Sensitive values such as `DB_PASSWORD` should be stored as
`SecureString`. Do not commit passwords, access keys, or other secrets
to the repository.

### Local development

Use the environment-loading mechanism provided by `env.sh` for local
configuration. Keep local secrets out of version control. Configure a
PostgreSQL database and user that match the `DB_*` settings before
starting the application.

## Build and run

Run commands from the repository root.

### Build

``` bash
./do.sh build
```

This runs the Maven package build in `server/` and creates the
application JAR under `server/target/`.

### Initialize the database

``` bash
./do.sh seed
```

The seed command initializes the application's database tables.

**Warning:** The current seed implementation drops and recreates the
application tables. Running it against a database containing data can
delete existing records. Use it only when that reset is intended.

### Run

``` bash
./do.sh run
```

The run behavior depends on the environment configuration and the logic
in `do.sh`. In production, the application is managed with PM2 using
`ecosystem.config.js`.

## Production deployment

The `deploy.sh` script is intended to be run from the local development
machine. Its deployment flow is:

1.  Build the Java application locally with Maven.
2.  Connect to the configured remote SSH host.
3.  Pull the latest Git changes on the server.
4.  Upload the built JAR to `server/target/`.
5.  Reload the PM2 application using `ecosystem.config.js`.

Run:

``` bash
./deploy.sh
```

Before deploying, verify that:

-   The SSH host alias used by the script is configured in
    `~/.ssh/config`.
-   The remote repository exists at the directory configured in
    `deploy.sh`.
-   The remote host has Java and PM2 installed.
-   The EC2 instance role can access the required AWS resources.
-   The production SSM parameters are present and correct.

Useful PM2 commands on the server:

``` bash
pm2 status
pm2 logs harbourfront
pm2 restart harbourfront
```

## Load-testing scripts

The `stressor/` directory contains Node.js scripts for exercising
application endpoints and page-load behavior.

Install the script dependencies from that directory:

``` bash
cd stressor
npm install
```

Review each script before running it and point it only at an environment
you own or are authorized to test. Avoid running high-volume tests
against production without an agreed traffic limit.

## Current database scope

The backend contains database setup and seed code, SQL resources for the
contact and subscriber tables, and database trigger definitions. The
application uses PostgreSQL to persist contact submissions and
newsletter subscriber information.

## Security and operational notes

-   Never commit `.env` files, database passwords, AWS credentials, or
    private keys.
-   Prefer an EC2 instance role over long-lived AWS access keys on the
    server.
-   Restrict IAM permissions to the specific SSM parameter path, SNS
    topic, and SES operations the application needs.
-   Ensure the PostgreSQL port is not publicly exposed unless there is a
    deliberate, secured reason.
-   Back up production data before running database initialization or
    reset operations.
-   Use HTTPS for the public site and secure all form endpoints against
    abuse.

## Project purpose

Harbourfront brings a project portfolio and a simple collaboration entry
point together. It is intended to help visitors understand the work
being showcased and make it straightforward to start a conversation
about a new software idea.
