# 8. 🧪Testing

The backend is tested with **JUnit 5**, **Mockito**, **Spring Boot Test**, **MockMvc**, **Spring Security Test** and `@DataJpaTest`. The tests use an **H2 in-memory database**, so Docker is not needed to run them. Every user story was closed together with its tests.

```bash
./mvnw verify      # all the tests + JaCoCo coverage check
./mvnw test        # only the tests
```

## Summary

| Test type | Annotation / tool | Classes | Tests |
| --- | --- | ---: | ---: |
| Unit tests (services, mappers, security, 2FA, exporters, storage…) | `@ExtendWith(MockitoExtension.class)` and plain JUnit | 50 | **256** |
| Web layer tests (controllers + security rules) | `@WebMvcTest` | 29 | **166** |
| Repository tests (JPA queries) | `@DataJpaTest` | 10 | **41** |
| Integration tests (full application, real HTTP, real JWT) | `@SpringBootTest` + MockMvc | 17 | **51** |
| **Total** | | **106** | **514** |

## Unit tests

Services and helpers are tested alone: repositories, the mail sender and the storage are replaced with **Mockito** mocks.

| Area | Main classes | What is covered |
| --- | --- | --- |
| Catalog | `BrandServiceImplTest`, `ServiceServiceImplTest`, `ClientServiceImplTest`, mappers | CRUD, activate / deactivate, a brand with products cannot be deleted, search and filters |
| Contacts | `ContactServiceImplTest`, `ContactMapperTest` | Save as `NEW`, change the status and the note, the email is sent after saving |
| Rates | `RateCalculatorTest`, `RateServiceImplTest`, `RateQuestionServiceImplTest` | `base × factor + additions`, one option per question, reorder questions |
| Emails | `EmailNotificationServiceTest`, `ContactEmailTemplateTest`, `PasswordResetEmailSenderTest` | Content of every email, what the visitor writes is HTML-escaped, a Gmail error never breaks the contact form |
| Security | `LoginAttemptServiceTest`, `LoginAttemptFilterTest`, `ConfirmationTokenServiceTest`, `ConfirmationInterceptorTest`, `PasswordChangedJwtValidatorTest` | 5 failures → lock, confirmation token valid 5 minutes and only for its admin, old JWTs rejected |
| 2FA | `TotpGeneratorTest`, `SecretCipherTest`, `TwoFactorServiceTest`, `TwoFactorLoginServiceTest` | RFC 6238 codes, AES-GCM encryption, a code works once, recovery codes |
| Accounts | `PasswordResetServiceImplTest`, `UnknownEmailAlarmTest`, `EmailChangeServiceTest`, `AdminUserServiceTest` | Reset links, request limit, alarm, invitations, block / unblock, nobody acts on their own account |
| Files | `ExcelExporterTest`, `PdfExporterTest`, `LocalImageStorageServiceTest`, `SupabaseImageStorageServiceTest` | Excel / PDF content, image type and size, Supabase requests and headers |
| Maintenance | `ExpiredTokenCleanupTest`, `UnusedImageCleanupTest` | Only expired links and images that nothing uses and are older than a day are deleted |

## Web layer tests

Each controller is loaded with `@WebMvcTest` and the real security rules, so these tests also check **who can call each endpoint** and the JSON returned:

- `200` / `201` / `204` with valid data, `400` with invalid data and the `details` of each field.
- `401` without a token and `403` without the `ADMIN` role.
- `403` without `X-Confirm-Token` in every endpoint marked `@RequiresConfirmation`.
- `404` and `409` with the common error format (`GlobalExceptionHandlerTest`).
- CORS only for the frontend origin (`CorsConfigTest`).

## Repository tests

`@DataJpaTest` with H2 checks the JPQL queries: search without upper / lower case and with `%` / `_` escaped, filters by status and active, pagination and order, products of active brands only, the cleanup queries of expired links, the image references of every table, the indexes (`DatabaseOptimizationTest`) and the demo data seeder.

## Integration tests

They start the whole application with H2 and send real HTTP requests through MockMvc, with **real login and real JWTs**:

| Class | Tests | What is tested end to end |
| --- | ---: | --- |
| `AdminUsersIntegrationTest` | 7 | Invite → choose the password → log in; a blocked admin cannot log in nor use the open session; changes need the password and never apply to yourself; delete; list by pages |
| `ConfirmPasswordIntegrationTest` | 6 | With the password confirmed the actions work for 5 minutes; the token of another admin or a made-up one does not work; wrong password; 5 failures lock the confirmation and the login |
| `AdminSearchIntegrationTest` | 6 | Search and filters of every admin list |
| `TwoFactorIntegrationTest` | 5 | Login in two steps, a recovery code works only once, turning 2FA off needs the password and the code, the secret is stored encrypted |
| `ActiveToggleIntegrationTest` | 5 | A hidden brand, product or client disappears from the public website |
| `EmailChangeIntegrationTest` | 4 | The email only changes when the link is opened, it needs the password and a free email, a cancelled change cannot be confirmed |
| `LoginLockoutIntegrationTest` | 3 | 5 wrong passwords → locked even with the right one; a correct login resets the counter; unknown emails are locked too, so nobody can tell which emails exist |
| `PasswordResetIntegrationTest` | 3 | New password with the link of the email; an unknown email gets the same answer and no email; many unknown emails send one alert to the admins |
| `ContactDeleteIntegrationTest` | 3 | Delete a contact with confirmation |
| `BrandServicesPaginationIntegrationTest` | 2 | Pages of products of a brand |
| Other 7 classes | 7 | Application context, rates wizard, export, hero image, mail settings, contact email, change password |

## Coverage

Coverage is measured with **JaCoCo** (`jacoco-maven-plugin` 0.8.13). `./mvnw verify` **fails** if the coverage of the whole project is lower than:

| Metric | Minimum |
| --- | ---: |
| Instructions | **90%** |
| Branches | **80%** |

The report is generated in `target/site/jacoco/index.html`.

### Test results (`./mvnw verify`)

![Result of ./mvnw verify](images/tests-verify.png)

### JaCoCo report

![JaCoCo coverage report 1](images/jacoco-report1.png)

![JaCoCo coverage report 2](images/jacoco-report2.png)

## Postman

The endpoints were also tried by hand with **Postman** (collection in `docs/postman/`, *to be added*).

---

[← 7. 🔌API Reference](API-Reference) • [↑ 1. 🏠Home](Home)
