# 4. 🗺️Analysis and Diagrams

The diagrams are written in [Mermaid](https://mermaid.js.org/), so GitHub draws them from the text and they are always up to date with the code. The same diagrams are in the repository ([`docs/diagrams.md`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/blob/main/docs/diagrams.md)) and as PNG images in [`docs/diagrams/`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/tree/main/docs/diagrams).

## Analysis

The website has two kinds of users:

- **Visitors** (no account): browse brands and products, use the rates wizard, read the clients' testimonials and send the contact form.
- **Administrators** (`ADMIN` role): manage the catalog, the contacts, the rates wizard, the settings and the other administrators from the private panel.

From these needs come the main entities:

| Entity | Table | What it stores |
| --- | --- | --- |
| Brand | `brand` | Official brands the company distributes, with category and logo |
| Service | `service` | Products of each brand, with the full product sheet |
| Client | `client` | Success stories: testimonial, rating 1–5 and if they are published |
| Contact | `contact` | Messages of the contact form, with status and an internal note |
| RateQuestion / RateOption | `rate_question`, `rate_option` | Questions of the rates wizard and the price rule of each answer |
| User | `users` | Administrators: email, BCrypt password, status and 2FA |
| PasswordResetToken | `password_reset_token` | Links to reset the password and to accept an invitation |
| EmailChangeToken | `email_change_token` | Links to confirm a new email |
| RecoveryCode | `recovery_codes` | 2FA recovery codes (BCrypt) |
| SiteSetting | `site_setting` | Website settings as key / value (hero image, mail settings) |

### Relationships (cardinality)

- **Brand (1) — (N) Service:** a brand offers many products; each product belongs to one brand. A brand with products cannot be deleted (409).
- **RateQuestion (1) — (N) RateOption:** each question has one or more options; deleting a question deletes its options.
- **User (1) — (N) PasswordResetToken / EmailChangeToken / RecoveryCode:** they are deleted with the admin.
- `client`, `contact` and `site_setting` have no foreign keys.

## 1. Entity-relationship diagram

Eleven tables. Foreign keys:

- `brand` 1 — 0..N `service` (`service.brand_id`). A brand with products cannot be deleted (409).
- `rate_question` 1 — 1..N `rate_option` (`rate_option.question_id`). Deleting a question deletes its options.
- `users` 1 — 0..N `password_reset_token`, `email_change_token` and `recovery_codes` (`user_id`). They are deleted with the admin.

Notes:

- `contact.interested_service` stores the product **name** as text on purpose: the lead keeps its history even if the product is deleted.
- Secrets are never stored in clear: passwords and recovery codes as BCrypt hashes, link tokens as SHA-256 hashes, and the 2FA secret encrypted with AES-256-GCM (the key is only in `.env`).
- Columns added later are nullable so the existing rows keep working: `service.active` null = active, `users.status` null = ACTIVE, `users.totp_enabled` null = off.
- Indexes (BGSI-326): `contact (status, created_at)` and `contact (created_at)` for the admin list; `expires_at` in both link tables for the nightly cleanup. Unique: `users.email`, `token_hash` of both link tables.
- In production (PostgreSQL on Supabase) the tables live in their own schema `app`, not in the public one.

```mermaid
erDiagram
    BRAND ||--o{ SERVICE : "offers"
    RATE_QUESTION ||--|{ RATE_OPTION : "has"
    USERS ||--o{ PASSWORD_RESET_TOKEN : "asks"
    USERS ||--o{ EMAIL_CHANGE_TOKEN : "asks"
    USERS ||--o{ RECOVERY_CODES : "keeps"

    BRAND {
        BIGINT id PK
        VARCHAR name
        VARCHAR description
        VARCHAR category
        VARCHAR logo_url
        BOOLEAN active
    }
    SERVICE {
        BIGINT id PK
        VARCHAR name
        VARCHAR description
        VARCHAR long_description "max 2000"
        VARCHAR features "list as text"
        VARCHAR sectors "list as text"
        VARCHAR image_url
        VARCHAR official_url
        BOOLEAN featured
        BOOLEAN active "null = active"
        BIGINT brand_id FK
    }
    CLIENT {
        BIGINT id PK
        VARCHAR name
        VARCHAR business_type
        VARCHAR testimonial "max 1000"
        VARCHAR logo_url
        INT rating "1 to 5"
        BOOLEAN published
    }
    CONTACT {
        BIGINT id PK
        VARCHAR name
        VARCHAR email
        VARCHAR phone
        VARCHAR interested_service "text, not FK"
        VARCHAR message "max 2000"
        BOOLEAN gdpr_consent
        ENUM status "NEW CONTACTED ARCHIVED"
        DATETIME created_at "indexed"
        VARCHAR note "max 1000"
    }
    RATE_QUESTION {
        BIGINT id PK
        VARCHAR title "max 40"
        VARCHAR question "max 150"
        VARCHAR hint
        INT position
        BOOLEAN active
    }
    RATE_OPTION {
        BIGINT id PK
        BIGINT question_id FK
        VARCHAR icon "max 16"
        VARCHAR label "max 100"
        VARCHAR description
        DECIMAL amount "10,2 euros"
        ENUM adjustment_type "BASE FACTOR ADDITION"
        INT position
    }
    USERS {
        BIGINT id PK
        VARCHAR email UK
        VARCHAR password "BCrypt hash"
        ENUM role "ADMIN"
        ENUM status "ACTIVE PENDING BLOCKED"
        TIMESTAMP password_changed_at "older JWTs rejected"
        VARCHAR totp_secret "AES-256-GCM"
        BOOLEAN totp_enabled
        BIGINT totp_last_step "a code is used once"
        TIMESTAMP last_login_at
    }
    PASSWORD_RESET_TOKEN {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR token_hash UK "SHA-256"
        TIMESTAMP created_at
        TIMESTAMP expires_at "indexed"
        TIMESTAMP used_at
    }
    EMAIL_CHANGE_TOKEN {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR new_email
        VARCHAR token_hash UK "SHA-256"
        TIMESTAMP created_at
        TIMESTAMP expires_at "indexed"
        TIMESTAMP used_at
    }
    RECOVERY_CODES {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR code_hash "BCrypt"
        TIMESTAMP used_at
    }
    SITE_SETTING {
        VARCHAR setting_key PK "max 100"
        VARCHAR setting_value "hero photo, mail settings"
    }
```

## 2. Domain class diagram

JPA entities (`@Entity`) and their enums.

- `Service → Brand`: unidirectional many-to-one association (`@ManyToOne(fetch = LAZY)`).
- `RateQuestion ◆— RateOption`: bidirectional composition (`@OneToMany(cascade = ALL, orphanRemoval = true)`).
- `PasswordResetToken`, `EmailChangeToken`, `RecoveryCode → User`: unidirectional many-to-one (`@ManyToOne(fetch = LAZY)`). `User` does not know them, so loading an admin never loads its links.

```mermaid
classDiagram
    direction LR
    class Brand {
        -Long id
        -String name
        -String description
        -String category
        -String logoUrl
        -boolean active
    }
    class Service {
        -Long id
        -String name
        -String description
        -String longDescription
        -List~String~ features
        -List~String~ sectors
        -String imageUrl
        -String officialUrl
        -boolean featured
        -Boolean active
        -Brand brand
        +isActive() boolean
    }
    class Client {
        -Long id
        -String name
        -String businessType
        -String testimonial
        -String logoUrl
        -Integer rating
        -boolean published
    }
    class Contact {
        -Long id
        -String name
        -String email
        -String phone
        -String interestedService
        -String message
        -boolean gdprConsent
        -ContactStatus status
        -LocalDateTime createdAt
        -String note
    }
    class RateQuestion {
        -Long id
        -String title
        -String question
        -String hint
        -int position
        -boolean active
        -List~RateOption~ options
    }
    class RateOption {
        -Long id
        -RateQuestion question
        -String icon
        -String label
        -String description
        -BigDecimal amount
        -AdjustmentType adjustmentType
        -int position
    }
    class User {
        -Long id
        -String email
        -String password
        -Role role
        -UserStatus status
        -Instant passwordChangedAt
        -String totpSecret
        -Boolean totpEnabled
        -Long totpLastStep
        -Instant lastLoginAt
        +isActive() boolean
        +isTotpEnabled() boolean
    }
    class PasswordResetToken {
        -Long id
        -User user
        -String tokenHash
        -Instant createdAt
        -Instant expiresAt
        -Instant usedAt
        +isUsable(Instant) boolean
    }
    class EmailChangeToken {
        -Long id
        -User user
        -String newEmail
        -String tokenHash
        -Instant createdAt
        -Instant expiresAt
        -Instant usedAt
    }
    class RecoveryCode {
        -Long id
        -User user
        -String codeHash
        -Instant usedAt
    }
    class SiteSetting {
        -String key
        -String value
    }
    class ContactStatus {
        <<enumeration>>
        NEW
        CONTACTED
        ARCHIVED
    }
    class AdjustmentType {
        <<enumeration>>
        BASE
        FACTOR
        ADDITION
    }
    class Role {
        <<enumeration>>
        ADMIN
    }
    class UserStatus {
        <<enumeration>>
        ACTIVE
        PENDING
        BLOCKED
    }
    Brand "1" <-- "0..*" Service : brand
    RateQuestion "1" *-- "1..*" RateOption : options
    User "1" <-- "0..*" PasswordResetToken : user
    User "1" <-- "0..*" EmailChangeToken : user
    User "1" <-- "0..*" RecoveryCode : user
    Contact --> ContactStatus
    RateOption --> AdjustmentType
    User --> Role
    User --> UserStatus
```

## More diagrams

The repository has 6 more diagrams that explain specific parts of the backend: the architecture, the layers of one feature (Contact), the Strategy pattern of the Excel / PDF exports, the image storage (local folder or Supabase), the login with two-step verification and the password confirmation for sensitive actions. They are in [`docs/diagrams.md`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/blob/main/docs/diagrams.md) and as PNG images in [`docs/diagrams/`](https://github.com/lcortes89/BG_SistemasInformaticos_Back/tree/main/docs/diagrams).

---

[← 3. 📋Project Management & User Stories](Project-Management-&-User-Stories) • [↑ 1. 🏠Home](Home) • [5. 🏛️Architecture →](Architecture)
