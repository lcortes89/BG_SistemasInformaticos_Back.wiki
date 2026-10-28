# 6. 🔐Security

The backend is a **stateless REST API** secured with **Spring Security** and **JWT**. The public website does not need an account; only the administrators of the company log in to the panel.

## Overview

| Topic | Implementation |
| --- | --- |
| Login | `POST /api/auth/login` with **HTTP Basic** (email + password), checked by Spring Security |
| Token | **JWT signed with HS512**, valid for **8 hours**, sent as `Authorization: Bearer <token>` |
| Authorization | One role, **`ADMIN`**, read from the `role` claim. `/api/admin/**` and `POST /api/auth/register` need it |
| Sessions | **Stateless**: no server session and no cookies |
| Brute force | **5 wrong passwords → 15 minutes locked** for that email (`429`) |
| Two-step verification | Optional **TOTP** (RFC 6238) with **10 recovery codes**; the secret is encrypted with **AES-256-GCM** |
| Sensitive actions | The admin types the password again; the API gives a **confirmation token valid for 5 minutes** (`X-Confirm-Token`) |
| Passwords | **BCrypt**, 10–72 characters with an uppercase letter, a lowercase letter and a number |
| Links sent by email | Random token; only its **SHA-256 hash** is saved; one use; it expires |
| CSRF | Disabled: the token goes in a header, not in a cookie |
| CORS | Only the frontend origin (`http://localhost:5173` in development, `CORS_ALLOWED_ORIGINS` in production) |
| Secrets | Only in `.env` / server variables, never in Git |
| Errors | Short JSON for 400, 401, 403, 404, 409 and 429, without stack traces |

## Authentication flow

The full sequence is on [`docs/diagrams.md`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/blob/main/docs/diagrams.md#7-login-with-two-step-verification).

1. The frontend sends `POST /api/auth/login` with the header `Authorization: Basic base64(email:password)`.
2. `LoginAttemptFilter` checks first if that email is locked. If it is, the answer is `429` and the password is not even checked.
3. Spring Security loads the admin by email (`JpaUserDetailsService`) and compares the password with the **BCrypt** hash. `PENDING` (invited, no password yet) and `BLOCKED` admins cannot log in.
4. **Without 2FA:** `JwtService` creates the JWT and the API answers `200`:
   ```json
   { "token": "<JWT>", "email": "admin@bgsistemas.es", "role": "ADMIN" }
   ```
5. **With 2FA on:** the API answers `202` with `{ "twoFactorRequired": true, "pendingToken": "..." }`. The pending token is valid for **5 minutes** and only says who is logging in. The frontend asks for the 6-digit code and sends `POST /api/auth/login/2fa` with `pendingToken` and `code` (or a recovery code). If it is right, the API answers with the JWT.
6. In every protected request the JWT is validated: **signature (HS512), expiry** and that it was issued **after the last password change** (`PasswordChangedJwtValidator`). Changing or resetting the password closes every other open session.

### JWT

| Claim | Value |
| --- | --- |
| `iss` | `bgsistemas-api` |
| `sub` | email of the admin |
| `role` | `ADMIN` (converted to `ROLE_ADMIN`) |
| `iat` / `exp` | issue time / issue time + 8 hours |

The secret is `JWT_SECRET` (at least 64 characters), only in `.env`.

## Login lock (brute force)

`LoginAttemptService` counts the failed logins of each email in memory:

- **5 failures in a row → the email is locked for 15 minutes.** The answer is `429 Too Many Requests` with the minutes left.
- Wrong 2FA codes and wrong passwords in the **password confirmation** count for the same lock, and the counter is only reset when the login is fully finished.
- It keeps at most 10,000 emails, so a bot cannot fill the memory.

## Two-step verification (2FA)

Each admin can turn it on from **My account**:

1. `POST /api/admin/account/2fa/setup` creates a secret and returns it with the `otpauth://` URI that the frontend shows as a **QR code**.
2. The admin scans it with an authenticator app and sends the first code to `POST /api/admin/account/2fa/enable`.
3. The API turns 2FA on and returns **10 recovery codes**, shown **only once**. They are saved as BCrypt hashes and each one works once.

Security details:

- The secret is saved **encrypted with AES-256-GCM** (`SecretCipher`); the key is `TOTP_ENCRYPTION_KEY`, only in `.env`. A copy of the database is not enough to generate codes.
- Codes of the previous and next 30 seconds are accepted (clock differences), and **each code works only once** (`totp_last_step`).
- Turning 2FA off needs the password confirmation. If an admin loses the phone and the codes, another admin can **reset their 2FA**.

## Password confirmation for sensitive actions

Destructive or important actions ask for the password again, even with a valid JWT. The sequence is on [`docs/diagrams.md`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/blob/main/docs/diagrams.md#8-password-confirmation-for-sensitive-actions).

1. The frontend sends `POST /api/admin/account/confirm` with the password (and the 2FA code when 2FA is on).
2. The API returns `{ "confirmToken": "...", "expiresInSeconds": 300 }`. The token is valid for **5 minutes** and only for that admin.
3. The frontend repeats the action with the header `X-Confirm-Token`.
4. `ConfirmationInterceptor` checks the header **in the server** before every method marked with `@RequiresConfirmation`. Without it the answer is `403`, also when someone calls the API directly.

Actions protected with `@RequiresConfirmation`:

- Delete a brand, product, client, contact, rate question or rate option.
- Invite, block, unblock, delete an admin or reset their 2FA; register an admin.
- Change the mail settings.
- Change the own email; turn 2FA off.

## Passwords and email links

- Passwords are hashed with `BCryptPasswordEncoder`; the hash is never returned.
- **Password policy** (`PasswordPolicy`): 10 to 72 characters (72 is the BCrypt limit), with an uppercase letter, a lowercase letter and a number.
- **Forgot password:** `POST /api/auth/forgot-password` always answers the same, so nobody can find out which emails are admins. The link is valid for **30 minutes**, and an email can ask for at most **3 links every 15 minutes**.
- **Unknown email alarm:** when there are 10 or more requests with emails that are not admins in 15 minutes, the admins receive **one** summary email (`UnknownEmailAlarm`).
- **Invitations:** a new admin is created as `PENDING` and receives a link valid for **24 hours** to choose the password.
- **Email change:** the link goes to the **new** email (valid for **1 hour**) and a notice goes to the old one; the email only changes when the link is opened, and then every open session is closed.
- All these links are random tokens; the database only keeps their **SHA-256 hash**, they work **once** and the expired ones are deleted every night.

## Administrators

| Rule | Why |
| --- | --- |
| An admin cannot block, delete or reset the 2FA of **their own account** (that is done in "My account") | The admin doing the action is always active, so the panel always has someone who can enter |
| Every change (invitation, block, unblock, 2FA reset, delete) is **emailed to all the active admins** | Nobody can make changes without the others knowing |
| A blocked or invited (`PENDING`) admin cannot log in, and blocking closes the sessions already open | Blocking has an immediate effect |
| A blocked admin cannot get back in with "Forgot password" or an email change link | The block cannot be skipped |

## Access rules

| Endpoint | Public | `ADMIN` |
| --- | :---: | :---: |
| `GET /api/brands/**`, `/api/services/**`, `/api/clients/**`, `/api/settings/**`, `/uploads/**` | ✅ | ✅ |
| `GET /api/rates/steps`, `POST /api/rates/calculate` | ✅ | ✅ |
| `POST /api/contacts` | ✅ | ✅ |
| `POST /api/auth/login`, `/login/2fa`, `/forgot-password`, `/reset-password`, `/confirm-email` | ✅ | ✅ |
| `POST /api/auth/register` | ❌ 401 | ✅ + confirmation |
| `/api/admin/**` | ❌ 401 | ✅ |

```java
.requestMatchers(HttpMethod.GET, "/api/services/**", "/api/brands/**", "/api/clients/**").permitAll()
.requestMatchers(HttpMethod.POST, "/api/contacts").permitAll()
.requestMatchers(HttpMethod.POST, "/api/auth/register").hasRole("ADMIN")
.requestMatchers("/api/admin/**").hasRole("ADMIN")
.anyRequest().authenticated()
```

## Input validation and uploads

- Every request body is a `record` validated with **Bean Validation** (`@NotBlank`, `@Email`, `@Size`, `@Pattern`, `@Min`, `@Max`, `@AssertTrue`…). The contact form needs the **GDPR consent**.
- Business rules are checked in the server too, not only in the frontend.
- Searches escape the `%` and `_` wildcards (`SearchText`) and use JPQL parameters, so there is no SQL injection.
- **Images:** only JPG, PNG and WebP up to **2 MB**. The API gives each file a new random name (UUID), so a file can never overwrite another one or choose its path.

## Secrets

| Secret | Where |
| --- | --- |
| `JWT_SECRET`, `TOTP_ENCRYPTION_KEY` | `.env` |
| Database and Gmail passwords | `.env` |
| `SUPABASE_SERVICE_KEY` | `.env` / server variables, never in the frontend |

`.env` is in `.gitignore`; the repository only has `.env.example` with example values. In production every value comes from environment variables (`application-prod.yml`) and the database connection uses **SSL** (`sslmode=require`).

## Error responses

`GlobalExceptionHandler`, `JsonAuthenticationEntryPoint` and `JsonAccessDeniedHandler` answer always with the same JSON:

```json
{
  "status": 404,
  "error": "Not Found",
  "message": "Brand with id 99 not found",
  "path": "/api/admin/brands/99",
  "timestamp": "2026-10-27T10:15:30",
  "details": null
}
```

`details` is only filled for validation errors (`field → message`).

| Status | When |
| --- | --- |
| `400` | Invalid input or a broken business rule |
| `401` | Missing, invalid or expired token, or wrong credentials |
| `403` | Not an admin, or a sensitive action without a valid `X-Confirm-Token` |
| `404` | Resource not found |
| `409` | Conflict: duplicate email, brand with products, last active admin… |
| `429` | Locked after 5 wrong passwords or codes (login, 2FA or password confirmation) |
| `500` | Unexpected error, with a generic message |

---

[← 5. 🏛️Architecture](Architecture) • [↑ 1. 🏠Home](Home) • [7. 🔌API Reference →](API-Reference)
