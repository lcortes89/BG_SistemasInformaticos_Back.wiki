# 2. 🚀Getting Started

A step-by-step guide to clone, configure and run the Spring Boot backend on your computer.

## Requirements

- **Java 21** (JDK)
- **Git**
- **Docker Desktop**: runs the MySQL database defined in `docker-compose.yml`
- An IDE: IntelliJ IDEA or Visual Studio Code
- Optional: **Postman** to try the API, and a **Gmail account with an app password** to send emails

The project includes the **Maven Wrapper** (`mvnw` / `mvnw.cmd`), so you do not need to install Maven.

## 1. Clone the repository

```bash
git clone https://github.com/lcortes89/BG_SistemasInformaticos_Back.git
cd BG_SistemasInformaticos_Back
```

## 2. Create the `.env` file

The secrets are never written in the code. Copy the example file and fill in your own values:

```bash
cp .env.example .env
```

`.env` is in `.gitignore`: **never commit it**. Spring reads it automatically (`spring.config.import: optional:file:.env[.properties]`).

| Variable | Required | What it is |
| --- | :---: | --- |
| `DB_ROOT_PASSWORD` | ✅ | Root password of the MySQL container |
| `DB_USER` / `DB_PASSWORD` | ✅ | User and password the API uses to connect to MySQL |
| `JWT_SECRET` | ✅ | Key that signs the JWTs (HS512): a long random text of **at least 64 characters** |
| `TOTP_ENCRYPTION_KEY` | ✅ | AES key that encrypts the 2FA secrets: 32 random bytes in Base64 (`openssl rand -base64 32`) |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | ✅ | First administrator, created at start-up if it does not exist |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | Optional | Gmail account and its **app password** (not the normal password) to send emails |
| `MAIL_TO` | Optional | Email that receives the "new contact" notifications (it can also be changed from the panel) |
| `STORAGE_TYPE` | Optional | `local` (default, `uploads/` folder) or `supabase` |
| `SUPABASE_URL` / `SUPABASE_SERVICE_KEY` / `SUPABASE_BUCKET` | Only with `supabase` | Supabase Storage project, secret key and bucket (`images`) |

Without the `MAIL_*` values the API works, but it does not send emails (contacts are still saved).

## 3. Start the database

Open Docker Desktop and run:

```bash
docker compose up -d
```

This starts **MySQL 8** (`bgsistemas-db`) on port `3306` with the database `bgsistemas`. The data is kept in the Docker volume `db_data`.

## 4. Run the API

```bash
./mvnw spring-boot:run          # Git Bash, macOS, Linux
.\mvnw.cmd spring-boot:run      # Windows PowerShell
```

The API starts on **http://localhost:8080** with the `dev` profile:

- Hibernate creates or updates the tables (`ddl-auto: update`).
- `DataSeeder` (only `dev`) loads the **real catalog** (brands, products and clients) only when the database is empty, so restarting never duplicates data.
- `RateQuestionInitializer` creates the 5 questions of the rates wizard when there are none.
- `AdminInitializer` creates the first admin from `ADMIN_EMAIL` / `ADMIN_PASSWORD` when there is no admin yet.
- CORS allows the frontend on `http://localhost:5173`.

Check it: open http://localhost:8080/api/brands, it returns the brands as JSON.

## 5. Run the tests

```bash
./mvnw verify
```

`verify` runs all the tests and then the **JaCoCo** check: the build fails if the coverage is lower than **90% of instructions** or **80% of branches**. The tests use an **H2 in-memory database**, so Docker does not need to be running. The HTML report is in `target/site/jacoco/index.html`.

Only the tests: `./mvnw test`.

## 6. Connect the frontend

Start the [frontend](https://github.com/lcortes89/BG_SistemasInformaticos_Front) on `http://localhost:5173` and log in to the panel at `/admin` with the admin of `.env`.

## Profiles

| Profile | Database | When |
| --- | --- | --- |
| `dev` (default) | MySQL 8 in Docker | Local development. Shows the SQL, loads the demo catalog |
| `prod` | PostgreSQL on **Supabase** | Production. Every value comes from environment variables, `ddl-auto: validate` |
| tests | H2 in memory | `./mvnw test` / `verify`, configured in `src/test/resources/application.yml` |

To try the `prod` profile with PostgreSQL in Docker (`docker compose --profile postgres up -d`) and to deploy it on Supabase, follow [`docs/supabase.md`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/blob/main/docs/supabase.md).

## Project configuration

| Item | Value |
| --- | --- |
| Spring Boot | 4.1.1 |
| Java | 21 |
| Port | 8080 |
| Base path | `/api` (public) and `/api/admin` (administrators) |
| Uploaded images | `uploads/` folder, served at `/uploads/**` (or Supabase Storage) |
| Max. upload | 2 MB, JPG / PNG / WebP |

| Dependency | Purpose |
| --- | --- |
| `spring-boot-starter-web` | REST controllers (Spring MVC) |
| `spring-boot-starter-data-jpa` | Persistence with JPA / Hibernate |
| `spring-boot-starter-security` | Authentication and authorization |
| `spring-boot-starter-security-oauth2-resource-server` | JWT encoding and validation (Nimbus) |
| `spring-boot-starter-validation` | Bean Validation of the request DTOs |
| `spring-boot-starter-mail` | Emails through Gmail SMTP |
| `mysql-connector-j` | MySQL driver (development) |
| `postgresql` | PostgreSQL driver (production on Supabase) |
| `poi-ooxml` | Excel exports |
| `openpdf` | PDF exports |
| `lombok` | Less boilerplate in the entities |
| `h2` | In-memory database for the tests |
| `spring-boot-starter-test`, `spring-security-test`, `spring-boot-data-jpa-test`, `spring-boot-webmvc-test` | Testing |
| `jacoco-maven-plugin` | Coverage report and minimum coverage check |

## Common problems

| Problem | Solution |
| --- | --- |
| `Communications link failure` at start-up | MySQL is not running: open Docker Desktop and run `docker compose up -d` |
| `Port 3306 is already in use` | Another MySQL is running on your computer: stop it or change the port in `docker-compose.yml` |
| `Could not resolve placeholder 'JWT_SECRET'` | The `.env` file is missing or is not in the project root |
| The contact emails are not sent | Check `MAIL_USERNAME` and `MAIL_PASSWORD`: Gmail needs an **app password** (2-Step Verification on in the Google account) |
| `./mvnw: Permission denied` | Run `chmod +x mvnw` |
| `verify` fails with "coverage checks have not been met" | A new class has no tests: add them until the coverage is back above the minimum |

---

[↑ 1. 🏠Home](Home) • [3. 📋Project Management & User Stories →](Project-Management-&-User-Stories)
