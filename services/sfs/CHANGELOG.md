## v0.6.1
- **Dependencies:** Bump `org.openapitools:jackson-databind-nullable` from `0.2.12` to `0.2.13`

## v0.6.0
- **Dependencies:** Bump `org.openapitools:jackson-databind-nullable` from `0.2.8` to `0.2.12`
- `v1api`:
  - **Feature:** Add new `ConflictError` model for responses with 409 status code
- `v1betaapi`:
  - **Feature:** Add new `ConflictError` model for responses with 409 status code

## v0.5.0
- **Deprecation:** deprecated field `schedules` in model `SnapshotPolicy`
- **Feature:** new field `snapshotSchedules` in model `SnapshotPolicy`
- **Feature:** new field `interval` in model `SnapshotPolicySchedule`
- **Feature:** new model `SnapshotPolicySnapshotPolicySchedule`

## v0.4.0
- **Feature (breaking change):** Introduction of multi API version support. See the GitHub discussion post for more details: https://github.com/stackitcloud/stackit-sdk-java/discussions/530

## v0.3.1
- Deprecate `getSchedule` and `listSchedules` methods in `SfsApi` class

## v0.3.0
- **Feature:** Add `disableLock`, `enableLock`, `getLock`, `getSchedule`, `listSchedules`, `getSnapshotPolicy`, `listSnapshotPolicies`,  methods to `DefaultApi` / `SfsApi` class
- **Feature:** New model classes: `EnableLockResponse`, `GetLockResponse`, `GetScheduleResponse`, `GetSnapshotPolicyResponse`, `ListSchedulesResponse`, `ListSnapshotPoliciesResponse`, `ResourcePoolSnapshotPolicy`, `Schedule`, `SnapshotPolicy`, `SnapshotPolicySchedule`, `UpdateResourcePoolSnapshotPayload`, `UpdateResourcePoolSnapshotResponse`
- **Feature:** Add methods for new attribute `snapshotPolicyId` in model class `UpdateResourcePoolPayload` and `CreateResourcePoolPayload`
- **Feature:** Add methods for new attribute `usedBySnapshotsGigabytes` in model class `ResourcePoolSpace`
- **Feature:** Add methods for new attribute `snaplockExpiryTime` in model class `ResourcePoolSnapshot`
- **Feature:** Add methods for new attribute `snapshotPolicy` in model class `ResourcePool`
- **Feature:** Add methods for new attribute `snaplockRetentionHours` in model class `CreateResourcePoolSnapshotPayload`

## v0.2.0
- **Breaking change:** The `name` and `spaceHardLimitGigabytes` fields are now marked as required for `ShareExportPayload`, `SharePayload`.

## v0.1.0
- Initial onboarding of STACKIT Java SDK for STACKIT File Storage (SFS) service
