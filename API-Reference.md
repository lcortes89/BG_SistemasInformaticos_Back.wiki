# 7. 🔌API Reference

The backend exposes a REST API under `/api`. Public endpoints are under `/api/...` and the administration endpoints under `/api/admin/...`.

**Local base URL:** `http://localhost:8080`

- Requests with a body use `Content-Type: application/json` (except the image upload, `multipart/form-data`).
- Endpoints marked **Admin** need the header `Authorization: Bearer <token>` and the `ADMIN` role.
- Endpoints marked **🔒 Confirm** also need the header `X-Confirm-Token` (see [Password confirmation](#password-confirmation)).
- Errors always use the same JSON format, described on the [Security](Security#error-responses) page.
- The examples use illustrative values.

---

## Pagination

The paginated lists accept `page` (starts at `0`) and `size` (at most 50), and return:

```json
{
  "content": [ ... ],
  "page": 0,
  "size": 10,
  "totalElements": 23,
  "totalPages": 3,
  "last": false
}
```

The admin lists also accept `q` (search text, upper / lower case ignored) and the filters of each table.

---

## Authentication

| Method | Endpoint | Access | Success response |
| --- | --- | --- | --- |
| POST | `/api/auth/login` | Public (HTTP Basic) | `200` JWT · `202` 2FA code needed |
| POST | `/api/auth/login/2fa` | Public (pending token) | `200` JWT |
| POST | `/api/auth/register` | Admin · 🔒 Confirm | `201` new admin |
| POST | `/api/auth/forgot-password` | Public | `202` always (whether the email exists or not) |
| POST | `/api/auth/reset-password` | Public (link token) | `204` |
| POST | `/api/auth/confirm-email` | Public (link token) | `200` new email |

#### Login

```http
POST /api/auth/login
Authorization: Basic YWRtaW5AYmdzaXN0ZW1hcy5lczpQYXNzd29yZDEyMw==
```

`200 OK` without 2FA:

```json
{ "token": "<JWT>", "email": "admin@bgsistemas.es", "role": "ADMIN", "twoFactorRequired": null, "pendingToken": null }
```

`202 Accepted` with 2FA on:

```json
{ "token": null, "email": null, "role": null, "twoFactorRequired": true, "pendingToken": "<5 minutes>" }
```

Wrong credentials → `401`. After 5 failures → `429` for 15 minutes.

#### Second step (2FA)

```json
{ "pendingToken": "<from the login>", "code": "123456" }
```

`code` is the 6-digit code of the authenticator app or one of the recovery codes. Returns the same body as a login without 2FA.

#### Forgot / reset password

```json
{ "email": "admin@bgsistemas.es" }
```

```json
{ "token": "<from the email link>", "newPassword": "NewPassword123" }
```

The new password needs 10–72 characters with an uppercase letter, a lowercase letter and a number. An invalid or expired link → `400`.

#### Confirm email change

```json
{ "token": "<from the email link>" }
```

Returns `{ "email": "new@bgsistemas.es" }`.

---

## Public website

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/brands` | Public | Active brands |
| GET | `/api/brands/{id}/services?page=0&size=4` | Public | Active products of a brand (paginated) |
| GET | `/api/services?featured=true` | Public | Products; `featured=true` only the featured ones (home page) |
| GET | `/api/clients?page=0&size=6` | Public | Published clients (paginated) |
| GET | `/api/settings/hero` | Public | Hero image of the public pages |
| GET | `/api/rates/steps` | Public | Active questions of the rates wizard with their options |
| POST | `/api/rates/calculate` | Public | Estimated monthly price |
| POST | `/api/contacts` | Public | Send the contact form (`201`) |
| GET | `/uploads/{file}` | Public | Uploaded images (when the storage is local) |

#### Product (`ServiceDTO`)

```json
{
  "id": 1,
  "name": "BDP One",
  "description": "POS software for restaurants",
  "imageUrl": "https://...",
  "brandId": 1,
  "brandName": "BDP",
  "longDescription": "...",
  "features": ["Table map", "Kitchen screen"],
  "sectors": ["Restaurants", "Bars"],
  "officialUrl": "https://www.bdpcenter.com/bdp-one/"
}
```

#### Rates wizard

`GET /api/rates/steps` returns each question with its options (the prices are not sent to the browser):

```json
[
  {
    "id": 1,
    "title": "Business",
    "question": "What kind of business do you have?",
    "hint": "...",
    "options": [ { "id": 1, "icon": "🍽️", "label": "Restaurant", "description": "..." } ]
  }
]
```

`POST /api/rates/calculate` receives the chosen option of each question:

```json
{ "optionIds": [1, 5, 9, 12, 15] }
```

```json
{ "monthlyPrice": 89.90, "basePrice": 59.90, "factor": 1.20, "additions": 18.02 }
```

`monthlyPrice = basePrice × factor + additions`.

#### Contact form

```json
{
  "name": "Ana López",
  "email": "ana@example.com",
  "phone": "600123123",
  "interestedService": "BDP One",
  "message": "I would like a demo.",
  "gdprConsent": true
}
```

`name` (max. 100), `email` and `message` (max. 2000) are required, and `gdprConsent` must be `true`. The contact is saved as `NEW` and the business receives an email in the background.

---

## Administration: dashboard and contacts

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/admin/summary` | Admin | Counters and the latest contacts |
| GET | `/api/admin/contacts?status=NEW&q=ana&page=0&size=10` | Admin | Contacts, newest first |
| PATCH | `/api/admin/contacts/{id}` | Admin | Change the status and / or the note |
| DELETE | `/api/admin/contacts/{id}` | Admin · 🔒 Confirm | Delete a contact (`204`) |

```json
{ "status": "CONTACTED", "note": "Called on Monday, sending a quote." }
```

Statuses: `NEW`, `CONTACTED`, `ARCHIVED`. Only the fields sent are changed.

---

## Administration: catalog

The three tables work the same way:

| Method | Brands | Products | Clients | Description |
| --- | --- | --- | --- | --- |
| GET | `/api/admin/brands` | `/api/admin/services` | `/api/admin/clients` | Paginated list with `q` and `active` (products also `brandId`) |
| POST | `/api/admin/brands` | `/api/admin/services` | `/api/admin/clients` | Create (`201`) |
| PUT | `/api/admin/brands/{id}` | `/api/admin/services/{id}` | `/api/admin/clients/{id}` | Edit |
| PATCH | `/api/admin/brands/{id}/active` | `/api/admin/services/{id}/active` | `/api/admin/clients/{id}/active` | Show / hide on the website: `{ "active": false }` (for clients it changes `published`) |
| DELETE | `/api/admin/brands/{id}` 🔒 | `/api/admin/services/{id}` 🔒 | `/api/admin/clients/{id}` 🔒 | Delete (`204`) |
| GET | `/api/admin/brands/export` | `/api/admin/services/export` | `/api/admin/clients/export` | Download with `format=xlsx` or `format=pdf` and the same filters |

All of them need **Admin**; the deletes also need **🔒 Confirm**. A brand with products cannot be deleted (`409`): deactivate it instead.

#### Brand

```json
{ "name": "BDP", "description": "POS software", "category": "Software", "logoUrl": "https://...", "active": true }
```

#### Product

```json
{
  "name": "BDP One",
  "description": "POS software for restaurants",
  "imageUrl": "https://...",
  "featured": true,
  "brandId": 1,
  "longDescription": "...",
  "features": ["Table map"],
  "sectors": ["Restaurants"],
  "officialUrl": "https://www.bdpcenter.com/bdp-one/",
  "active": true
}
```

At most 6 features (100 characters each) and 6 sectors (40 characters each); `officialUrl` empty or starting with `http://` / `https://`.

#### Client

```json
{ "name": "Café Central", "businessType": "Cafeteria", "testimonial": "...", "logoUrl": "https://...", "rating": 5, "published": true }
```

---

## Administration: rates wizard

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/admin/rate-questions` | Admin | All the questions with their options and prices |
| POST | `/api/admin/rate-questions` | Admin | Create a question (`201`) |
| PUT | `/api/admin/rate-questions/order` | Admin | New order: `{ "ids": [3, 1, 2] }` |
| PUT | `/api/admin/rate-questions/{id}` | Admin | Edit a question |
| DELETE | `/api/admin/rate-questions/{id}` | Admin · 🔒 Confirm | Delete a question and its options |
| POST | `/api/admin/rate-questions/{id}/options` | Admin | Add an option (`201`) |
| PUT | `/api/admin/rate-questions/options/{optionId}` | Admin | Edit an option |
| DELETE | `/api/admin/rate-questions/options/{optionId}` | Admin · 🔒 Confirm | Delete an option |

```json
{ "title": "Business", "question": "What kind of business do you have?", "hint": "...", "active": true }
```

```json
{ "icon": "🍽️", "label": "Restaurant", "description": "...", "amount": 59.90, "adjustmentType": "BASE" }
```

`adjustmentType`: `BASE` (base price), `FACTOR` (multiplies) or `ADDITION` (adds euros).

---

## Administration: images and settings

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/api/admin/uploads` | Admin | Upload an image (`multipart/form-data`, field `file`) → `201 { "url": "..." }` |
| PUT | `/api/admin/settings/hero` | Admin | Change the hero image: `{ "imageUrl": "..." }` |
| DELETE | `/api/admin/settings/hero` | Admin | Back to the default hero image (`204`) |
| GET | `/api/admin/settings/mail` | Admin | Who receives the notifications and the sender name |
| PUT | `/api/admin/settings/mail` | Admin · 🔒 Confirm | Change them: `{ "notifyEmail": "...", "senderName": "..." }` |
| POST | `/api/admin/settings/mail/test` | Admin | Send a test email (`204`) |

Images: JPG, PNG or WebP, at most 2 MB. The URL points to `/uploads/...` or to Supabase Storage, depending on `STORAGE_TYPE`.

---

## Administration: administrators

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/api/admin/users?q=ana&status=PENDING&page=0&size=5` | Admin | Admins by email |
| POST | `/api/admin/users/invitations` | Admin · 🔒 Confirm | Invite: `{ "email": "..." }` → `201` |
| POST | `/api/admin/users/{id}/invitation` | Admin | Resend the invitation (`204`) |
| PUT | `/api/admin/users/{id}/block` | Admin · 🔒 Confirm | Block |
| PUT | `/api/admin/users/{id}/unblock` | Admin · 🔒 Confirm | Unblock |
| DELETE | `/api/admin/users/{id}/2fa` | Admin · 🔒 Confirm | Reset the 2FA of another admin |
| DELETE | `/api/admin/users/{id}` | Admin · 🔒 Confirm | Delete (`204`) |

```json
{ "id": 2, "email": "ana@bgsistemas.es", "status": "ACTIVE", "twoFactorEnabled": true, "lastLoginAt": "2026-10-27T09:12:00Z", "you": false }
```

Statuses: `ACTIVE`, `PENDING` (invited) and `BLOCKED`. An admin cannot use these actions on their own account (`409`).

---

## Administration: my account

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/api/admin/account/confirm` | Admin | Confirm the password → confirmation token |
| PUT | `/api/admin/account/password` | Admin | Change the password → new JWT |
| POST | `/api/admin/account/email` | Admin · 🔒 Confirm | Ask for an email change → `202` |
| GET | `/api/admin/account/email` | Admin | Email change waiting for confirmation |
| DELETE | `/api/admin/account/email` | Admin | Cancel it (`204`) |
| GET | `/api/admin/account/2fa` | Admin | `{ "enabled": true, "recoveryCodesLeft": 8 }` |
| POST | `/api/admin/account/2fa/setup` | Admin | New secret + `otpauth://` URI for the QR code |
| POST | `/api/admin/account/2fa/enable` | Admin | Turn 2FA on with the first code → 10 recovery codes |
| DELETE | `/api/admin/account/2fa` | Admin · 🔒 Confirm | Turn 2FA off (`204`) |

#### Password confirmation

```json
{ "password": "Password123", "code": "123456" }
```

`code` is only needed when 2FA is on. Answer:

```json
{ "confirmToken": "<token>", "expiresInSeconds": 300 }
```

Send it in the header `X-Confirm-Token` of the endpoints marked 🔒. Without it, or when it has expired → `403`.

#### Change password

```json
{ "currentPassword": "Password123", "newPassword": "NewPassword456" }
```

Returns `{ "token": "<new JWT>" }`: the JWTs issued before stop working, so the other devices are logged out.

---

## Postman

A Postman collection with every endpoint is included in the repository: `docs/postman/` *(to be added)*.

---

[← 6. 🔐Security](Security) • [↑ 1. 🏠Home](Home) • [8. 🧪Testing →](Testing)
