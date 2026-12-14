## v0.7.1
- **Dependencies:** Bump `org.openapitools:jackson-databind-nullable` from `0.2.12` to `0.2.13`

## v0.7.0
- `v1api`:
  - **Feature** Add new methods `CreateTrustPolicy`, `DeleteTrustPolicy`, `GetTrustPolicy` and `UpdateTrustPolicy` to manage trust policies
- `v2api`:
  - **Feature** Add new methods `CreateTrustPolicy`, `DeleteTrustPolicy`, `GetTrustPolicy` and `UpdateTrustPolicy` to manage trust policies

## v0.6.0
- `v1api`:
  - **Feature:** New field `TrustPolicy` in `CreateCredentialsGroupPayload` model struct
- `v2api`:
  - **Feature:** New field `TrustPolicy` in `CreateCredentialsGroupPayload` model struct

## v0.5.0
- **Dependencies:** Bump `org.openapitools:jackson-databind-nullable` from `0.2.8` to `0.2.12`
- `v1api`:
  - **Deprecation:** The `v1api` is deprecated and is planned to retire in one year. Use the regional v2 api.
  - **Feature:** New field `Labels` in `ProjectStatus` model struct
  - **Feature:** New API client method `UpdateService`
- `v2api`:
  - **Feature:** New field `Labels` in `ProjectStatus` model struct
  - **Feature:** New API client method `UpdateService`

## v0.4.0
- `v1api`:
  - **Feature:** New model class `RateLimitError`
  - **Improvement:** Add HTTP 429 rate limit error responses in API operations
  - **Breaking Change:** Field `expires` in `AccessKey` model is now nullable
  - **Breaking Change:** Field `expires` in `CreateAccessKeyResponse` model is now nullable
- `v2api`:
  - **Feature:** New model class `RateLimitError`
  - **Improvement:** Add HTTP 429 rate limit error responses in API operations
  - **Breaking Change:** Field `expires` in `AccessKey` model is now nullable

## v0.3.0
- **Feature (breaking change):** Introduction of multi API version support. See the GitHub discussion post for more details: https://github.com/stackitcloud/stackit-sdk-java/discussions/530

## v0.2.0
- New model classes: `ComplianceLockResponse`, `CredentialsGroupExtended`, `DefaultRetentionResponse`, `DeleteDefaultRetentionResponse`, `GetCredentialsGroupResponse`, `SetDefaultRetentionPayload`
- New methods for `Bucket` model class: `objectLockEnabled`,`setObjectLockEnabled`,`getObjectLockEnabled`
- New enum: `RetentionMode`
- New API client methods: `createComplianceLock`, `deleteComplianceLock`, `deleteDefaultRetention`, `getComplianceLock`, `getCredentialsGroup`, `getDefaultRetention`, `setDefaultRetention`
- **Breaking change:** New parameter `objectLockEnabled` for `createBucket` API client method

## v0.1.3
- Bump dependency `org.apache.commons:commons-lang3` to `3.18.0`
- Bump dependency `org.openapitools:jackson-databind-nullable` to `0.2.8`

## v0.1.2
- **Improvement:** Support additional properties in models

## v0.1.1
- Bump dependency `cloud.stackit.sdk.core` to v0.4.1

## v0.1.0
- Initial onboarding of STACKIT Java SDK for Object storage service
