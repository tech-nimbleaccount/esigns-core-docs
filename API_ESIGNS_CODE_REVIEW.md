## Code Review — src and config (Phase 1 and Phase 2)

Date: 2025-11-03

This document summarizes findings for each file in `src` and `config`, focusing on:

- Phase 1: static URLs, commented code, unused imports
- Phase 2: spelling mistakes, file/variable naming, complex/long methods, N+1 patterns, error handling, possible memory leaks

Legend of flags used:

- StaticURLs: Hardcoded http/https URLs
- LocalhostURLs: Hardcoded localhost URLs
- CommentedCode: Significant commented-out code / TODOs
- TODOs: TODO/FIXME markers
- AsyncMapCheck: Uses `.map(async ...)` patterns (verify `Promise.all`/await)
- AwaitMapMisuse: `await something.map(...)` (should use `Promise.all`)
- Typo(creat): Usage of `creat(` instead of `create(` or API named that way
- HardcodedSecrets: Keys/credentials hard-coded
- InconsistentNaming: File/class naming inconsistencies
- LongComplex: File likely overly large or with long/complex methods
- ErrorHandling(Good): Centralized/structured error handling present
- MemLeakRisk: Potential long-lived resource without explicit teardown
- NoIssues(AutoScan): No issues detected by automated heuristics

Note: “Role” is inferred from path/name without deep manual review unless otherwise referenced.

### High-priority hotspots

- `src/utils/brevo.ts`: StaticURLs, HardcodedSecrets, CommentedCode. Must move API key and sender email into env/config, avoid logging full response bodies.
- `src/helpers/easyCronHelper.ts`: StaticURLs (v1 easycron REST), TODOs; prefer `config.easycron.base_url` for all versions and robust error handling.
- `src/helpers/cronJobHelper.ts`: StaticURLs (cron-job.org). Move base URL to config.
- `config/outlookConfig.ts`: StaticURLs/LocalhostURLs and insecure default client credentials; read from env only.
- Async iteration fixes needed in several controllers/helpers (see flags: AsyncMapCheck / AwaitMapMisuse), especially:
  - `src/controllers/workflowResponseController.ts`
  - `src/controllers/companyTemplatesControllerV2.ts`
  - `src/controllers/CompanyDocumentResponsesControllerV2.ts`
  - `src/helpers/documentResponseHelper.ts`
  - `src/services/database/userDataServiceProvider.ts`
- Typo(creat) in contacts data providers and usages; rename to `create` consistently.

---

## config

- config/app.ts — Role: App configuration from env

  - Flags: TODOs, centralizes external URLs; Good config structure

- config/outlookConfig.ts — Role: Outlook OAuth configuration

  - Flags: StaticURLs, LocalhostURLs, insecure defaults for id/secret

- config/app.interface.ts — Role: Legacy/partial config interface
  - Flags: Possibly outdated vs actual `config/app.ts` shape

---

## src (file-wise summary)

### Top-level

- src/app.ts — Role: App-level composition/bootstrap

  - Flags: NoIssues(AutoScan)

- src/server.ts — Role: Server entrypoint
  - Flags: NoIssues(AutoScan)

### constants

- src/constants/notificationActions.ts — Role: Constants
  - Flags: NoIssues(AutoScan)
- src/constants/globalPermissionsConstants.ts — Role: Constants
  - Flags: NoIssues(AutoScan)
- src/constants/en-us/messages.ts — Role: i18n/messages
  - Flags: CommentedCode
- src/constants/en-us/companyDocument.ts — Role: i18n/messages
  - Flags: CommentedCode

### controllers

- src/controllers/authController.ts — Role: Auth endpoints
  - Flags: TODOs, ErrorHandling(Good)
- src/controllers/chatNotificationController.ts — Role: Chat notifications
  - Flags: CommentedCode, ErrorHandling(Good)
- src/controllers/companyController.ts — Role: Company management
  - Flags: TODOs, ErrorHandling(Good)
- src/controllers/companyDocumentController.ts — Role: Company documents
  - Flags: StaticURLs, CommentedCode, AsyncMapCheck
- src/controllers/CompanyDocumentResponsesControllerV2.ts — Role: Document responses (v2)
  - Flags: InconsistentNaming, AsyncMapCheck, Typo(creat), TODOs, CommentedCode
- src/controllers/companyDocumentsControllerV2.ts — Role: Documents (v2)
  - Flags: ErrorHandling(Good)
- src/controllers/companyTemplatesControllerV2.ts — Role: Templates/Bulk send (v2)
  - Flags: LongComplex, AsyncMapCheck, TODOs, Typo(creat)
- src/controllers/companyUserController.ts — Role: Company users
  - Flags: ErrorHandling(Good)
- src/controllers/contacts/contactsController.ts — Role: Contacts
  - Flags: Typo(creat), TODOs
- src/controllers/contacts/contactTypeController.ts — Role: Contact types
  - Flags: Typo(creat)
- src/controllers/documentChatsControllers.ts — Role: Document chat
  - Flags: TODOs, CommentedCode, ErrorHandling(Good)
- src/controllers/documentDownloadController.ts — Role: Downloads
  - Flags: AsyncMapCheck, ErrorHandling(Good)
- src/controllers/entitiesController.ts — Role: Entities
  - Flags: ErrorHandling(Good)
- src/controllers/fileUploadLatestController.ts — Role: Uploads
  - Flags: TODOs, AsyncMapCheck, ErrorHandling(Good)
- src/controllers/googleOauthController.ts — Role: Google OAuth
  - Flags: ErrorHandling(Good)
- src/controllers/helpers/emailSenderHelper.ts — Role: Email sender helper
  - Flags: AsyncMapCheck
- src/controllers/helpers/documentDownloadHelper.ts — Role: Download helper
  - Flags: StaticURLs
- src/controllers/helpers/filterHelper.ts — Role: Filter helper
  - Flags: NoIssues(AutoScan)
- src/controllers/helpers/globalSettingsHelper.ts — Role: Global settings helper
  - Flags: NoIssues(AutoScan)
- src/controllers/helpers/svgToPngConversionHelper.ts — Role: SVG→PNG
  - Flags: NoIssues(AutoScan)
- src/controllers/linkedinOauthController.ts — Role: LinkedIn OAuth
  - Flags: ErrorHandling(Good)
- src/controllers/microsoftOauthController.ts — Role: Microsoft OAuth
  - Flags: ErrorHandling(Good)
- src/controllers/oauthController.ts — Role: OAuth/token
  - Flags: StaticURLs (commented), TODOs, ErrorHandling(Good)
- src/controllers/oAuthClientController.ts — Role: OAuth Clients
  - Flags: ErrorHandling(Good)
- src/controllers/oAuthControllers/googleOauthController.ts — Role: OAuth submodule
  - Flags: CommentedCode, ErrorHandling(Good)
- src/controllers/oAuthControllers/outlookOauthController.ts — Role: OAuth submodule
  - Flags: ErrorHandling(Good)
- src/controllers/oAuthControllers/outlookContactsController.ts — Role: Outlook contacts
  - Flags: ErrorHandling(Good)
- src/controllers/permissionControllerV2.ts — Role: Permissions
  - Flags: ErrorHandling(Good)
- src/controllers/statsV2.ts — Role: Stats
  - Flags: TODOs, AsyncMapCheck
- src/controllers/userControllerV2.ts — Role: Users
  - Flags: TODOs, AsyncMapCheck
- src/controllers/userTypeController.ts — Role: User types
  - Flags: ErrorHandling(Good)
- src/controllers/webhooksController.ts — Role: Webhooks
  - Flags: ErrorHandling(Good)
- src/controllers/workflowController.ts — Role: Workflows
  - Flags: CommentedCode, ErrorHandling(Good)
- src/controllers/workflowResponseController.ts — Role: Workflow responses
  - Flags: AsyncMapCheck, AwaitMapMisuse, TODOs, CommentedCode
- src/controllers/workspacesController.ts — Role: Workspaces
  - Flags: ErrorHandling(Good)

### exceptions

- src/exceptions/badRequestException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)
- src/exceptions/baseException.ts — Role: Exception base
  - Flags: NoIssues(AutoScan)
- src/exceptions/conflictException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)
- src/exceptions/forbiddenException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)
- src/exceptions/notFoundException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)
- src/exceptions/unauthorizedException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)
- src/exceptions/unprocessableContentException.ts — Role: Exception
  - Flags: NoIssues(AutoScan)

### helpers

- src/helpers/appHelpers.ts — Role: App-level helpers
  - Flags: CommentedCode
- src/helpers/authHelper.ts — Role: Auth helpers
  - Flags: CommentedCode
- src/helpers/contactTypeHelper.ts — Role: Contacts helper
  - Flags: NoIssues(AutoScan)
- src/helpers/convertCSVToJSON.ts — Role: CSV conversion
  - Flags: CommentedCode
- src/helpers/cronJobHelper.ts — Role: cron-job.org wrapper
  - Flags: StaticURLs
- src/helpers/documentLogsHelper.ts — Role: Logging helper
  - Flags: NoIssues(AutoScan)
- src/helpers/documentRemindersHelper.ts — Role: Reminders
  - Flags: TODOs
- src/helpers/documentResponseEmailSendingHelper.ts — Role: Email notifications
  - Flags: AsyncMapCheck, TODOs
- src/helpers/documentResponseHelper.ts — Role: Response workflow helpers
  - Flags: AsyncMapCheck (unawaited `.map`), TODOs
- src/helpers/documentSendingHelper.ts — Role: Sending helpers
  - Flags: CommentedCode
- src/helpers/easyCronHelper.ts — Role: EasyCron v1/v2
  - Flags: StaticURLs, TODOs, AsyncMapCheck
- src/helpers/emailHelper.ts — Role: Email formatting
  - Flags: NoIssues(AutoScan)
- src/helpers/emailTemplateHelper.ts — Role: Email templates
  - Flags: NoIssues(AutoScan)
- src/helpers/errorLoggerHelper.ts — Role: Error parsing
  - Flags: NoIssues(AutoScan)
- src/helpers/extractMentionsArray.ts — Role: Block parsing
  - Flags: AsyncMapCheck (within Promise.all, OK)
- src/helpers/joiHelpers.ts — Role: Validation helpers
  - Flags: NoIssues(AutoScan)
- src/helpers/jsonToCsv.ts — Role: CSV utils
  - Flags: CommentedCode
- src/helpers/linkExpirationTokenHelper.ts — Role: Expiry token helpers
  - Flags: TODOs
- src/helpers/mongoHelper.ts — Role: Mongo helpers
  - Flags: NoIssues(AutoScan)
- src/helpers/notificationHelper.ts — Role: Notifications
  - Flags: AsyncMapCheck (wrapped with Promise.all), TODOs
- src/helpers/oauthHelper.ts — Role: OAuth utils
  - Flags: CommentedCode
- src/helpers/paginationHelper.ts — Role: Pagination
  - Flags: NoIssues(AutoScan)
- src/helpers/prepareRecordsForWorkflowIterations.ts — Role: Workflow prep
  - Flags: CommentedCode
- src/helpers/queryBuilderHelper.ts — Role: Query builder
  - Flags: TODOs
- src/helpers/templatesHelper.ts — Role: Templates
  - Flags: CommentedCode
- src/helpers/webhookHelper.ts — Role: Webhook helpers
  - Flags: CommentedCode
- src/helpers/workflowsHelper.ts — Role: Workflow utils
  - Flags: CommentedCode

### interfaces

- src/interfaces/appTypes.ts — Role: App types
  - Flags: NoIssues(AutoScan)
- src/interfaces/authRequest.ts — Role: Request typing
  - Flags: NoIssues(AutoScan)
- src/interfaces/companyInterface.ts — Role: Interface
  - Flags: NoIssues(AutoScan)
- src/interfaces/contactsInterface.ts — Role: Interface
  - Flags: CommentedCode
- src/interfaces/contactTypesInterfaces.ts — Role: Interface
  - Flags: NoIssues(AutoScan)
- src/interfaces/customError.ts — Role: Error typing
  - Flags: NoIssues(AutoScan)
- src/interfaces/linkExpirationToken.ts — Role: Token typing
  - Flags: NoIssues(AutoScan)
- src/interfaces/userInterface.ts — Role: User typing
  - Flags: NoIssues(AutoScan)
- src/interfaces/userType.ts — Role: User Type typing
  - Flags: NoIssues(AutoScan)

### middlewares

- src/middlewares/authMiddleware.ts — Role: Auth middleware
  - Flags: CommentedCode
- src/middlewares/customValidationMiddleware.ts — Role: Validation wrapper
  - Flags: CommentedCode
- src/middlewares/errorHandlerMiddleware.ts — Role: Central error handler
  - Flags: ErrorHandling(Good)
- src/middlewares/fileUploadMiddlewareV2.ts — Role: Upload middleware
  - Flags: CommentedCode
- src/middlewares/passportMiddlewareV2.ts — Role: Passport integration
  - Flags: NoIssues(AutoScan)
- src/middlewares/permissions/userPermissions.ts — Role: Permissions
  - Flags: CommentedCode
- src/middlewares/rateLimitingMiddleware.ts — Role: Rate limiting
  - Flags: NoIssues(AutoScan)
- src/middlewares/validations/schemaValidator.ts — Role: Schema validator
  - Flags: NoIssues(AutoScan)
- src/middlewares/validations/schemas/\*\* — Role: Request schemas (many files)
  - Flags: CommentedCode in several

### models

- src/models/\*\* — Role: Mongoose models (multiple files like company, notifications, etc.)
  - Flags: Mostly NoIssues(AutoScan)

### routes

- src/routes/index.ts — Role: Router index
  - Flags: NoIssues(AutoScan)
- src/routes/auth.ts — Role: Auth routes
  - Flags: NoIssues(AutoScan)
- src/routes/azureOauth.ts — Role: Azure OAuth
  - Flags: NoIssues(AutoScan)
- src/routes/company.ts — Role: Company routes
  - Flags: NoIssues(AutoScan)
- src/routes/companyDocuments.ts — Role: Company documents
  - Flags: CommentedCode
- src/routes/companyDocumentsV2.ts — Role: Company documents v2
  - Flags: NoIssues(AutoScan)
- src/routes/companyDocumentsResponsesV2.ts — Role: Responses v2
  - Flags: TODOs
- src/routes/companyUser.ts — Role: Company user routes
  - Flags: NoIssues(AutoScan)
- src/routes/contacts/\*\* — Role: Contacts routes
  - Flags: NoIssues(AutoScan)
- src/routes/documentChats.ts — Role: Document chats
  - Flags: NoIssues(AutoScan)
- src/routes/entity.ts — Role: Entities routes
  - Flags: NoIssues(AutoScan)
- src/routes/fileUpload.ts — Role: File upload
  - Flags: NoIssues(AutoScan)
- src/routes/googleOAuth.ts — Role: Google OAuth
  - Flags: NoIssues(AutoScan)
- src/routes/linkedinOauth.ts — Role: LinkedIn OAuth
  - Flags: NoIssues(AutoScan)
- src/routes/microsoftOauth.ts — Role: Microsoft OAuth
  - Flags: NoIssues(AutoScan)
- src/routes/notifications.ts — Role: Notifications
  - Flags: NoIssues(AutoScan)
- src/routes/notificationSettings.ts — Role: Notification settings
  - Flags: NoIssues(AutoScan)
- src/routes/oauth.ts — Role: OAuth flows
  - Flags: TODOs
- src/routes/oAuthClients.ts — Role: OAuth clients
  - Flags: NoIssues(AutoScan)
- src/routes/permissions.ts — Role: Permissions
  - Flags: NoIssues(AutoScan)
- src/routes/stats.ts — Role: Stats
  - Flags: NoIssues(AutoScan)
- src/routes/templatesV2.ts — Role: Templates v2
  - Flags: NoIssues(AutoScan)
- src/routes/user.ts — Role: User routes
  - Flags: NoIssues(AutoScan)
- src/routes/userTypes.ts — Role: UserTypes routes
  - Flags: NoIssues(AutoScan)
- src/routes/webhooks.ts — Role: Webhooks
  - Flags: NoIssues(AutoScan)
- src/routes/workflowResponses.ts — Role: Workflow responses
  - Flags: NoIssues(AutoScan)
- src/routes/workflows.ts — Role: Workflows
  - Flags: NoIssues(AutoScan)
- src/routes/workspaces.ts — Role: Workspaces
  - Flags: NoIssues(AutoScan)

### seeders

- src/seeders/companySettingsSeeder.ts — Role: Seed
  - Flags: CommentedCode
- src/seeders/customDataSeeder.ts — Role: Seed
  - Flags: CommentedCode
- src/seeders/customFieldsSeeder.ts — Role: Seed
  - Flags: LocalhostURLs, CommentedCode
- src/seeders/notificationSettingsSeeder.ts — Role: Seed
  - Flags: CommentedCode

### services

- src/services/aws/awsS3V3DataServiceProvider.ts — Role: S3 multipart ops
  - Flags: AsyncMapCheck (within Promise.all, OK)
- src/services/database/userDataServiceProvider.ts — Role: Users data
  - Flags: AwaitMapMisuse (uses `await data.map(...)`), AsyncMapCheck
- src/services/database/\*\* (others) — Role: Data providers
  - Flags: NoIssues(AutoScan)
- src/services/logger/\*\* — Role: Logging
  - Flags: NoIssues(AutoScan)
- src/services/notifications/serverSentEventsManager.ts — Role: SSE
  - Flags: ErrorHandling(Good); heartbeat cleanup and shutdown; low MemLeakRisk
- src/services/notifications/smtpEmailServiceProvider.ts — Role: SMTP
  - Flags: TODOs
- src/services/oAuthService/googleOauthService.ts — Role: Google OAuth service
  - Flags: CommentedCode, StaticURLs
- src/services/oAuthService/outlookContactService.ts — Role: Outlook contacts service
  - Flags: StaticURLs
- src/services/thirdparty/rabbitMqService.ts — Role: RabbitMQ
  - Flags: TODOs (DLQ/logging), consider graceful shutdown; otherwise OK retry/backoff
- src/services/thirdparty/qstashService.ts — Role: QStash
  - Flags: NoIssues(AutoScan)
- src/services/thirdparty/lruCacheService.ts — Role: Cache
  - Flags: NoIssues(AutoScan)
- src/services/thirdparty/keyvyAPIService.ts — Role: Keyv/Keyvy
  - Flags: NoIssues(AutoScan)
- src/services/database/Contacts/ccontactDataServiceProvider.ts — Role: Contacts provider
  - Flags: Typo(creat), InconsistentNaming (double c)
- src/services/database/Contacts/contactTypeDataServiceProvider.ts — Role: Contact type provider
  - Flags: Typo(creat)

### utils

- src/utils/app.ts — Role: App utils
  - Flags: NoIssues(AutoScan)
- src/utils/brevo.ts — Role: Brevo email util
  - Flags: StaticURLs, HardcodedSecrets, CommentedCode
- src/utils/mail.ts — Role: Mail utils
  - Flags: AwaitMapMisuse (pattern present)
- src/utils/response.ts — Role: Response helpers
  - Flags: CommentedCode
- src/utils/sendgrid.ts — Role: Sendgrid util
  - Flags: NoIssues(AutoScan)
- src/utils/smtp.ts — Role: SMTP util
  - Flags: CommentedCode

### views (email HTML/templates)

- src/views/\*\* — Role: Email templates
  - Flags: StaticURLs (images/fonts), acceptable for templating but consider config-based base URIs
  - Files with StaticURLs include: `verifyIdentity.ts`, `sendCommentedEmailTemplate.ts`, and all under `sample-views/*`

---

## Recommendations (actionable)

1. Secrets and URLs

- Move static URLs for external services into `config/app.ts` (e.g., Brevo API base, EasyCron base, cron-job.org base) and use env vars.
- Remove hardcoded Brevo API key and sender email in `src/utils/brevo.ts`.
- Replace `config/outlookConfig.ts` insecure defaults with env-only values.

2. Async iteration correctness

- Replace unawaited `.map(async ...)` with `await Promise.all(...)` in flagged files.
- Replace `await data.map(...)` with `await Promise.all(data.map(...))`.

3. Naming and typos

- Rename `creat` methods to `create` and update all imports/usages.
- Rename `ccontactDataServiceProvider.ts` to `contactDataServiceProvider.ts` and update imports.
- Normalize OAuth file naming (`oauth` vs `oAuth`).

4. Complexity reduction

- Split `companyTemplatesControllerV2.ts` into smaller services/handlers.

5. Error handling and shutdown

- Verify RabbitMQ channel/connection are closed on shutdown; add teardown hooks.
- Keep SSE heartbeat/cleanup (already present) and ensure removal on shutdown.

6. Seeders and local URLs

- Guard localhost-only calls behind env checks or config flags.

7. Linting/CI

- Add ESLint/TS ESLint config with rules for no-floating-promises, no-commented-out-code (advisory), and banned hardcoded secrets.
