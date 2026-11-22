# The app

These notes describe the code at HEAD. The study's data were collected by version 2.1 (tag `v2.1`), which behaves otherwise where a later commit corrected it: `README.md` lists the defects of 2.1 that can show in the data, under "Version used in the study". No build goes to participants, so a change here serves whoever reuses the code.

## Files outside `app/`

| File | What it holds, and when it changes |
|---|---|
| `stilme_qe_data_dictionary.csv` | The REDCap data dictionary the app writes to; it changes with every questionnaire field |
| `local.properties` | Git-ignored secrets and URLs (`REDCAP_API_TOKEN`, `REDCAP_API_URL`, `UPDATE_JSON_URL`), injected into `BuildConfig` at build time; the template is `local.properties.example`. `update-info.json`, also git-ignored, goes to Google Drive with the APK |

## Rules easiest to break

- **No personal data.** The app collects no name, email, phone number or device ID; study IDs are 16 random alphanumeric characters (`StudyConfig.ID_CHARS`); the network configuration blocks cleartext traffic.
- **The consent screen keeps its two Yes/No questions**, both required (DPO requirement), and they are never merged. Onboarding is linear, with no back navigation on the key steps.
- **User-facing text is Italian and lives in `strings.xml`**, never in Kotlin code.
- **Screens.** A change to a screen starts from a list of what the screen does today and ends with the owner's walk through the running app against that list.

## Study logic

Group assignment, in `ScoringEngine.calculateGroup()`:

1. `using_time_limits == 1`: `INELIGIBLE_USING_STL` (code -1)
2. `is_unito_student == 0` or `age_group == 99`: `INELIGIBLE_SCREENING` (code -2)
3. `interested_in_limit == 0`: `CONTROL` (code 1)
4. `limit_method == 1`: `STL_INTERVENTION` (code 2)
5. `limit_method == 2`: `PERSONAL_COMMITMENT` (code 3)

`Timepoint` (in `study/StudyModels.kt`): T0 baseline, then T1 to T4 at 30, 60, 90 and 120 days from baseline, each with a window of 30 days; after T4 the study is complete. `StudyManager.getActiveTimepoint()` and `Timepoint.earliestDue()` offer the earliest incomplete timepoint whose window has opened, so a skipped window can still be completed.

Five scales (BSMAS, PHQ-9, GAD-7, FoMO, PSS-10). Only the PSS-10 has reverse-scored items: 4, 5, 7 and 8 are scored as `4 - response` before summing. Conditional questions use `showIf = BranchingCondition(dependsOn, operator, value)` on `QuestionDefinition`.

## Code patterns

**Encrypted storage.** All encrypted prefs go through `EncryptedPrefsFactory.create(context, fileName)`, which wraps `EncryptedSharedPreferences` (AES-256-GCM) and caches one instance per file name. Three files exist: `stilme_qe_encrypted_prefs` (`DataStorage`, usage data), `stilme_study_state` (`StudyManager`, the single source of the participant's state and study ID) and `stilme_secure_tokens` (`SecureTokenManager`, API token override). The factory deletes and recreates a file only when an `AEADBadTagException` is in the cause chain (keystore corruption, data already unrecoverable), with an unencrypted `{fileName}_fallback` if recreation also fails; any other security error retries without deleting, so valid study data survive a transient failure.

**Null safety of the study state.** The boolean accessors of `StudyManager` (`isEligible()`, `isQuestionnaireDue()`, `hasCompletedOnboarding()`, `isStudyComplete()`) compare with `== true`, so a null `ParticipantState` gives `false` and no study screen appears before onboarding.

**REDCap submission.** Results are a `RedcapResult` sealed class (`Success`, `NetworkError`, `ServerError`, `ParseError`). A failed submission is queued in Room (`SubmissionQueue`) and retried by `SyncWorker`, which first resets the rows left in `SUBMITTING` by a killed worker, then processes every pending row without stopping at the first error. After `MAX_RETRIES` (5) a row becomes `EXPIRED` and keeps its payload, so the questionnaire stays recoverable. Only a `NetworkError` asks WorkManager for a retry. At submit time (`QuestionnaireActivity`) a 4xx `ServerError` or a `ParseError` is permanent: the timepoint is not marked complete and the participant sees an error. A `NetworkError` or a 5xx marks it complete with an offline note.

**Permissions.** `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS` and the battery optimization exemption are all mandatory, and `PermissionRecoveryActivity` blocks the app while one is revoked.

## Build

Plain Gradle from the command line; the prerequisites and the emulator commands are in `README.md`. Room's annotation processing uses KSP. The debug APK is `app/build/outputs/apk/debug/MIND-TIME.apk`.
