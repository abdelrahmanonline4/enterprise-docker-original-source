# Docker deployment with the original application source

All 72 upstream repository files are restored byte-for-byte from commit
`3c0d5ef7f5340ab9808daa27ec0c239b3a64b2d0` of
https://github.com/abdelrahmanonline4/sourcecodeseniorwr.
This includes every file in src, pom.xml and the original README.md.
SOURCE-VERIFICATION.txt records their SHA-256 hashes. No extra Java files exist in src.

## Use this complete replacement package

Extract this archive into a NEW directory. Do not merge it over an older package:
merging would leave previously added Java files behind.
Do not apply the earlier rabbitmq-build-fix archive to this package.

Requirements: Linux, Docker Engine, Compose v2.20+, internet for the first image build,
port 80 available, and preferably at least 4 GB RAM / 2 CPUs.

Review the included .env. If reusing an existing deployment's data volumes, keep the
same database/broker credentials it was initialized with. The packaged values are lab defaults.
Then run from this new directory:

```bash
docker compose up -d --build --force-recreate
docker compose ps
docker compose logs --tail=100 tomcat
```

Open http://VM-IP/login or http://VM-IP/registration.
The Compose project name remains enterprise-java, so the existing named volumes are reused
when the previous deployment used that name. If you previously used a custom -p project name,
continue using that same name. No volume deletion is required.

## Infrastructure changes only

- Every Dockerfile has one FROM: no multi-stage builds.
- No custom shell scripts or entrypoint scripts are included.
- Tomcat 9 / Java 8 packages the original Java sources and original pom.xml.
- The Dockerfile uses -Dmaven.test.skip=true: main application code is compiled, but the
  upstream legacy test sources are neither compiled nor run. No test dependencies are rewritten.
  This is not a claim that the upstream test suite passes.
- Compose passes .env variables to the services.
- tomcat/application.properties is an EXTERNAL deployment file. Compose mounts it read-only
  over the deployed application's classpath properties file at runtime. The original file
  under src/main/resources is preserved unchanged. Spring resolves the external file's
  placeholders from the container environment.
- Tomcat health checks the existing /login page, not an added /health endpoint.
- MariaDB imports the original src/main/resources/db_backup.sql on first initialization of
  an empty database volume. Existing data volumes are not reimported automatically.
- Only NGINX publishes a host port. Backend networking stays internal.
- Non-root users, restricted capabilities, read-only root filesystems, resource limits,
  health checks, restart policies and persistent data volumes remain configured.

## What remains unchanged in the application

Original messaging, caching, authentication, upload logic, dependencies, SQL data and UI
are restored. Infrastructure configuration does not rewrite or repair these application features.
The original Elasticsearch links/controllers remain; Elasticsearch itself is not one of the
five requested containers, so those features have no running backend in this deployment.
The original application's messaging is not made durable by merely persisting RabbitMQ data.
Likewise, /login checks HTTP application availability, not cache or messaging roundtrips.
The original application's security limitations and logging behavior are unchanged.

HTTP is unencrypted; use this legacy application in a trusted lab environment.
Do not commit the real .env. Changing .env passwords alone does not update accounts in
already-initialized MariaDB/RabbitMQ volumes.

## Verification performed

Verified all original files against Git, exact source file inventory, absence of custom .sh
files, single-stage Dockerfiles, matching service credentials and valid Compose configuration.
No image build, Maven compilation, application execution or live connectivity test was run
locally, following the request to prepare files only. Complete the build on the Linux VM.
