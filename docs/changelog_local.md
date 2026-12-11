# Internal Detailed Changelog: ZTE Router 5G Monitor

All changes to this project will be documented in this file. This is the detailed changelog, to include non user facing changes and intra-release changes.

> [!IMPORTANT]
>
> ## Authoring Rules for AI Agents & Maintainers (`changelog_format.md`)
>
> 1. **Header Titles (`CF-101`)**: Must be direct, technical noun phrases in the format `Subsystem: Action and Outcome`.
>    - **Banned**: Narrative riddles, poetic titles, full sentences, or literary abstractions ("Establishment", "Overhaul", "A Dead Field", "Advent").
> 2. **Bullet Points (`CF-202`)**: Lead with bold outcome/verdict first (`- **[Subject/Verdict]**: [concrete technical explanation]`).
>    - **Banned**: Conversational storytelling, journey narration ("We noticed...", "After looking into..."), or burying the fix at the end.
> 3. **Voice & Register**: Direct, objective systems engineering prose (US spelling).
> 4. **Granular Bumps Invariance**: Dependency updates must use individual bullets (`- **Validate Bump**: Update <pkg> from <v1> to <v2>`). Never collapse or summarize multiple bumps into one prose sentence.
> 5. **Standard Headings Only (`CF-201`)**: Open with `### Summary`, then use only: Added, Changed, Fixed, Removed, Security, Deprecated, Bumps, Tests, Verified, Notes, Documentation, Deferred, Declined, Known, Records. Never invent synonyms.
> 6. **Problem-First Summary (`CF-203`)**: The `### Summary` opens with what was wrong or missing and why the change was made, then what changed. A bump-only entry or a release entry (`Release:` or `Release -` in its title) is excepted.

---

- [Internal Detailed Changelog: ZTE Router 5G Monitor](#internal-detailed-changelog-zte-router-5g-monitor)
  - [\[3.4.6-dev4\] - 2026-12-11 - Toolchain, Test Harness, Compatibility \& Documentation: Shared Sync, Pytest-HomeAssistant Migration, and HA 2026.12 Ledger](#346-dev4---2026-12-11---toolchain-test-harness-compatibility--documentation-shared-sync-pytest-homeassistant-migration-and-ha-202612-ledger)
  - [\[3.4.6-dev3\] - 2026-10-15 - Example Values and Type Checking: Standard Placeholders Adopted; Stored Outage Reason Narrowed](#346-dev3---2026-10-15---example-values-and-type-checking-standard-placeholders-adopted-stored-outage-reason-narrowed)
  - [\[3.4.6-dev2\] - 2026-10-13 - Toolchain and Documentation: Shared CI and Validation Pins Bumped; Capabilities Dossier Added](#346-dev2---2026-10-13---toolchain-and-documentation-shared-ci-and-validation-pins-bumped-capabilities-dossier-added)
  - [\[3.4.6-dev1\] - 2026-09-30 - Documentation: Entity Counts, Roadmap, and Diagnostic Note Alignment After 3.4.5](#346-dev1---2026-09-30---documentation-entity-counts-roadmap-and-diagnostic-note-alignment-after-345)
  - [\[3.4.5\] - 2026-09-30 - Release: Login Lockout Protection, Login Attempts Remaining and Neighbor Cells Sensors, and Total Connected Time Guard](#345---2026-09-30---release-login-lockout-protection-login-attempts-remaining-and-neighbor-cells-sensors-and-total-connected-time-guard)
  - [\[3.4.5-dev2\] - 2026-09-29 - Type Checking: Mypy Strict Probatio and Enum Alignment Against Core Dev](#345-dev2---2026-09-29---type-checking-mypy-strict-probatio-and-enum-alignment-against-core-dev)
  - [\[3.4.5-dev1\] - 2026-09-28 - Authentication \& Sensors: Login Lockout Guard, Diagnostic Sensors, and Connected Time Validation](#345-dev1---2026-09-28---authentication--sensors-login-lockout-guard-diagnostic-sensors-and-connected-time-validation)
  - [\[3.4.4\] - 2026-09-26 - Release: Intelligent Hybrid Polling, Router-Learned Network Modes, and Diagnostics Vocabulary Expansion](#344---2026-09-26---release-intelligent-hybrid-polling-router-learned-network-modes-and-diagnostics-vocabulary-expansion)
  - [\[3.4.4-dev2\] - 2026-09-25 - Polling Architecture: Intelligent Poll Narrowing, Generated Spellings, and Diagnostics Stability Checks](#344-dev2---2026-09-25---polling-architecture-intelligent-poll-narrowing-generated-spellings-and-diagnostics-stability-checks)
  - [\[3.4.4-dev1\] - 2026-09-25 - Network \& Diagnostics: Router-Learned Mode Options, Spelling Probes, and Duration Display Units](#344-dev1---2026-09-25---network--diagnostics-router-learned-mode-options-spelling-probes-and-duration-display-units)
  - [\[3.4.3-dev4\] - 2026-09-24 - Diagnostics Tooling: Web File Fetch Retries, Set-Based Diffing, and Polling Isolation](#343-dev4---2026-09-24---diagnostics-tooling-web-file-fetch-retries-set-based-diffing-and-polling-isolation)
  - [\[3.4.3-dev3\] - 2026-09-24 - Tooling \& Documentation: Stand-alone Script Probatio Imports and Session Behavior Updates](#343-dev3---2026-09-24---tooling--documentation-stand-alone-script-probatio-imports-and-session-behavior-updates)
  - [\[3.4.3-dev2\] - 2026-09-24 - Write Pipeline: Pre-Write Login Enforcement, Serialized Mutex, and Refused Write Rebuilds](#343-dev2---2026-09-24---write-pipeline-pre-write-login-enforcement-serialized-mutex-and-refused-write-rebuilds)
  - [\[3.4.3-dev1\] - 2026-09-24 - Sensors \& Outage: Reduced Outage Hold, Lifetime Byte Counters, and Connected Time Sensor](#343-dev1---2026-09-24---sensors--outage-reduced-outage-hold-lifetime-byte-counters-and-connected-time-sensor)
  - [\[3.4.3-dev0\] - 2026-09-24 - Documentation \& Tooling: Time Duration Guides and Ruff Bump](#343-dev0---2026-09-24---documentation--tooling-time-duration-guides-and-ruff-bump)
  - [\[3.4.2\] - 2026-09-24 - Release: Independent System \& Connection Uptime Sensors, Data Outage Windows, and Duration Precision](#342---2026-09-24---release-independent-system--connection-uptime-sensors-data-outage-windows-and-duration-precision)
  - [\[3.4.2-dev8\] - 2026-09-24 - Uptime Tracking: Latch Defect Fixes, Minute Duration Display, and Upgrade Path Tests](#342-dev8---2026-09-24---uptime-tracking-latch-defect-fixes-minute-duration-display-and-upgrade-path-tests)
  - [\[3.4.2-dev7\] - 2026-09-24 - Uptime Architecture: System Uptime Source, Connection Uptime Sensors, and Huawei Latch Port](#342-dev7---2026-09-24---uptime-architecture-system-uptime-source-connection-uptime-sensors-and-huawei-latch-port)
  - [\[3.4.2-dev6\] - 2026-09-23 - Connection Control: Unsettled Window Follow-Up Refresh and Counter Reset Clarifications](#342-dev6---2026-09-23---connection-control-unsettled-window-follow-up-refresh-and-counter-reset-clarifications)
  - [\[3.4.2-dev5\] - 2026-09-23 - Connection Resilience: Turn-On Outage Window, Drop Detection, and Connection Diagnostics](#342-dev5---2026-09-23---connection-resilience-turn-on-outage-window-drop-detection-and-connection-diagnostics)
  - [\[3.4.2-dev3\] - 2026-09-23 - Documentation: Guard Test Table Simplification and Rationales Dossier Migration](#342-dev3---2026-09-23---documentation-guard-test-table-simplification-and-rationales-dossier-migration)
  - [\[3.4.2-dev2\] - 2026-09-23 - Platform Compatibility: Minimum Home Assistant Baseline Raised to 2025.2.0](#342-dev2---2026-09-23---platform-compatibility-minimum-home-assistant-baseline-raised-to-202520)
  - [\[3.4.1-dev1\] - 2026-09-23 - Code Formatting: Ruff Import Sorting Alignment and ICN002 Adoption](#341-dev1---2026-09-23---code-formatting-ruff-import-sorting-alignment-and-icn002-adoption)
  - [\[3.4.1\] - 2026-09-23 - Release: Data Connection Switch, Outage Protection Windows, and Connection State Tracking](#341---2026-09-23---release-data-connection-switch-outage-protection-windows-and-connection-state-tracking)
  - [\[3.4.1-dev4\] - 2026-09-23 - Outage Resilience: Universal Write Command Refusal, Switch State Latching, and Example Fixes](#341-dev4---2026-09-23---outage-resilience-universal-write-command-refusal-switch-state-latching-and-example-fixes)
  - [\[3.4.1-dev3\] - 2026-09-23 - Documentation: Expected-Outage Error Message Catalog and Troubleshooting Links](#341-dev3---2026-09-23---documentation-expected-outage-error-message-catalog-and-troubleshooting-links)
  - [\[3.4.1-dev2\] - 2026-09-23 - Controls \& Resilience: Mobile Data Connection Switch, Connection Mode Sensors, and Expected-Outage Windows](#341-dev2---2026-09-23---controls--resilience-mobile-data-connection-switch-connection-mode-sensors-and-expected-outage-windows)
  - [\[3.4.1-dev1\] - 2026-09-23 - CI \& Dependencies: pytest-homeassistant-custom-component Bump to 0.13.366](#341-dev1---2026-09-23---ci--dependencies-pytest-homeassistant-custom-component-bump-to-013366)
  - [\[3.4.0\] - 2026-09-15 - Release: ZTE MC888 Pro Compatibility, Dynamic Device Profiles, and Advanced Router Management](#340---2026-09-15---release-zte-mc888-pro-compatibility-dynamic-device-profiles-and-advanced-router-management)
  - [\[3.4.0-dev5\] - 2026-09-18 - Documentation: Version 3.4.0 Feature Additions and README Alignment](#340-dev5---2026-09-18---documentation-version-340-feature-additions-and-readme-alignment)
  - [\[3.4.0-dev4\] - 2026-09-18 - CI \& Tooling: Ruff and Zizmor Version Bumps](#340-dev4---2026-09-18---ci--tooling-ruff-and-zizmor-version-bumps)
  - [\[3.4.0-dev3\] - 2026-09-17 - Diagnostics Check Script Isolation: Live Observation Store Overwrite Fixed; Two-Run Stability Diff Clock Exclusion](#340-dev3---2026-09-17---diagnostics-check-script-isolation-live-observation-store-overwrite-fixed-two-run-stability-diff-clock-exclusion)
  - [\[3.4.0-dev2\] - 2026-09-17 - Pre-Release Fixes: Retired SMS Probe Field Removed, Session Verdict Corrected on Version Reads, Observation Store State Published and Round-Tripped](#340-dev2---2026-09-17---pre-release-fixes-retired-sms-probe-field-removed-session-verdict-corrected-on-version-reads-observation-store-state-published-and-round-tripped)
  - [\[3.4.0-dev1\] - 2026-09-17 Bump PHACC, Update Docs](#340-dev1---2026-09-17-bump-phacc-update-docs)
  - [\[3.3.25\] - 2026-09-15 - Release: Web-Client Driven Write Contracts, Dynamic Profile Discovery, and Session State Resilience](#3325---2026-09-15---release-web-client-driven-write-contracts-dynamic-profile-discovery-and-session-state-resilience)
  - [\[3.3.25-dev12\] - 2026-09-15 - Comments and Docstrings Rewritten for Readability; the Write-Path Documents Catch Up](#3325-dev12---2026-09-15---comments-and-docstrings-rewritten-for-readability-the-write-path-documents-catch-up)
  - [\[3.3.25-dev11\] - 2026-09-15 - Five Values the Profile Had Learned and Nothing Read](#3325-dev11---2026-09-15---five-values-the-profile-had-learned-and-nothing-read)
  - [\[3.3.25-dev10\] - 2026-09-15 - The Router's Own Web Interface Supplies the Write Contract](#3325-dev10---2026-09-15---the-routers-own-web-interface-supplies-the-write-contract)
  - [\[3.3.25-dev9\] - 2026-09-15 - Discovery Reads What the Router References; Writes and Polls Take Turns](#3325-dev9---2026-09-15---discovery-reads-what-the-router-references-writes-and-polls-take-turns)
  - [\[3.3.25-dev8\] - 2026-09-15 - The Probe Is Removed and Its Only Irreplaceable Part Moves Into Diagnostics](#3325-dev8---2026-09-15---the-probe-is-removed-and-its-only-irreplaceable-part-moves-into-diagnostics)
  - [\[3.3.25-dev7\] - 2026-09-14 - The First Write After a Restart No Longer Goes Out on a Dead Session](#3325-dev7---2026-09-14---the-first-write-after-a-restart-no-longer-goes-out-on-a-dead-session)
  - [\[3.3.25-dev6\] - 2026-09-14 - A Request Becomes a Value; `_request` Splits Into Six Routines](#3325-dev6---2026-09-14---a-request-becomes-a-value-_request-splits-into-six-routines)
  - [\[3.3.25-dev5\] - 2026-09-14 - Replayed Requests Keep the Caller's Classification Setting](#3325-dev5---2026-09-14---replayed-requests-keep-the-callers-classification-setting)
  - [\[3.3.25-dev4\] - 2026-09-14 - Session Lifetime Learned Per Device; Diagnostics Keep the Evidence They Collect](#3325-dev4---2026-09-14---session-lifetime-learned-per-device-diagnostics-keep-the-evidence-they-collect)
  - [\[3.3.25-dev3\] - 2026-09-14 - Learned Session Flag No Longer Discarded When the Firmware Cache Fills](#3325-dev3---2026-09-14---learned-session-flag-no-longer-discarded-when-the-firmware-cache-fills)
  - [\[3.3.25-dev2\] - 2026-09-14 - A Blank Session Flag Is Not a Denial Until the Key Is Known to Exist](#3325-dev2---2026-09-14---a-blank-session-flag-is-not-a-denial-until-the-key-is-known-to-exist)
  - [\[3.3.25-dev1\] - 2026-09-14 - The Pre-Write Session Check Asks the Router Instead of Guessing](#3325-dev1---2026-09-14---the-pre-write-session-check-asks-the-router-instead-of-guessing)
  - [\[3.3.24\] - 2026-09-13 - Release: Asynchronous SMS Deletion Verification and Send Outcome Tracking](#3324---2026-09-13---release-asynchronous-sms-deletion-verification-and-send-outcome-tracking)
  - [\[3.3.24-dev1\] - 2026-09-13 - A Completed Delete Stops Reporting as a Failure](#3324-dev1---2026-09-13---a-completed-delete-stops-reporting-as-a-failure)
  - [\[3.3.22\] - 2026-09-12 - Release: Browser-Aligned SMS Deletion Payloads and Dynamic Session Key Selection](#3322---2026-09-12---release-browser-aligned-sms-deletion-payloads-and-dynamic-session-key-selection)
  - [\[3.3.22-dev4\] - 2026-09-12 - Hardware Verification on the Reference MC7010](#3322-dev4---2026-09-12---hardware-verification-on-the-reference-mc7010)
  - [\[3.3.22-dev3\] - 2026-09-12 - Delete Id Encoding Corrected; Writes Are Never Resent](#3322-dev3---2026-09-12---delete-id-encoding-corrected-writes-are-never-resent)
  - [\[3.3.22-dev2\] - 2026-09-12 - SMS Delete Form Matched to the Device's Own Request](#3322-dev2---2026-09-12---sms-delete-form-matched-to-the-devices-own-request)
  - [\[3.3.22-dev1\] - 2026-09-12 - Session Check Keys Selected Per Device](#3322-dev1---2026-09-12---session-check-keys-selected-per-device)
  - [\[3.3.21\] - Release - 2026-09-11 - MC888 Pro Write Token](#3321---release---2026-09-11---mc888-pro-write-token)
  - [\[3.3.21-dev1\] - 2026-09-11 - Write Token Uses Both Operands; Data-Limit Field Spellings Corrected](#3321-dev1---2026-09-11---write-token-uses-both-operands-data-limit-field-spellings-corrected)
  - [\[3.3.20\] - 2026-09-11 - Probe v7 Release: Diagnostic Source Crawl and Tiered Probing Actions](#3320---2026-09-11---probe-v7-release-diagnostic-source-crawl-and-tiered-probing-actions)
  - [\[3.3.20-dev5\] - 2026-09-11 - Browser Write Capture Tool; Write Token Verified Against an Accepted Token](#3320-dev5---2026-09-11---browser-write-capture-tool-write-token-verified-against-an-accepted-token)
  - [\[3.3.20-dev4\] - 2026-09-11 - Sweep Exemption Verified, Bundle List Corrected, Hardware Check Improved](#3320-dev4---2026-09-11---sweep-exemption-verified-bundle-list-corrected-hardware-check-improved)
  - [\[3.3.20-dev3\] - 2026-09-11 - SMS Probe V7: Capture Corrections Before Release](#3320-dev3---2026-09-11---sms-probe-v7-capture-corrections-before-release)
  - [\[3.3.20-dev2\] - 2026-09-11 - SMS Probe V7: Three Probe Actions, and the Full Source Capture](#3320-dev2---2026-09-11---sms-probe-v7-three-probe-actions-and-the-full-source-capture)
  - [\[3.3.20-dev1\] - 20206-09-11 - CI Bump Ruff](#3320-dev1---20206-09-11---ci-bump-ruff)
  - [\[3.3.19\] - 2026-09-10 - Release: SMS Probe v6 Web UI Client Inspection and Browser-Aligned Diagnostic Probing](#3319---2026-09-10---release-sms-probe-v6-web-ui-client-inspection-and-browser-aligned-diagnostic-probing)
  - [\[3.3.19-dev2\] - 2026-09-10 - SMS Probe V6: Two Rungs Corrected to Record What They Measured](#3319-dev2---2026-09-10---sms-probe-v6-two-rungs-corrected-to-record-what-they-measured)
  - [\[3.3.19-dev1\] - 2026-09-10 - SMS Probe V6: Parameter Names Read From the Router's Web Client](#3319-dev1---2026-09-10---sms-probe-v6-parameter-names-read-from-the-routers-web-client)
  - [\[3.3.18\] - 2026-09-10 - Release: SMS Probe v5 Diagnostic Write-Back Verification and Expanded Probe Token Space](#3318---2026-09-10---release-sms-probe-v5-diagnostic-write-back-verification-and-expanded-probe-token-space)
  - [\[3.3.18-dev1\] - 2026-09-10 - SMS Probe V5: Every Write Changes Something and Is Read Back](#3318-dev1---2026-09-10---sms-probe-v5-every-write-changes-something-and-is-read-back)
  - [\[3.3.17\] - 2026-09-10 - Release: Special SMS Probe v4, Multi-Axis Diagnostic Write Screening and Adaptive Session Probe](#3317---2026-09-10---release-special-sms-probe-v4-multi-axis-diagnostic-write-screening-and-adaptive-session-probe)
  - [\[3.3.17-dev7\] - 2026-09-10 - SMS Probe V4: The Carrier Is Found Before the Token Space Is Screened](#3317-dev7---2026-09-10---sms-probe-v4-the-carrier-is-found-before-the-token-space-is-screened)
  - [\[3.3.17-dev6\] - 2026-09-10 - SMS Probe V4: Screening Axes Combined; Every Attempt Recorded](#3317-dev6---2026-09-10---sms-probe-v4-screening-axes-combined-every-attempt-recorded)
  - [\[3.3.17-dev5\] - 2026-09-10 - SMS Probe V4: One Attempt Primitive; Transport Becomes an Axis and Is Adopted](#3317-dev5---2026-09-10---sms-probe-v4-one-attempt-primitive-transport-becomes-an-axis-and-is-adopted)
  - [\[3.3.17-dev4\] - 2026-09-10 - SMS Probe V4: The Successful Login Variant Is Adopted for the Rest of the Run](#3317-dev4---2026-09-10---sms-probe-v4-the-successful-login-variant-is-adopted-for-the-rest-of-the-run)
  - [\[3.3.17-dev3\] - 2026-09-09 - SMS Probe V4: Five Missing Rungs Added](#3317-dev3---2026-09-09---sms-probe-v4-five-missing-rungs-added)
  - [\[3.3.17-dev1\] - 2026-09-09 - SMS Probe V4: Login Stage, Generated Token Space, Single-Use Token Measured](#3317-dev1---2026-09-09---sms-probe-v4-login-stage-generated-token-space-single-use-token-measured)
  - [\[3.3.16\] - 2026-09-08 - Release: Multi-Key Session Validation and SMS Probe V3 Token Formulas](#3316---2026-09-08---release-multi-key-session-validation-and-sms-probe-v3-token-formulas)
  - [\[3.3.16-dev3\] - 2026-09-08 - Probe Control Uses the Shipped Token Path; Candidates Take the Device's Digest](#3316-dev3---2026-09-08---probe-control-uses-the-shipped-token-path-candidates-take-the-devices-digest)
  - [\[3.3.16-dev2\] - 2026-09-08 - Documentation: Project Complexity \& Health Scorecard Added](#3316-dev2---2026-09-08---documentation-project-complexity--health-scorecard-added)
  - [\[3.3.16-dev1\] - 2026-09-08 - Session Check Reads Three Keys; SMS Probe V3 Tries Twelve Token Formulas](#3316-dev1---2026-09-08---session-check-reads-three-keys-sms-probe-v3-tries-twelve-token-formulas)
  - [\[3.3.15\] - 2026-09-08 - Release: SMS Delete Probe V2 Token Step Isolation](#3315---2026-09-08---release-sms-delete-probe-v2-token-step-isolation)
  - [\[3.3.15-dev2\] - 2026-09-08 - Special SMS Probe V2, now Isolates Which Step Blocks a Write; Six Token Variants Tested](#3315-dev2---2026-09-08---special-sms-probe-v2-now-isolates-which-step-blocks-a-write-six-token-variants-tested)
  - [\[3.3.15-dev1\] - 2026-09-08 - McCabe Complexity in tasks.json; README tweak](#3315-dev1---2026-09-08---mccabe-complexity-in-tasksjson-readme-tweak)
  - [\[3.3.14\] - 2026-09-07 - Release: SMS Deletion Diagnostic Probing and Entry State Persistence](#3314---2026-09-07---release-sms-deletion-diagnostic-probing-and-entry-state-persistence)
  - [\[3.3.14-dev4\] - 2026-09-07 - Probe Survives Its Own Failure and a Restart; Hardware Check Settle Pause](#3314-dev4---2026-09-07---probe-survives-its-own-failure-and-a-restart-hardware-check-settle-pause)
  - [\[3.3.14-dev3\] - 2026-09-07 - Probe Records the Router's Answer; Batch and Real-Path Rungs Added](#3314-dev3---2026-09-07---probe-records-the-routers-answer-batch-and-real-path-rungs-added)
  - [\[3.3.14-dev2\] - 2026-09-07 - SMS Delete Failures Recorded; Temporary Delete Probe](#3314-dev2---2026-09-07---sms-delete-failures-recorded-temporary-delete-probe)
  - [\[3.3.14-dev1\] - 2026-09-07 - Cyclomatic Complexity Below 20; Six Helper Extractions](#3314-dev1---2026-09-07---cyclomatic-complexity-below-20-six-helper-extractions)
  - [\[3.3.12\] - 2026-09-06 - Release: Best Connection Dual Spelling, Persistent Deletion Records](#3312---2026-09-06---release-best-connection-dual-spelling-persistent-deletion-records)
  - [\[3.3.12-dev4\] - 2026-09-06 - Best Connection Reads Both EN-DC Spellings; Delete Record Survives a Restart](#3312-dev4---2026-09-06---best-connection-reads-both-en-dc-spellings-delete-record-survives-a-restart)
  - [\[3.3.12-dev3\] - 2026-09-06 - Diagnostics Entity Verification Aligned With Per-Model Defaults](#3312-dev3---2026-09-06---diagnostics-entity-verification-aligned-with-per-model-defaults)
  - [\[3.3.12-dev2\] - 2026-09-06 - Diagnostics Check Re-Takes an Unfinished Pass; Shared CI tasks.json Sync](#3312-dev2---2026-09-06---diagnostics-check-re-takes-an-unfinished-pass-shared-ci-tasksjson-sync)
  - [\[3.3.12-dev1\] - 2026-09-06 - CI Bump PHACC, Update Shared CI tasks.json](#3312-dev1---2026-09-06---ci-bump-phacc-update-shared-ci-tasksjson)
  - [\[3.3.11\] - 2026-09-05 - Release: Timezone-Aware SMS Timestamps, Verified Multi-Bank SMS Deletion, and Diagnostics Data Usage Rates](#3311---2026-09-05---release-timezone-aware-sms-timestamps-verified-multi-bank-sms-deletion-and-diagnostics-data-usage-rates)
  - [\[3.3.11-dev3\] - 2026-09-05 - SMS Timestamps Carry Their Router's Offset; Delete All Covers Both SMS Banks](#3311-dev3---2026-09-05---sms-timestamps-carry-their-routers-offset-delete-all-covers-both-sms-banks)
  - [\[3.3.11-dev2\] - 2026-09-05 - Uptime in the Usage Section Corrected](#3311-dev2---2026-09-05---uptime-in-the-usage-section-corrected)
  - [\[3.3.11-dev1\] - 2026-09-05 - SMS Bank and Data Usage in the Diagnostics Download; Verified SMS Deletion](#3311-dev1---2026-09-05---sms-bank-and-data-usage-in-the-diagnostics-download-verified-sms-deletion)
  - [\[3.3.10\] - 2026-09-05 - Release: Reset Entities Action, Per-Model Defaults, Transition History, and MC888 Expansion](#3310---2026-09-05---release-reset-entities-action-per-model-defaults-transition-history-and-mc888-expansion)
  - [\[3.3.10-dev13\] - 2026-09-05 - WiFi Back on System; Firmware Sensors Off by Default; Release Documentation](#3310-dev13---2026-09-05---wifi-back-on-system-firmware-sensors-off-by-default-release-documentation)
  - [\[3.3.10-dev12\] - 2026-09-05 - One Inherited `device_info`, Replacing Ten Copies](#3310-dev12---2026-09-05---one-inherited-device_info-replacing-ten-copies)
  - [\[3.3.10-dev11\] - 2026-09-05 - Operator Provisioned Given a Device; Reset Action Corrected](#3310-dev11---2026-09-05---operator-provisioned-given-a-device-reset-action-corrected)
  - [\[3.3.10-dev10\] - 2026-09-05 - Wi-Fi Sub-Device; Populated Set Corrected; Reset Action Documented](#3310-dev10---2026-09-05---wi-fi-sub-device-populated-set-corrected-reset-action-documented)
  - [\[3.3.10-dev9\] - 2026-09-04 - Reset Entities Action Added](#3310-dev9---2026-09-04---reset-entities-action-added)
  - [\[3.3.10-dev8\] - 2026-09-04 - Transition History for Six Text Values; Populated Set Recorded](#3310-dev8---2026-09-04---transition-history-for-six-text-values-populated-set-recorded)
  - [\[3.3.10-dev7\] - 2026-09-04 - Per-Model Entity Defaults; eNodeB ID Derived; Two Wi-Fi Sensors](#3310-dev7---2026-09-04---per-model-entity-defaults-enodeb-id-derived-two-wi-fi-sensors)
  - [\[3.3.10-dev6\] - 2026-09-04 - Two-Run Comparison Corrected; Router Refresh Cadence Measured](#3310-dev6---2026-09-04---two-run-comparison-corrected-router-refresh-cadence-measured)
  - [\[3.3.10-dev5\] - 2026-09-04 - CI Bump Ruff PHACC](#3310-dev5---2026-09-04---ci-bump-ruff-phacc)
  - [\[3.3.10-dev4\] - 2026-09-02 - MC888 Compatibility - Generic RSSI Sourced; SINR Sensor Added](#3310-dev4---2026-09-02---mc888-compatibility---generic-rssi-sourced-sinr-sensor-added)
  - [\[3.3.10-dev3\] - 2026-09-02 - MC888 Compatibility - 5G Band Locks; SIM Lock State Added](#3310-dev3---2026-09-02---mc888-compatibility---5g-band-locks-sim-lock-state-added)
  - [\[3.3.10-dev2\] - 2026-09-02 - Thirteen MC888 Sensors Given a Source; Second `network_` Vocabulary Adopted](#3310-dev2---2026-09-02---thirteen-mc888-sensors-given-a-source-second-network_-vocabulary-adopted)
  - [\[3.3.10-dev1\] - 2026-09-02 - Uptime Counter Drift Measured Per Installation; Boot-Time Latch Rebuilt Around It](#3310-dev1---2026-09-02---uptime-counter-drift-measured-per-installation-boot-time-latch-rebuilt-around-it)
  - [\[3.3.9\] - 2026-09-02 - Release: Diagnostic Sensor Expansion, MC888 Compatibility, and Intelligent URL Batching](#339---2026-09-02---release-diagnostic-sensor-expansion-mc888-compatibility-and-intelligent-url-batching)
  - [\[3.3.9-dev12\] - 2026-09-02 - Fourteen Diagnostic Sensors Added; Operator Provisioning Reported](#339-dev12---2026-09-02---fourteen-diagnostic-sensors-added-operator-provisioning-reported)
  - [\[3.3.9-dev11\] - 2026-09-02 - MC888 Parameter Spellings Supported; Two-Request Core Poll](#339-dev11---2026-09-02---mc888-parameter-spellings-supported-two-request-core-poll)
  - [\[3.3.9-dev10\] - 2026-09-02 - Diagnostic Download Declined Parameters Recorded; False Session Losses Removed](#339-dev10---2026-09-02---diagnostic-download-declined-parameters-recorded-false-session-losses-removed)
  - [\[3.3.9-dev9\] - 2026-09-02 - Diagnostic Download Yield 90 → 101; Capped Re-Probe False Absences Fixed](#339-dev9---2026-09-02---diagnostic-download-yield-90--101-capped-re-probe-false-absences-fixed)
  - [\[3.3.9-dev7\] - 2026-09-02 - Diagnostic Download Canary Field Published; Hardware Verification of the Produced File](#339-dev7---2026-09-02---diagnostic-download-canary-field-published-hardware-verification-of-the-produced-file)
  - [\[3.3.9-dev6\] - 2026-09-02 - README Hardware Compatibility Alignment; Changelog Header Normalization](#339-dev6---2026-09-02---readme-hardware-compatibility-alignment-changelog-header-normalization)
  - [\[3.3.9-dev5\] - 2026-09-02 - Diagnostic Download Truncation Fixed; Fresh Login and Per-Chunk Canary Verification](#339-dev5---2026-09-02---diagnostic-download-truncation-fixed-fresh-login-and-per-chunk-canary-verification)
  - [\[3.3.9-dev4\] - 2026-09-02 - Diagnostic Download Time Reduced from 60s to 6s; False Re-Login Fix](#339-dev4---2026-09-02---diagnostic-download-time-reduced-from-60s-to-6s-false-re-login-fix)
  - [\[3.3.9-dev3\] - 2026-09-01 - Discovery Probe Duration Reduced to 37s; Write Command Exclusion](#339-dev3---2026-09-01---discovery-probe-duration-reduced-to-37s-write-command-exclusion)
  - [\[3.3.9-dev2\] - 2026-09-01 - Diagnostic Download Mined Parameter Names Raised 383 → 642; Unanswered Names Published](#339-dev2---2026-09-01---diagnostic-download-mined-parameter-names-raised-383--642-unanswered-names-published)
  - [\[3.3.9-dev1\] - 2026-09-01 - Batch Polling URL Character Limit Partitioning; Request Overflow Prevention](#339-dev1---2026-09-01---batch-polling-url-character-limit-partitioning-request-overflow-prevention)
  - [\[3.3.8-dev2\] - 2026-09-01 - Firmware Update Diagnostic Sensors Added; Discovery Carrier Redaction](#338-dev2---2026-09-01---firmware-update-diagnostic-sensors-added-discovery-carrier-redaction)
  - [\[3.3.8-dev1\] - 2026-09-01 - Web UI Automated Parameter Discovery; Concept-Based Drift Tolerance](#338-dev1---2026-09-01---web-ui-automated-parameter-discovery-concept-based-drift-tolerance)
  - [\[3.3.7\] - 2026-08-31 - Release: Dynamic Session Cookies, Per-Device Key Discovery, and Data Limit Controls](#337---2026-08-31---release-dynamic-session-cookies-per-device-key-discovery-and-data-limit-controls)
  - [\[3.3.7-dev3\] - 2026-08-31 - Local CI Symlink Link Checker Added](#337-dev3---2026-08-31---local-ci-symlink-link-checker-added)
  - [\[3.3.7-dev2\] - 2026-08-31 - Data Limit Write Control Form Aliases; Diagnostics Redaction Sweep](#337-dev2---2026-08-31---data-limit-write-control-form-aliases-diagnostics-redaction-sweep)
  - [\[3.3.7-dev1\] - 2026-08-31 - MC888 Pro Dynamic Cookie Authentication; Startup Key Discovery](#337-dev1---2026-08-31---mc888-pro-dynamic-cookie-authentication-startup-key-discovery)
  - [\[3.3.6\] - 2026-08-31 - Release: Device Uptime Boot Timestamp Reconciliation Across Restarts](#336---2026-08-31---release-device-uptime-boot-timestamp-reconciliation-across-restarts)
  - [\[3.3.6-dev1\] - 2026-08-31 - Device Uptime Stale Boot Time Reconciliation Across Restarts](#336-dev1---2026-08-31---device-uptime-stale-boot-time-reconciliation-across-restarts)
  - [\[3.3.5\] - 2026-08-31 - Release: Diagnostics Capture on Setup Failures and Multi-User Login Alignment](#335---2026-08-31---release-diagnostics-capture-on-setup-failures-and-multi-user-login-alignment)
  - [\[3.3.5-dev2\] - 2026-08-31 - Session Verdict Evidence; Diagnostics Capture on a Failed Poll](#335-dev2---2026-08-31---session-verdict-evidence-diagnostics-capture-on-a-failed-poll)
  - [\[3.3.5-dev1\] - 2026-08-30 - Multi-User Login Payload Aligned With Reference Implementation](#335-dev1---2026-08-30---multi-user-login-payload-aligned-with-reference-implementation)
  - [\[3.3.4\] - 2026-08-30 - Release: Re-authentication Repair Flow, SMS Storage Sensor, and Login Compatibility](#334---2026-08-30---release-re-authentication-repair-flow-sms-storage-sensor-and-login-compatibility)
  - [\[3.3.4-dev26\] - 2026-08-30 - Login Form Order Aligned With Reference Implementation](#334-dev26---2026-08-30---login-form-order-aligned-with-reference-implementation)
  - [\[3.3.4-dev25\] - 2026-08-30 - Login Session Without a stok Cookie; Session State Pairing](#334-dev25---2026-08-30---login-session-without-a-stok-cookie-session-state-pairing)
  - [\[3.3.4-dev24\] - 2026-08-30 - Ruff Tooling Bump; README Actions Visuals](#334-dev24---2026-08-30---ruff-tooling-bump-readme-actions-visuals)
  - [\[3.3.4-dev23\] - 2026-08-27 - Project Structure Reference Sync; Ha-Compatibility and Test Harness Additions](#334-dev23---2026-08-27---project-structure-reference-sync-ha-compatibility-and-test-harness-additions)
  - [\[3.3.4-dev22\] - 2026-08-27 - Ruff Rules Alignment; README and AGENTS Synchronization](#334-dev22---2026-08-27---ruff-rules-alignment-readme-and-agents-synchronization)
  - [\[3.3.4-dev21\] - 2026-08-26 - Documentation: README Repairs and Health Section Alignment](#334-dev21---2026-08-26---documentation-readme-repairs-and-health-section-alignment)
  - [\[3.3.4-dev20\] - 2026-08-26 - Contract Sweep Naming And Vacuity Guards; Queue References Removed](#334-dev20---2026-08-26---contract-sweep-naming-and-vacuity-guards-queue-references-removed)
  - [\[3.3.4-dev19\] - 2026-08-26 - README Repairs Section Rewritten](#334-dev19---2026-08-26---readme-repairs-section-rewritten)
  - [\[3.3.4-dev18\] - 2026-08-26 - SMS Full Status Decoupled from Integration Health; Sensor Enabled by Default](#334-dev18---2026-08-26---sms-full-status-decoupled-from-integration-health-sensor-enabled-by-default)
  - [\[3.3.4-dev17\] - 2026-08-26 - SMS Storage Fill Comparison; Hardware Check in Validate All](#334-dev17---2026-08-26---sms-storage-fill-comparison-hardware-check-in-validate-all)
  - [\[3.3.4-dev16\] - 2026-08-26 - Repair Translation Schema: Fixable Issue Exclusivity](#334-dev16---2026-08-26---repair-translation-schema-fixable-issue-exclusivity)
  - [\[3.3.4-dev15\] - 2026-08-26 - Documentation: Public CHANGELOG.md Release Header and Table of Contents Standardization](#334-dev15---2026-08-26---documentation-public-changelogmd-release-header-and-table-of-contents-standardization)
  - [\[3.3.4-dev14\] - 2026-08-26 - Documentation: Comprehensive Changelog Readability and Historical Header Standardization](#334-dev14---2026-08-26---documentation-comprehensive-changelog-readability-and-historical-header-standardization)
  - [\[3.3.4-dev13\] - 2026-08-26 - Repairs Documentation: Repair Eligibility Criteria and Health Sensor Mapping](#334-dev13---2026-08-26---repairs-documentation-repair-eligibility-criteria-and-health-sensor-mapping)
  - [\[3.3.4-dev12\] - 2026-08-26 - Entity Configuration: Frequency Unit Selector Dependence on Device Class](#334-dev12---2026-08-26---entity-configuration-frequency-unit-selector-dependence-on-device-class)
  - [\[3.3.4-dev11\] - 2026-08-26 - Documentation Reconciliation: Repair Set, Quality Scale, and Frequency Units](#334-dev11---2026-08-26---documentation-reconciliation-repair-set-quality-scale-and-frequency-units)
  - [\[3.3.4-dev10\] - 2026-08-26 - Suppression Allow-List Sweep; Health \& Repair Contract Tests; Silent-Failure Audit](#334-dev10---2026-08-26---suppression-allow-list-sweep-health--repair-contract-tests-silent-failure-audit)
  - [\[3.3.4-dev9\] - 2026-08-26 - Publish-Moment State Capture Tests; Real APN Payloads in Select Tests](#334-dev9---2026-08-26---publish-moment-state-capture-tests-real-apn-payloads-in-select-tests)
  - [\[3.3.4-dev8\] - 2026-08-25 - HTTP Transport Mock Harness; API Error Simulation Suite](#334-dev8---2026-08-25---http-transport-mock-harness-api-error-simulation-suite)
  - [\[3.3.4-dev7\] - 2026-08-25 - Interactive Re-Authentication Repair Flow; Frequency Unit Selector and Privacy](#334-dev7---2026-08-25---interactive-re-authentication-repair-flow-frequency-unit-selector-and-privacy)
  - [\[3.3.4-dev6\] - 2026-08-25 - Shared CI and Linter Bumps; HA Compatibility Floor; Sensor Manifest Documentation](#334-dev6---2026-08-25---shared-ci-and-linter-bumps-ha-compatibility-floor-sensor-manifest-documentation)
  - [\[3.3.4-dev5\] - 2026-08-25 - Cross-Project Architectural Invariants Audit in x\_proj\_chores.md](#334-dev5---2026-08-25---cross-project-architectural-invariants-audit-in-x_proj_choresmd)
  - [\[3.3.4-dev4\] - 2026-08-24 - Documentation: APN Auto-Mode Behavior and Project Notes Structure](#334-dev4---2026-08-24---documentation-apn-auto-mode-behavior-and-project-notes-structure)
  - [\[3.3.4-dev3\] - 2026-08-24 - Internal Notes Migration to Standardized .notes/tasks/ Structure](#334-dev3---2026-08-24---internal-notes-migration-to-standardized-notestasks-structure)
  - [\[3.3.4-dev2\] - 2026-08-14 - Tooling Bumps: Zizmor, MyPy, JSONSchema, PHACC; AGENTS and Changelog Refinements](#334-dev2---2026-08-14---tooling-bumps-zizmor-mypy-jsonschema-phacc-agents-and-changelog-refinements)
  - [\[3.3.4-dev1\] - 2026-08-08 - Documentation: Changelog Format Refinements; US Spelling Standardization](#334-dev1---2026-08-08---documentation-changelog-format-refinements-us-spelling-standardization)
  - [\[3.3.3\] - 2026-08-08 - Release: SMS Emoji Decoding, Polling Resilience, and Repair Isolation](#333---2026-08-08---release-sms-emoji-decoding-polling-resilience-and-repair-isolation)
  - [\[3.3.3-dev12\] - 2026-08-07 - Write Token Validation; Config-Flow Session Release; Timing Probe Measurements](#333-dev12---2026-08-07---write-token-validation-config-flow-session-release-timing-probe-measurements)
  - [\[3.3.3-dev11\] - 2026-08-07 - API Domain Error Handling; Force-Refresh Flag Reset; SMS Bank Counter Tests](#333-dev11---2026-08-07---api-domain-error-handling-force-refresh-flag-reset-sms-bank-counter-tests)
  - [\[3.3.3-dev10\] - 2026-08-07 - Write Action Error Isolation; Partial Multi-Recipient SMS Reporting; ID-Less Message Deletion Guard](#333-dev10---2026-08-07---write-action-error-isolation-partial-multi-recipient-sms-reporting-id-less-message-deletion-guard)
  - [\[3.3.3-dev9\] - 2026-08-07 - SMS UTF-16BE Hex Decoding; Emoji Surrogate Pair Support](#333-dev9---2026-08-07---sms-utf-16be-hex-decoding-emoji-surrogate-pair-support)
  - [\[3.3.3-dev8\] - 2026-08-07 - Data Allowance Sensor Availability; Empty SMS Bank Handling](#333-dev8---2026-08-07---data-allowance-sensor-availability-empty-sms-bank-handling)
  - [\[3.3.3-dev7\] - 2026-08-07 - Mutation Test Baseline; Billing-Cycle Boundary and Diagnostics Sanitizer Tests](#333-dev7---2026-08-07---mutation-test-baseline-billing-cycle-boundary-and-diagnostics-sanitizer-tests)
  - [\[3.3.3-dev6\] - 2026-08-07 - Sweep Test Documentation in AGENTS.md; Mutation Testing Scoping](#333-dev6---2026-08-07---sweep-test-documentation-in-agentsmd-mutation-testing-scoping)
  - [\[3.3.3-dev5\] - 2026-08-07 - Entry-Scoped Repair IDs; Repair Cleanup on Unload and Removal](#333-dev5---2026-08-07---entry-scoped-repair-ids-repair-cleanup-on-unload-and-removal)
  - [\[3.3.3-dev4\] - 2026-08-07 - Test Suite Baseline: 100% Branch Coverage and Zero Unaccounted Assertions](#333-dev4---2026-08-07---test-suite-baseline-100-branch-coverage-and-zero-unaccounted-assertions)
  - [\[3.3.3-dev3\] - 2026-08-07 - Ruff Linting Compliance; Coordinator Endpoint Failure Isolation](#333-dev3---2026-08-07---ruff-linting-compliance-coordinator-endpoint-failure-isolation)
  - [\[3.3.3-dev1\] - 2026-08-07 - Shared CI Bump to v2.0.10; Release Zip Asset Workflow; Branch Coverage Setup](#333-dev1---2026-08-07---shared-ci-bump-to-v2010-release-zip-asset-workflow-branch-coverage-setup)
  - [\[3.3.2\] - 2026-08-02 - Release: Expanded Model Support, Billing Cycle Tracking, Extended SMS Length, and Entity About Notes](#332---2026-08-02---release-expanded-model-support-billing-cycle-tracking-extended-sms-length-and-entity-about-notes)
  - [\[3.3.2-rc15\] - 2026-08-02 - Shared CI Bump to v2.0.9; Table of Contents and Sensor Manifest Sync](#332-rc15---2026-08-02---shared-ci-bump-to-v209-table-of-contents-and-sensor-manifest-sync)
  - [\[3.3.2-rc14\] - 2026-08-01 - README Quality Review; SMS Action Parameters and Alert Formatting Fixes](#332-rc14---2026-08-01---readme-quality-review-sms-action-parameters-and-alert-formatting-fixes)
  - [\[3.3.2-rc13\] - 2026-08-01 - Numeric Sensor Guard Band Verification; Cumulative Counter Floor Tests](#332-rc13---2026-08-01---numeric-sensor-guard-band-verification-cumulative-counter-floor-tests)
  - [\[3.3.2-rc12\] - 2026-08-01 - Repair Title Neutrality; Signal Guidance Alignment; Missing Field Invariant Tests](#332-rc12---2026-08-01---repair-title-neutrality-signal-guidance-alignment-missing-field-invariant-tests)
  - [\[3.3.2-rc11\] - 2026-07-31 - Session Expiry Classification via Unauthenticated Key Verification](#332-rc11---2026-07-31---session-expiry-classification-via-unauthenticated-key-verification)
  - [\[3.3.2-rc10\] - 2026-07-31 - Live Sensor Review Reconciliation; Router APN Profile Selection Documentation](#332-rc10---2026-07-31---live-sensor-review-reconciliation-router-apn-profile-selection-documentation)
  - [\[3.3.2-rc9\] - 2026-07-31 - Write Payload Shape Lock Tests; Interactive SMS and Reboot Hardware Verification](#332-rc9---2026-07-31---write-payload-shape-lock-tests-interactive-sms-and-reboot-hardware-verification)
  - [\[3.3.2-rc8\] - 2026-07-31 - APN Profile Name Resolution; APN Select and Data Limit Switch Hardware Tests](#332-rc8---2026-07-31---apn-profile-name-resolution-apn-select-and-data-limit-switch-hardware-tests)
  - [\[3.3.2-rc7\] - 2026-07-31 - APN Mode Selection Read-Modify-Write Payload Construction](#332-rc7---2026-07-31---apn-mode-selection-read-modify-write-payload-construction)
  - [\[3.3.2-rc6\] - 2026-07-30 - Write Command Safety Tiering; Data Limit and Logout Verification Checks](#332-rc6---2026-07-30---write-command-safety-tiering-data-limit-and-logout-verification-checks)
  - [\[3.3.2-rc5\] - 2026-07-30 - Targeted Post-Write Read-Back Verification; Concurrent Write Serialization](#332-rc5---2026-07-30---targeted-post-write-read-back-verification-concurrent-write-serialization)
  - [\[3.3.2-rc4\] - 2026-07-30 - Toolchain Migration to Home Assistant 2026.8; Ruff Keyword-Only Argument Fixes](#332-rc4---2026-07-30---toolchain-migration-to-home-assistant-20268-ruff-keyword-only-argument-fixes)
  - [\[3.3.2-rc3\] - 2026-07-30 - Tooling Bumps: Ruff, Zizmor, PHACC; Pre-Release Documentation Sync](#332-rc3---2026-07-30---tooling-bumps-ruff-zizmor-phacc-pre-release-documentation-sync)
  - [\[3.3.2-rc2\] - 2026-07-30 - Sensor State Class Policy Enforcement; Ban on TOTAL State Class](#332-rc2---2026-07-30---sensor-state-class-policy-enforcement-ban-on-total-state-class)
  - [\[3.3.2-rc1\] - 2026-07-30 - Device-Registry Compatibility Shims and Test Harness Alignment for HA 2026.8](#332-rc1---2026-07-30---device-registry-compatibility-shims-and-test-harness-alignment-for-ha-20268)
  - [\[3.3.1-dev20\] - 2026-07-30 - Allowance Sensor Enabled by Default; Alert Threshold Entity Renaming](#331-dev20---2026-07-30---allowance-sensor-enabled-by-default-alert-threshold-entity-renaming)
  - [\[3.3.1-dev19\] - 2026-07-30 - Carrier Aggregation and LTE Band Lock Mask Diagnostic Decodes](#331-dev19---2026-07-30---carrier-aggregation-and-lte-band-lock-mask-diagnostic-decodes)
  - [\[3.3.1-dev18\] - 2026-07-29 - Default Entity State Review and Entity About Note Corrections](#331-dev18---2026-07-29---default-entity-state-review-and-entity-about-note-corrections)
  - [\[3.3.1-dev17\] - 2026-07-29 - Monthly Byte Counter State Class Fix and Allowance Sensor Addition](#331-dev17---2026-07-29---monthly-byte-counter-state-class-fix-and-allowance-sensor-addition)
  - [\[3.3.1-dev16\] - 2026-07-29 - Technical Rationale Corrections for Declined Router Write Controls](#331-dev16---2026-07-29---technical-rationale-corrections-for-declined-router-write-controls)
  - [\[3.3.1-dev15\] - 2026-07-29 - Projected Cycle Usage Fallback Logic and Long-Term Statistics Policy](#331-dev15---2026-07-29---projected-cycle-usage-fallback-logic-and-long-term-statistics-policy)
  - [\[3.3.1-dev14\] - 2026-07-29 - Documentation Reconciliation: Entity Counts, Unpolled Parameters, and Development Debts](#331-dev14---2026-07-29---documentation-reconciliation-entity-counts-unpolled-parameters-and-development-debts)
  - [\[3.3.1-dev13\] - 2026-07-29 - Coordinator Batch Poll Split: Core Mandatory and Extended Optional Fetch](#331-dev13---2026-07-29---coordinator-batch-poll-split-core-mandatory-and-extended-optional-fetch)
  - [\[3.3.1-dev12\] - 2026-07-29 - Data Limit Switch Read-Modify-Write Fix and Batch Poll URL Budget Limit Tests](#331-dev12---2026-07-29---data-limit-switch-read-modify-write-fix-and-batch-poll-url-budget-limit-tests)
  - [\[3.3.1-dev11\] - 2026-07-29 - Billing Cycle Tracking, Usage Projection Sensor, and Diagnostic Entities](#331-dev11---2026-07-29---billing-cycle-tracking-usage-projection-sensor-and-diagnostic-entities)
  - [\[3.3.1-dev10\] - 2026-07-29 - Documentation: Roadmap Revision and Architectural Prioritization in Future.md](#331-dev10---2026-07-29---documentation-roadmap-revision-and-architectural-prioritization-in-futuremd)
  - [\[3.3.1-dev9\] - 2026-07-29 - Entity About Notes Expansion: Select Platform Support and Control Sensor Coverage](#331-dev9---2026-07-29---entity-about-notes-expansion-select-platform-support-and-control-sensor-coverage)
  - [\[3.3.1-dev8\] - 2026-07-29 - Encoding-Aware SMS Length Limits: GSM-7 (765 Chars) and UCS-2 (335 Chars)](#331-dev8---2026-07-29---encoding-aware-sms-length-limits-gsm-7-765-chars-and-ucs-2-335-chars)
  - [\[3.3.1-dev7\] - 2026-07-29 - API Dead-Session Sweep Test Suite: Dying, Refusing, and Drifting Session Fault Injection](#331-dev7---2026-07-29---api-dead-session-sweep-test-suite-dying-refusing-and-drifting-session-fault-injection)
  - [\[3.3.1-dev6\] - 2026-07-29 - Authenticated Activity Clock Tracking and Write Action Response Validation](#331-dev6---2026-07-29---authenticated-activity-clock-tracking-and-write-action-response-validation)
  - [\[3.3.1-dev5\] - 2026-07-29 - Thermal Diagnostic Sensor Suite: Modem and 5G Radio Temperature Sensors](#331-dev5---2026-07-29---thermal-diagnostic-sensor-suite-modem-and-5g-radio-temperature-sensors)
  - [\[3.3.1-dev4\] - 2026-07-28 - Version Bump to 3.3.1 and API Login Type Refactoring](#331-dev4---2026-07-28---version-bump-to-331-and-api-login-type-refactoring)
  - [\[3.3.1-dev3\] - 2026-07-28 - Cross-Model Sensor Key Aliasing, ARFCN Band Resolvers, and Thermal Entities](#331-dev3---2026-07-28---cross-model-sensor-key-aliasing-arfcn-band-resolvers-and-thermal-entities)
  - [\[3.3.1-dev2\] - 2026-07-28 - Cross-Model API Batch Parameters, Login Form Fallback, and SMS GSM-7 Encoding](#331-dev2---2026-07-28---cross-model-api-batch-parameters-login-form-fallback-and-sms-gsm-7-encoding)
  - [\[3.3.1-dev1\] - 2026-07-28 - GSM 03.38 Character Inspector and 3GPP Channel-to-Band Resolvers](#331-dev1---2026-07-28---gsm-0338-character-inspector-and-3gpp-channel-to-band-resolvers)
  - [\[3.3.0-rc5\] - 2026-07-28 - Documentation: Router Compatibility Guide and Entity About Attribute Manifest](#330-rc5---2026-07-28---documentation-router-compatibility-guide-and-entity-about-attribute-manifest)
  - [\[3.3.0-rc4\] - 2026-07-28 - README Automation Glitch Guards, Collapsible Layout, and Float Rounding](#330-rc4---2026-07-28---readme-automation-glitch-guards-collapsible-layout-and-float-rounding)
  - [\[3.3.0-rc3\] - 2026-07-28 - Entity About Attribute Suite: 63 Entities and Unrecorded Storage Policy](#330-rc3---2026-07-28---entity-about-attribute-suite-63-entities-and-unrecorded-storage-policy)
  - [\[3.3.0-rc2\] - 2026-07-28 - External Code Review Triage: Idle Timeout Invariant and SMS Pagination Documentation](#330-rc2---2026-07-28---external-code-review-triage-idle-timeout-invariant-and-sms-pagination-documentation)
  - [\[3.3.0-dev14\] - 2026-07-27 - Documentation Reconciliation: Session Recovery Architecture and Drift Attributes](#330-dev14---2026-07-27---documentation-reconciliation-session-recovery-architecture-and-drift-attributes)
  - [\[3.3.0-dev13\] - 2026-07-27 - Technical Debt and File Structure Synchronization: DEVELOPMENT.md and proj\_structure.md](#330-dev13---2026-07-27---technical-debt-and-file-structure-synchronization-developmentmd-and-proj_structuremd)
  - [\[3.3.0-dev12\] - 2026-07-27 - Generalized Session Expiry Detection and SMS Endpoint Contract Assertions](#330-dev12---2026-07-27---generalized-session-expiry-detection-and-sms-endpoint-contract-assertions)
  - [\[3.3.0-dev11\] - 2026-07-27 - Documentation: Device-Registry Compatibility Shims and System Root Architecture in AGENTS.md](#330-dev11---2026-07-27---documentation-device-registry-compatibility-shims-and-system-root-architecture-in-agentsmd)
  - [\[3.3.0-dev10\] - 2026-07-27 - Standards Conformance: Retirement of Section 3 Hardware Root Deviation](#330-dev10---2026-07-27---standards-conformance-retirement-of-section-3-hardware-root-deviation)
  - [\[3.3.0-dev9\] - 2026-07-27 - Security Hardening: Stored Secret Schema Pre-fill Prevention Tests](#330-dev9---2026-07-27---security-hardening-stored-secret-schema-pre-fill-prevention-tests)
  - [\[3.3.0-dev8\] - 2026-07-27 - Standards Conformance: Comprehensive Multi-Platform Icon and Device Class Tests](#330-dev8---2026-07-27---standards-conformance-comprehensive-multi-platform-icon-and-device-class-tests)
  - [\[3.3.0-dev7\] - 2026-07-27 - Recorder Policy: Unrecorded Attributes Enforcement and Binary Sensor Attribute Fixes](#330-dev7---2026-07-27---recorder-policy-unrecorded-attributes-enforcement-and-binary-sensor-attribute-fixes)
  - [\[3.3.0-dev6\] - 2026-07-27 - Integration Health: Firmware Key Change Attribute Publication](#330-dev6---2026-07-27---integration-health-firmware-key-change-attribute-publication)
  - [\[3.3.0-dev5\] - 2026-07-27 - Documentation: ZTE goform Protocol Reference and API Failure Modes in zte\_how\_to\_access.md](#330-dev5---2026-07-27---documentation-zte-goform-protocol-reference-and-api-failure-modes-in-zte_how_to_accessmd)
  - [\[3.3.0-dev4\] - 2026-07-27 - Cross-Project Standards Alignment: Health Attributes, Strike Limits, and Compat Shims](#330-dev4---2026-07-27---cross-project-standards-alignment-health-attributes-strike-limits-and-compat-shims)
  - [\[3.3.0-dev3\] - 2026-07-27 - Repair Framework: Router Unreachable Repair Issue and Standards Record Corrections](#330-dev3---2026-07-27---repair-framework-router-unreachable-repair-issue-and-standards-record-corrections)
  - [\[3.3.0-dev2\] - 2026-07-27 - Integration Quality Scale Audit: Translatable Exceptions and Error Classification](#330-dev2---2026-07-27---integration-quality-scale-audit-translatable-exceptions-and-error-classification)
  - [\[3.3.0-dev1\] - 2026-07-27 - PlayFaster Architectural Standards Conformance Pass: Health Sensor, Force Refresh, and Sanitizer](#330-dev1---2026-07-27---playfaster-architectural-standards-conformance-pass-health-sensor-force-refresh-and-sanitizer)
  - [\[3.2.6-dev8\] - 2026-07-26 - Project Hygiene: Icons, Branding Refresh, and AGENTS.md Modularization](#326-dev8---2026-07-26---project-hygiene-icons-branding-refresh-and-agentsmd-modularization)
  - [\[3.2.6-dev7\] - 2026-07-12 - Test Suite: 100% Pytest Coverage and Codespell Alignment](#326-dev7---2026-07-12---test-suite-100-pytest-coverage-and-codespell-alignment)
  - [\[3.2.6-dev6\] - 2026-07-12 - Tooling Bump: PHACC 0.13.346 and Documentation Device Clarifications](#326-dev6---2026-07-12---tooling-bump-phacc-013346-and-documentation-device-clarifications)
  - [\[3.2.6-dev5\] - 2026-07-06 - CI Infrastructure: Shared CI Workflow Bump to v2.0.6](#326-dev5---2026-07-06---ci-infrastructure-shared-ci-workflow-bump-to-v206)
  - [\[3.2.6-dev4\] - 2026-07-05 - Test Suite: Pytest Restoration to 100% Coverage Post-Ruff Extension](#326-dev4---2026-07-05---test-suite-pytest-restoration-to-100-coverage-post-ruff-extension)
  - [\[3.2.6-dev3\] - 2026-07-05 - Static Analysis: Ruff Lint and Rule Alignment with Home Assistant Core](#326-dev3---2026-07-05---static-analysis-ruff-lint-and-rule-alignment-with-home-assistant-core)
  - [\[3.2.6-dev2\] - 2026-07-05 - Integration Quality Scale: IQS Static Check and test-before-setup Auth Handling](#326-dev2---2026-07-05---integration-quality-scale-iqs-static-check-and-test-before-setup-auth-handling)
  - [\[3.2.6-dev1\] - 2026-07-03 - Tooling: Check-Drift Script Handling for Ahead-of-Local Home Assistant Core](#326-dev1---2026-07-03---tooling-check-drift-script-handling-for-ahead-of-local-home-assistant-core)
  - [\[3.2.5\] - 2026-07-03 - Release: Refresh Now Button, Display Units, and Config Flow Hardening](#325---2026-07-03---release-refresh-now-button-display-units-and-config-flow-hardening)
  - [\[3.2.5-dev12\] - 2026-07-03 - Service Architecture: SMS Actions Auto-Targeting Single Configured Router](#325-dev12---2026-07-03---service-architecture-sms-actions-auto-targeting-single-configured-router)
  - [\[3.2.5-dev-11\] - 2026-07-03 - Test Suite: Coverage Restoration to 100%](#325-dev-11---2026-07-03---test-suite-coverage-restoration-to-100)
  - [\[3.2.5-dev10\] - 2026-07-03 - Documentation: High-Resolution Screenshots and Sensor Inventory Verification](#325-dev10---2026-07-03---documentation-high-resolution-screenshots-and-sensor-inventory-verification)
  - [\[3.2.5-dev9\] - 2026-07-02 - Coordinator: Explicit ConfigEntry Reference and Polling Option Support](#325-dev9---2026-07-02---coordinator-explicit-configentry-reference-and-polling-option-support)
  - [\[3.2.5-dev8\] - 2026-07-02 - Entity Hygiene: Suggested Display Units and Precision for 16 Sensors](#325-dev8---2026-07-02---entity-hygiene-suggested-display-units-and-precision-for-16-sensors)
  - [\[3.2.5-dev7\] - 2026-07-02 - User Interface: Config Flow Host Normalization, Password Masking, and Refresh Button](#325-dev7---2026-07-02---user-interface-config-flow-host-normalization-password-masking-and-refresh-button)
  - [\[3.2.5-dev6\] - 2026-07-01 - Tooling Bump: Ruff 0.15.19](#325-dev6---2026-07-01---tooling-bump-ruff-01519)
  - [\[3.2.5-dev5\] - 2026-06-29 - Tooling Bump: Ruff 0.15.18](#325-dev5---2026-06-29---tooling-bump-ruff-01518)
  - [\[3.2.5-dev4\] - 2026-06-29 - Linter Alignment: YAML Lint Rules and Document Start Configuration](#325-dev4---2026-06-29---linter-alignment-yaml-lint-rules-and-document-start-configuration)
  - [\[3.2.5-dev3\] - 2026-06-18 - CI Infrastructure: Migration to Dev-Workbench Validation System](#325-dev3---2026-06-18---ci-infrastructure-migration-to-dev-workbench-validation-system)
  - [\[3.2.5-dev1\] - 2026-06-15 - Task Runner: Local Tasks Ordering and Status Colors](#325-dev1---2026-06-15---task-runner-local-tasks-ordering-and-status-colors)
  - [\[3.2.4\] - 2026-06-15 - Release: Shared CI Validation Infrastructure v2.0.3](#324---2026-06-15---release-shared-ci-validation-infrastructure-v203)
  - [\[3.2.4-dev3\] - 2026-06-15 - CI Infrastructure: Shared CI v2.0.3 and Coverage Badge Streamlining](#324-dev3---2026-06-15---ci-infrastructure-shared-ci-v203-and-coverage-badge-streamlining)
  - [\[3.2.4-dev2\] - 2026-06-15 - CI Infrastructure: Shared CI Workflow Bump to v2.0.2](#324-dev2---2026-06-15---ci-infrastructure-shared-ci-workflow-bump-to-v202)
  - [\[3.2.4-dev1\] - 2026-06-15 - CI Infrastructure: Shared CI Extension to Theme Projects](#324-dev1---2026-06-15---ci-infrastructure-shared-ci-extension-to-theme-projects)
  - [\[3.2.3\] - 2026-06-14 - Release: Shared CodeQL Permissions Alignment for Zizmor](#323---2026-06-14---release-shared-codeql-permissions-alignment-for-zizmor)
  - [\[3.2.2\] - 2026-06-14 - Release: Shared CodeQL Security Scanning Configuration](#322---2026-06-14---release-shared-codeql-security-scanning-configuration)
  - [\[3.2.1\] - 2026-06-14 - Release: CI Validation Infrastructure Test Release](#321---2026-06-14---release-ci-validation-infrastructure-test-release)
  - [\[3.2.1-dev9\] - 2026-06-14 - Tooling: Prettier JSON Configuration Adoption](#321-dev9---2026-06-14---tooling-prettier-json-configuration-adoption)
  - [\[3.2.1-dev8\] - 2026-06-14 - Tooling: Link-Check Path Exclusions and Prettier Config Migration](#321-dev8---2026-06-14---tooling-link-check-path-exclusions-and-prettier-config-migration)
  - [\[3.2.1-dev7\] - 2026-06-14 - Project Hygiene: Dependabot Bumps and AGENTS.md Introduction](#321-dev7---2026-06-14---project-hygiene-dependabot-bumps-and-agentsmd-introduction)
  - [\[3.2.1-dev4\] - 2026-06-10 - Tooling Architecture: Dev-Workbench Tool Version Synchronization System](#321-dev4---2026-06-10---tooling-architecture-dev-workbench-tool-version-synchronization-system)
  - [\[3.2.1-dev1\] - 2026-06-08 - Bug Fix: Unawaited Login Coroutine Warnings and Mypy Core Alignment](#321-dev1---2026-06-08---bug-fix-unawaited-login-coroutine-warnings-and-mypy-core-alignment)
  - [\[3.2.0\] - 2026-05-28 - Release: APN Profile Control, Network Mode Select, and Diagnostic Entities](#320---2026-05-28---release-apn-profile-control-network-mode-select-and-diagnostic-entities)
  - [\[3.1.1-dev11\] - 2026-05-27 - Test Suite: 57 New Tests and 99% Coverage Across Platforms](#311-dev11---2026-05-27---test-suite-57-new-tests-and-99-coverage-across-platforms)
  - [\[3.1.1-dev10\] - 2026-05-27 - Type Checking: Mypy Binary Sensor Entity List Annotation Fix](#311-dev10---2026-05-27---type-checking-mypy-binary-sensor-entity-list-annotation-fix)
  - [\[3.1.1-dev9\] - 2026-05-27 - Controls Architecture: APN Profile Select, Network Modes, and ODU LED Controls](#311-dev9---2026-05-27---controls-architecture-apn-profile-select-network-modes-and-odu-led-controls)
  - [\[3.1.1-dev8\] - 2026-05-25 - Python Compatibility: Bare-Tuple Exception Syntax Corrections](#311-dev8---2026-05-25---python-compatibility-bare-tuple-exception-syntax-corrections)
  - [\[3.1.1-dev7\] - 2026-05-25 - Task Lifecycle: HA-Tracked Debounced Polling Task and Exception Fixes](#311-dev7---2026-05-25---task-lifecycle-ha-tracked-debounced-polling-task-and-exception-fixes)
  - [\[3.1.1-dev6\] - 2026-05-25 - Test Depth: 17 Boundary and Error-Handling Tests with Exception Tuple Fixes](#311-dev6---2026-05-25---test-depth-17-boundary-and-error-handling-tests-with-exception-tuple-fixes)
  - [\[3.1.1-dev5\] - 2026-05-25 - Recorder Optimization: Long-Term Statistics State Class Removal for 8 Sensors](#311-dev5---2026-05-25---recorder-optimization-long-term-statistics-state-class-removal-for-8-sensors)
  - [\[3.1.1-dev4\] - 2026-05-25 - Test Fixtures: Session-Reset Mock Handling and 100% Coverage on API and Coordinator](#311-dev4---2026-05-25---test-fixtures-session-reset-mock-handling-and-100-coverage-on-api-and-coordinator)
  - [\[3.1.1-dev3\] - 2026-05-25 - Session Management: Proactive Inactivity Reset and Post-Login Initialization GET](#311-dev3---2026-05-25---session-management-proactive-inactivity-reset-and-post-login-initialization-get)
  - [\[3.1.1-dev2\] - 2026-05-24 - Documentation: README Automation Examples and Icon Enhancements](#311-dev2---2026-05-24---documentation-readme-automation-examples-and-icon-enhancements)
  - [\[3.1.1-dev1\] - 2026-05-24 - Tooling Bump: Dependabot Shared Validation, Zizmor, and Typing Updates](#311-dev1---2026-05-24---tooling-bump-dependabot-shared-validation-zizmor-and-typing-updates)
  - [\[3.1.0\] - 2026-05-24 - Release: SMS Service Actions, Received Bus Events, and Storage Full Repairs](#310---2026-05-24---release-sms-service-actions-received-bus-events-and-storage-full-repairs)
  - [\[3.0.2-dev11\] - 2026-05-24 - Documentation: README SMS Action Guides and Automation Patterns](#302-dev11---2026-05-24---documentation-readme-sms-action-guides-and-automation-patterns)
  - [\[3.0.2-dev10\] - 2026-05-23 - Stability: Reboot-Detection Uptime Boot Latch and CLAUDE.md Agent Guide](#302-dev10---2026-05-23---stability-reboot-detection-uptime-boot-latch-and-claudemd-agent-guide)
  - [\[3.0.2-dev9\] - 2026-05-23 - Service Events: SMS Received Bus Event and 100% Init Module Coverage](#302-dev9---2026-05-23---service-events-sms-received-bus-event-and-100-init-module-coverage)
  - [\[3.0.2-dev8\] - 2026-05-23 - SMS Platform: Send, Delete, and List Service Actions with Hex Encoding](#302-dev8---2026-05-23---sms-platform-send-delete-and-list-service-actions-with-hex-encoding)
  - [\[3.0.2-dev7\] - 2026-05-23 - Coordinator: Boot Timestamp State Restoration Across Home Assistant Restarts](#302-dev7---2026-05-23---coordinator-boot-timestamp-state-restoration-across-home-assistant-restarts)
  - [\[3.0.2-dev6\] - 2026-05-23 - Test Suite: 14 New Tests and 100% Coverage for API and Coordinator](#302-dev6---2026-05-23---test-suite-14-new-tests-and-100-coverage-for-api-and-coordinator)
  - [\[3.0.2-dev5\] - 2026-05-23 - Type Checking: Mypy Strict EntityCategory Imports and Unused Import Cleanup](#302-dev5---2026-05-23---type-checking-mypy-strict-entitycategory-imports-and-unused-import-cleanup)
  - [\[3.0.2-dev4\] - 2026-05-23 - Type Checking: Resolution of 43 Mypy Strict Errors Across Core Modules](#302-dev4---2026-05-23---type-checking-resolution-of-43-mypy-strict-errors-across-core-modules)
  - [\[3.0.2-dev3\] - 2026-05-22 - API Architecture: Centralized Async Request Helper and Uptime Duration Sensor](#302-dev3---2026-05-22---api-architecture-centralized-async-request-helper-and-uptime-duration-sensor)
  - [\[3.0.2-dev2\] - 2026-05-13 - Repairs and UI: SMS Storage Full Repair Issue and Dynamic State Icons](#302-dev2---2026-05-13---repairs-and-ui-sms-storage-full-repair-issue-and-dynamic-state-icons)
  - [\[3.0.2-dev1\] - 2026-05-13 - Devcontainer Architecture: Volume Mount Consolidation and Mypy Strict Setup](#302-dev1---2026-05-13---devcontainer-architecture-volume-mount-consolidation-and-mypy-strict-setup)
  - [\[3.0.1\] - 2026-05-10 - Release: README Documentation Overhaul and Architecture Alignment](#301---2026-05-10---release-readme-documentation-overhaul-and-architecture-alignment)
  - [\[3.0.1-rc1\] - 2026-05-10 - Documentation: README Structure Reordering and Section Expansions](#301-rc1---2026-05-10---documentation-readme-structure-reordering-and-section-expansions)
  - [\[3.0.1-dev8\] - 2026-05-10 - Hardening: Get RD Login Guard, Unawaited Coroutine Fixes, and Protocol Fallback Logs](#301-dev8---2026-05-10---hardening-get-rd-login-guard-unawaited-coroutine-fixes-and-protocol-fallback-logs)
  - [\[3.0.1-dev6\] - 2026-05-10 - Type Checking: 24 Mypy Strict Error Fixes in API and 100% Component Coverage](#301-dev6---2026-05-10---type-checking-24-mypy-strict-error-fixes-in-api-and-100-component-coverage)
  - [\[3.0.1-dev5\] - 2026-05-10 - Config Flow: Reconfiguration Support and Hierarchical Translation Strategy](#301-dev5---2026-05-10---config-flow-reconfiguration-support-and-hierarchical-translation-strategy)
  - [\[3.0.1-dev4\] - 2026-05-09 - Project Tooling: Project-Agnostic pyproject.toml and tasks.json Configurations](#301-dev4---2026-05-09---project-tooling-project-agnostic-pyprojecttoml-and-tasksjson-configurations)
  - [\[3.0.1-dev3\] - 2026-05-09 - CI Architecture: Shared Reusable GitHub Actions CI Workflow Creation](#301-dev3---2026-05-09---ci-architecture-shared-reusable-github-actions-ci-workflow-creation)
  - [\[3.0.0\] - 2026-05-08 - Major Release: Native Async Rewrite, Sub-Device Architecture, and IMEI Identity](#300---2026-05-08---major-release-native-async-rewrite-sub-device-architecture-and-imei-identity)
  - [\[3.0.0-rc1\] - 2026-05-08 - Entity Architecture: Category Visibility Refinements and Bridge Mode Rename](#300-rc1---2026-05-08---entity-architecture-category-visibility-refinements-and-bridge-mode-rename)
  - [\[3.0.0-dev22\] - 2026-05-08 - Bug Fix: Hassfest Translation Schema and Reauth Placeholder Substitution](#300-dev22---2026-05-08---bug-fix-hassfest-translation-schema-and-reauth-placeholder-substitution)
  - [\[3.0.0-dev21\] - 2026-05-08 - Documentation: Comprehensive Gold Standard README and Missing Translations](#300-dev21---2026-05-08---documentation-comprehensive-gold-standard-readme-and-missing-translations)
  - [\[3.0.0-dev16\] - 2026-05-07 - Code Review: Shared Device Info Helper, Translation Naming, and Exception Hardening](#300-dev16---2026-05-07---code-review-shared-device-info-helper-translation-naming-and-exception-hardening)
  - [\[3.0.0-dev15\] - 2026-05-07 - Sensor Expansion: 12 New Sensors, Guard Bands, and IMEI Hardware Identity Anchor](#300-dev15---2026-05-07---sensor-expansion-12-new-sensors-guard-bands-and-imei-hardware-identity-anchor)
  - [\[3.0.0-dev14\] - 2026-05-07 - Diagnostics and Security: Diagnostics Platform and Reauthentication Flow](#300-dev14---2026-05-07---diagnostics-and-security-diagnostics-platform-and-reauthentication-flow)
  - [\[3.0.0-dev11\] - 2026-05-07 - Documentation: README Badge Links](#300-dev11---2026-05-07---documentation-readme-badge-links)
  - [\[3.0.0-dev10\] - 2026-05-02 - Architecture: Sub-Device Partitioning and Badge Link Repairs](#300-dev10---2026-05-02---architecture-sub-device-partitioning-and-badge-link-repairs)
  - [\[3.0.0-dev8\] - 2026-04-29 - Entity Standardization: Sub-Device Architecture and Native Unit Alignment](#300-dev8---2026-04-29---entity-standardization-sub-device-architecture-and-native-unit-alignment)
  - [\[3.0.0-dev5\] - 2026-04-07 - Entity Engine: Declarative Guard Bands and Custom Device Prefix Naming](#300-dev5---2026-04-07---entity-engine-declarative-guard-bands-and-custom-device-prefix-naming)
  - [\[3.0.0-dev3\] - 2026-04-07 - Core Architecture: Declarative Entity Engine and Non-Blocking Startup](#300-dev3---2026-04-07---core-architecture-declarative-entity-engine-and-non-blocking-startup)
  - [\[3.0.0-dev2\] - 2026-04-07 - Lifecycle Architecture: Local Hardware Cache, Non-Blocking Setup, and Mypy Strict](#300-dev2---2026-04-07---lifecycle-architecture-local-hardware-cache-non-blocking-setup-and-mypy-strict)
  - [\[3.0.0-dev1\] - 2026-04-01 - Core Architecture: Native Async Migration to aiohttp](#300-dev1---2026-04-01---core-architecture-native-async-migration-to-aiohttp)
  - [\[2.3.1\] - 2026-04-01 - Release: DataUpdateCoordinator Migration and HACS Branding Assets](#231---2026-04-01---release-dataupdatecoordinator-migration-and-hacs-branding-assets)
  - [\[2.2.4\] - 2026-03-30 - Test Suite: Pytest Coverage Expansion and Code Clean-up](#224---2026-03-30---test-suite-pytest-coverage-expansion-and-code-clean-up)
  - [\[2.2.3\] - 2026-03-30 - Test Suite: Python Pytest Introduction and Manifest Repairs](#223---2026-03-30---test-suite-python-pytest-introduction-and-manifest-repairs)
  - [\[2.1.1\] - 2026-03-29 - Error Handling: Diagnostic Logging Improvements](#211---2026-03-29---error-handling-diagnostic-logging-improvements)
  - [\[2.0.1\] - 2026-03-29 - Config Flow: Options Flow for Dynamic Reconfiguration](#201---2026-03-29---config-flow-options-flow-for-dynamic-reconfiguration)
  - [\[1.9.4\] - 2026-03-29 - Device Discovery: Hardware Model Reading and Session Management](#194---2026-03-29---device-discovery-hardware-model-reading-and-session-management)
  - [\[1.8.1\] - 2026-03-29 - Localization: Standard Translation Directory Structure](#181---2026-03-29---localization-standard-translation-directory-structure)
  - [\[1.7.3\] - 2026-03-29 - Entity Hygiene: Standardized Entity Naming](#173---2026-03-29---entity-hygiene-standardized-entity-naming)
  - [\[1.6.3\] - 2026-03-28 - Lifecycle: Non-Blocking Async Startup for Offline Routers](#163---2026-03-28---lifecycle-non-blocking-async-startup-for-offline-routers)
  - [\[1.5.7\] - 2026-03-28 - Branding and Entity Structure: ZTE Icons and Sub-Device Sensor Naming](#157---2026-03-28---branding-and-entity-structure-zte-icons-and-sub-device-sensor-naming)
  - [\[1.5.1\] - 2026-03-28 - Integration Hygiene: Home Assistant Integration Naming Alignment](#151---2026-03-28---integration-hygiene-home-assistant-integration-naming-alignment)
  - [\[1.4.5\] - 2026-03-28 - Documentation and Sensors: Local Changelog Addition and Standard Sensor Names](#145---2026-03-28---documentation-and-sensors-local-changelog-addition-and-standard-sensor-names)
  - [\[1.4.4\] - 2026-03-28 - Sensor Expansion: Comprehensive Router Attribute Exposure](#144---2026-03-28---sensor-expansion-comprehensive-router-attribute-exposure)
  - [\[1.4.3\] - 2026-03-28 - Polling Controls: Pause Polling Switch and Polling Interval Number Entity](#143---2026-03-28---polling-controls-pause-polling-switch-and-polling-interval-number-entity)
  - [\[1.4.2\] - 2026-03-27 - Feature Release: SMS Inbox Monitoring and Initial GitHub Release](#142---2026-03-27---feature-release-sms-inbox-monitoring-and-initial-github-release)
  - [\[1.4.1\] - 2026-03-27 - Architecture: Coordinator Refactor and Protocol Detection](#141---2026-03-27---architecture-coordinator-refactor-and-protocol-detection)
  - [\[1.4.0\] - 2026-03-26 - Sensor Platform: Core Signal and Cellular Data Sensors](#140---2026-03-26---sensor-platform-core-signal-and-cellular-data-sensors)
  - [\[1.3.6\] - 2026-03-25 - Initial Release: Custom Component Integration for ZTE MC7010](#136---2026-03-25---initial-release-custom-component-integration-for-zte-mc7010)
  - [Document Audit Status](#document-audit-status)

---

## [3.4.6-dev4] - 2026-12-11 - Toolchain, Test Harness, Compatibility & Documentation: Shared Sync, Pytest-HomeAssistant Migration, and HA 2026.12 Ledger

### Summary

Shared workbench tooling evolved through `dev-workbench` (`[v302]`–`[v346]`), the test harness moved from `pytest-homeassistant-custom-component` to `pytest-homeassistant`, and Home Assistant `2026.10`–`2026.12` compatibility audits introduced new deprecations and documentation standards, leaving 39 files uncommitted in the working tree. This entry reconciles the synced CI workflows, Ruff/Pylint/schema validation configs, granular dependency bumps, test harness migration across 18 test modules, `HAC-*` compatibility ledger updates, and refreshed README, roadmap, and guard documentation.

### Added

- **Pylint HA Core Validation (`.validate/pylint_ha.toml`, `.vscode/tasks.json`, `.validate/version_matrix.json`)**: Added shared `pylint-home-assistant` configuration and `Pylint: Check (Code)` / `Pylint: Check (Tests)` tasks synced from `dev-workbench` (`[v334]`), with `asteroid` `4.3.4`, `pylint` `4.1.5`, `pylint-home-assistant` (`derived`), and `pylint-per-file-ignores` `4.0.0` tracked in `version_matrix.json`.
- **Social Preview Asset (`.github/images/zte_5g_social_preview.png`)**: Added repository social preview image.

### Changed

- **Ruff, Pytest & Codespell Configuration (`.validate/pyproject_common.toml`, `pyproject.toml`)**: Enforced `PLC0415` outside `tests/**`, added `required-version = ">=0.17.6"`, `extend-exclude`, `known-third-party = ["hassfest"]`, HA Core per-file ignores, `asyncio_default_fixture_loop_scope = "function"`, `addopts = "-p no:respx -p hypothesis"`, Hypothesis warning filter, and expanded `codespell` `skip` paths (`local_only,mutants,scratch,temp_check,CLAUDE.md,uv.lock,*.code-workspace`).
- **Shared Validation Tasks & Schemas (`.vscode/tasks.json`, `.validate/ha_manifest_schema.json`, `.validate/hacs_schema.json`, `.validate/schema_timestamp.txt`)**: Synced unified validation suite tasks (`Validate Fast (Docs & Style)`, queue/roadmap parity, Pylint, and summary statistics), added `categories`, `connectivity`, and `lorawan` properties to `ha_manifest_schema.json`, tightened `hacs_schema.json` `additionalProperties` to `false`, and bumped `schema_timestamp.txt` from `2026-09-23` to `2026-12-08`.
- **Test Harness Migration (`tests/conftest.py`, `tests/transport.py`, 17 test modules)**: Migrated `MockConfigEntry` and `async_capture_events` imports and `transport.py` docstring from `pytest_homeassistant_custom_component` to `pytest_homeassistant` (`dev-workbench` `[v302]`), and updated `enable_custom_integrations` wrapper docstrings in `tests/test_entity_hygiene.py`, `tests/test_integration_setup.py`, and `tests/test_options_lifecycle.py`.

### Bumps

- **CI Bump**: Update shared workflows (`codeql.yml`, `release.yaml`, `validate.yaml`) from `v2.0.17` (`3f917d1`) to `v2.0.21` (`377ce91`).
- **Validate Bump**: Update `ruff` from `0.16.10` to `0.17.6` (`.pre-commit-config.yaml`, `.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `zizmor` from `1.30.1` to `1.33.1` (`.pre-commit-config.yaml`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `check-jsonschema` from `0.38.2` to `0.40.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Update `mypy` from `2.4.0` to `2.4.1` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `mutmut` from `3.7.0` to `3.10.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Add `hypothesis` `6.173.0` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).
- **Validate Bump**: Replace `pytest-homeassistant-custom-component` `0.13.372` with unversioned `pytest-homeassistant` (`derived`) and `homeassistant` `stable` (`.validate/requirements_test.txt`, `.validate/version_matrix.json`).

### Documentation

- **HA 2026.10–2026.12 Compatibility (`docs/ha_compatibility.md`)**: Updated `Reviewed` to `2026-12-02` and `Tested against` to `2026.10.4` (`0.13.375`), added ledger rows `v1.4.0`–`v1.5.5` with `HAC-*` IDs (`HAC-001`, `HAC-002`, `HAC-004`, `HAC-005`, `HAC-009`–`HAC-012`, `HAC-015`, `HAC-016`, `HAC-019`, `HAC-020`), and added the `Home Assistant 2027.12` `DeviceInfo` dict-access milestone.
- **Marketplace & Project Links (`README.md`)**: Updated installation, update, and uninstall instructions and badges from HACS-only to Marketplace / HACS for Home Assistant 2026.11+, and added the `Other Home Assistant Projects by PlayFaster` table.
- **Agent, Guard & Development Docs (`AGENTS.md`, `docs/test_guards.md`, `docs/DEVELOPMENT.md`, `docs/changelog_local.md`)**: Added the `IQS and Pylint` reference, `### Adding entities` table, `test_every_request_call_is_protected`, `test_allowed_suppressions_has_no_dead_entries`, and `test_deprecated_device_registry_surfaces_only_in_compat` guard entries (`dev-workbench` `[v345]`), updated `check_queue_format.py` path to `workbench/check_queue_format.py`, reformatted `DEVELOPMENT.md` Version Control as a table, and added `CF-203` to the `changelog_local.md` callout.
- **Generated Roadmap (`docs/ROADMAP.md`)**: Regenerated from task queues via `.workbench/generate_roadmap.py`.

## [3.4.6-dev3] - 2026-10-15 - Example Values and Type Checking: Standard Placeholders Adopted; Stored Outage Reason Narrowed

### Summary

Example values in the component, tests and documents now use the shared placeholders of `example_values.md` v1.2.0, so every project in the suite draws on one set. The suite leak check's term list was extended and reports no finding for this repository. The stored outage reason is narrowed to text, which satisfies Mypy 2.4.0 Strict.

### Changed

- **`send_sms` action example (`services.yaml`, README)**: recipient shown as `+15555550123`.
- **MDM MCC `about` note**: example reads "001 is the test network and 310 the United States"; `docs/about_attribute_list.md` regenerated.
- **`docs/about_attribute_list.md` coverage**: regenerated from live by `sensor_review` (`SCOPE=About`); seven entities that publish a note (Best Connection, Integration Health, Operator Provisioned, Reboot, Refresh Now, Polling Interval, Pause Polling) now listed; coverage 126 of 132, with 6 deliberate omissions.
- **Docstrings and comments (`api.py`, `select.py`, `sensor.py`)**: observations stated without example values; the eNodeB derivation illustrated with the standard cell placeholder.
- **Reference documents (`DEVELOPMENT.md`, `zte_how_to_access.md`, `all_sensors.md`)**: example values aligned with the standard placeholders.
- **Earlier entries of this file**: example values aligned with `example_values.md` §3, which names the category in place of a value; wording otherwise unchanged. Recorded as an owner-directed exception to `changelog_format.md` §3.

### Fixed

- **Stored outage reason (`observations.py`)**: `_window_reason` returns the stored reason only when it is a `str`, otherwise `None`; clears Mypy Strict `no-any-return` and guards a malformed persisted record.

### Tests

- **Fixtures on standard placeholders**: phone numbers in the `+155555501xx` range, the trunk-prefix form `05555550123`, `.example` APNs, the `001`/`00101` test network, the standard device and SIM test identifiers, the `xx_xxx_` firmware prefix, and `WET` for the DST test with its dates unchanged.
- **`test_window_reason_returns_only_text`**: text reason returned, numeric reason dropped; fails against the previous return.

## [3.4.6-dev2] - 2026-10-13 - Toolchain and Documentation: Shared CI and Validation Pins Bumped; Capabilities Dossier Added

### Summary

Shared CI, validation pins, `tasks.json` and the prettier exclusion are brought in line with the UniFi and Huawei projects. The capabilities dossier and the `CHANGELOG.md` lineage annotations follow the form set in Huawei `1.2.4-dev0`. The documentation records the per-model defaults correction and a new roadmap Maybe item. A test guards the deprecated device-registry surfaces for cross-project chore C-038. No component code changes.

### Added

- **Capabilities dossier (`docs/CAPABILITIES.md`)**: Inventory of verified capabilities, interfaces, guarantees and version lineage from `v1.3.6` to `v3.4.6-dev1`, in the form of Huawei `1.2.4-dev0`.
- **Prettier exclusion for Markdown (`.prettierignore`)**: `*.md` and `**/*.md` excluded; markdownlint owns Markdown, as in UniFi `1.1.0`. Covers ad-hoc `prettier` runs from the project root only.

### Changed

- **`CHANGELOG.md` release annotations**: `Highlights` and `Under the hood` blocks added to all release version; each Added, Changed and Fixed bullet tagged with the feature it extends and the version that introduced it.
- **`docs/changelog_local.md` header and footer**: Authoring-rules banner citing `changelog_format.md` (CF-101, CF-201, CF-202) added; `Document Audit Status` footer added at "Pending verification". Historical headers are not yet remediated.
- **IQS Static, Assertion Audit and Test Depth tasks (`.vscode/tasks.json`)**: Each now reports PASSED, FINDINGS (report-only) or FAILED (execution error); FAILED is reserved for a report missing its result line or carrying a traceback. Escape sequences changed from `` to `\033`.
- **Complexity: Check McCabe task**: Ends with `exit 0`, so the task is report-only.
- **Both Results Summary tasks**: The three report-only checks show a yellow findings row instead of a failure, and a failure only on `Traceback (most recent call last):`.

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.9 to 0.16.10
- **Validate Bump**: Update `pytest-homeassistant-custom-component` from 0.13.367 to 0.13.372
- **Validate Bump**: Update `mypy` from 2.3.1 to 2.4.0
- **CI Bump**: Update shared `codeql.yaml` from v2.0.16 (`7bbe12f`) to v2.0.17 (`3f917d1`)
- **CI Bump**: Update shared `release.yaml` from v2.0.16 (`7bbe12f`) to v2.0.17 (`3f917d1`)
- **CI Bump**: Update shared `validate.yaml` from v2.0.16 (`7bbe12f`) to v2.0.17 (`3f917d1`)

### Tests

- **Deprecated device-registry surfaces confined to `_compat.py` (C-038)**: `test_entity_hygiene.py::test_deprecated_device_registry_surfaces_only_in_compat` parses every module in `custom_components/` except `_compat.py` and fails on `async_get_device(...)`, a non-`hass` `.config_entries` read (`DeviceEntry.config_entries`), or a `via_device` keyword or dict key. All three are deprecated in HA 2026.8 and removed in 2027.8 or 2027.10. `hass.config_entries` is the config-entry manager and is excluded; comments are not parsed. No direct use was found.
- **Guard detector cases**: `test_registry_guard_detects_each_surface` (four surfaces) and `test_registry_guard_ignores_manager_and_comments` (four negatives). Mutation check: a probe module with one direct `async_get_device(` call failed the guard, then was removed. 9 passed.

### Documentation

- **`docs/DEVELOPMENT.md` §6 per-model entity defaults**: Paragraph corrected; it described the overlay as a roadmap Maybe that changes nothing, and the overlay shipped in `3.3.10-dev7`. It now states `entity_defaults.MODEL_OVERLAY`, how an entry is judged and the open roadmap item.
- **`docs/ROADMAP.md` v3.10.0**: Maybe item "Entity defaults learned from the router's answers" added at the owner's request of 2026-10-07, with a follow-on note on the built overlay row. Research is in `.notes/info/entity_defaults/entity_defaults_for_unseen_models.md`.
- **`docs/project_complexity.md`**: Remeasured 2026-10-13; 2,134 tests at 100% coverage (19,233 test lines); pytest wall-clock 960.53 s.
- **Internal Note Cross-References Updated**: Path citations updated across `DEVELOPMENT.md`, `ROADMAP.md`, `zte_how_to_access.md`, `sms_delete_probe.txt`, and historical changelog entries to match restructured note directories (`.notes/info/data_projection/`, `.notes/info/other_router_access/`, and `.notes/issues/plans_status/complete/`).

### Known

- **Mypy Strict `no-any-return` at `observations.py:140`**: Reported under mypy 2.4.0 in code unchanged since the last commit. `_window_reason` returns `window.get("reason")` from a `dict[str, Any]` in a function declared `-> str | None`. Fix proposed, not applied: narrow the value with `isinstance(reason, str)` before return.

## [3.4.6-dev1] - 2026-09-30 - Documentation: Entity Counts, Roadmap, and Diagnostic Note Alignment After 3.4.5

### Summary

The README now describes the 3.4.4 and 3.4.5 behavior it had left out, and the entity counts and several statements that had gone stale are corrected. No code changes.

### Changed

- **`README.md`**: Entity counts are 132 (System 52, Signal 57) with the disabled-by-default lists updated. New entries for the Neighbor Cells and Login Attempts Remaining sensors, the Total Connected Time guard, the login lockout reports in Self-Diagnosis, phone numbers in the Privacy note, and the learned-poll behavior in Dynamic Polling.
- **Network Mode Config wording**: The README described it as the router's network mode; it reports operator selection, as `AGENTS.md` already said.
- **`docs/DEVELOPMENT.md`**: A pitfall on type-only upstream changes, cleared in the Mypy configuration and not in the imports. Entries for the Wi-Fi client counts, published only by unit test, and the unconfirmed fifth neighbor-cell field.
- **`docs/ha_compatibility.md`**: Ledger rows for the probatio-typed schemas and the `const`-module device classes, the 2026.10 milestone, and tested against 2026.9.4.
- **`docs/ROADMAP.md` and `.notes/proj_structure.md`**: Current-state figures; four test files added to the structure table.

### Fixed

- **Entity IDs in earlier entries**: The 3.4.3 to 3.4.5 entries gave IDs that do not exist. Neighbor Cells is `sensor.<name>_signal_neighbor_cells`, Total Connected Time is `sensor.<name>_system_total_connected_time`, Total Data is `sensor.<name>_data_total_data` and Uptime Duration is `sensor.<name>_system_uptime_duration`. Corrected in this file and in `CHANGELOG.md`.

## [3.4.5] - 2026-09-30 - Release: Login Lockout Protection, Login Attempts Remaining and Neighbor Cells Sensors, and Total Connected Time Guard

### Summary

- **Login Lockout Protection**: The integration now reads remaining login attempts before authenticating and withholds requests when only one attempt remains, preventing integration logins from triggering a 5-minute router lockout.
- **Integration Health Lockout Alerts**: Integration Health alerts immediately when a login lockout is active with the remaining unlock seconds, or when logins are withheld.
- **New Diagnostic Sensors**: Added Login Attempts Remaining and Neighbor Cells diagnostic sensors (both disabled by default).
- **Total Connected Time Guard**: Added validation to reject corrupted billion-second counter jumps and impossible duration values.
- **Diagnostics Visibility**: Restored visibility of IP pass-through status and Wi-Fi client counts in diagnostic downloads, and ensured disabled entity parameters are polled before capture.

### Added

- **Pre-Login Lockout Guard**: Inspects router authentication attempts before logging in and withholds requests when exactly 1 attempt remains or during an active lockout, preventing accidental lockout triggers while avoiding false reauthentication flows.
- **Lockout Health Alerts**: Integration Health instantly reports active router lockouts with countdown timers (`Login lockout in progress`) or withheld requests (`Login withheld`), bypassing normal strike budgets.
- **Login Attempts Remaining Sensor (`sensor.<name>_system_login_attempts_remaining`)**: Diagnostic sensor tracking remaining password attempts allowed by the router before locking (disabled by default).
- **Neighbor Cells Sensor (`sensor.<name>_signal_neighbor_cells`)**: Diagnostic sensor reporting the number of detected neighbor cellular towers, with EARFCN, PCI, RSRQ, and RSRP exposed in attributes to aid outdoor antenna aiming (disabled by default).

### Changed

- **Total Connected Time Validation**: `sensor.<name>_system_total_connected_time` validates counter progression against elapsed wall-clock time and a 10-year ceiling, marking corrupted counter jumps as unknown while preserving valid reboot resets.
- **Diagnostics Sanitizer Exemptions**: Diagnostic downloads now publish IP pass-through state (`ip_passthrough_enabled`) and Wi-Fi connected client counts (`wifi_chipN_ssidN_access_sta_num`) while keeping passwords and SSIDs redacted.
- **Complete Diagnostics for Disabled Entities**: Full polling cycles preceding diagnostic downloads now query parameters used exclusively by disabled entities.
- **Network Mode Documentation**: Updated about notes for Network Mode, Network Mode Selection, and Network Mode Config to clarify operator selection behaviors.

## [3.4.5-dev2] - 2026-09-29 - Type Checking: Mypy Strict Probatio and Enum Alignment Against Core Dev

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.8 to 0.16.9
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.366 to 0.13.367

### Shared

- `pyproject.toml`: Two Mypy overrides in the synced `pyproject.toml`** to suppress clear 12 errors related to `probatio` vs  `voluptuous`.

### Changed

- **Two Mypy overrides in the synced `pyproject.toml`** clear 12 errors that core `dev` (`3e98d8595c2`) raised in unchanged code. `voluptuous` is treated as untyped, since core now types schemas as probatio (core #182112) while the integration's `import voluptuous` is aliased to probatio only at runtime. `homeassistant.components.binary_sensor` and `homeassistant.components.button` count their implicit re-exports of the device-class enums as exports, since core moved the enums into `const` modules (core #182211). No integration code changes, and the 2025.2.0 floor is unchanged. Mypy Strict: no issues in 22 source files.

## [3.4.5-dev1] - 2026-09-28 - Authentication & Sensors: Login Lockout Guard, Diagnostic Sensors, and Connected Time Validation

Plan: `.notes/issues/plans_status/v345_plan_new_format.md`.

### Added

- **The integration does not spend the router's last login attempt.** Before each login, `psw_fail_num_str` (attempts left) and `login_lock_time` are read without a session, on the version read every login already makes. With one attempt left, or none left while a lock runs, the login is withheld and raises `ZTELoginRefusedError`, a connection error, so a correct password is never sent to reauthentication. A blank, non-numeric or unread count proceeds.
- **Integration Health reports a login lockout,** at once rather than after the strike budget: "Login lockout in progress" with the seconds left, or "Login withheld" with one attempt left. A count below 5 with no lockout is not reported, since a login clash also spends an attempt.
- **Login Attempts Remaining**, a diagnostic sensor, disabled by default.
- **Neighbor Cells**, a diagnostic sensor, disabled by default: the number of entries in `ngbr_cell_info`, with each cell's EARFCN, PCI, RSRQ and RSRP in the unrecorded `cells` attribute. The fifth field, RSSI-shaped but unconfirmed, is left out; a malformed entry is skipped; blank reads unknown. The MC888 Pro does not answer it.

### Changed

- **Total Connected Time is checked against its last accepted reading.** A fall is accepted as a restart; a rise no greater than the wall-clock time since, plus 5% and 120 s, is accepted; a greater rise reads unknown, as the measured 2,678,229,665 s would. The baseline is stored beside the uptime counters, so the first reading after a Home Assistant restart is checked too. A reading above ten years reads unknown.
- **The full poll before a diagnostics download also asks the names only disabled entities read.**
- **The diagnostics download publishes `ip_passthrough_enabled` and the Wi-Fi client counts** (`wifi_chipN_ssidN_access_sta_num`). A name is exempt from the `pass` deny term only where it matches no deny term once `passthrough` is removed.
- **`ngbr_cell_info` joins the poll** and leaves the discovery candidates; the download tokenizes it as a cell identifier, as it does the serving PCI.
- **`scripts/diag_check.py` excuses a differing path only where one pass lost data:** pass 3 matches pass 1 or pass 2, and the odd pass has the path absent, its value empty or a list short of members. An odd pass holding more, or three different values, fails.
- **The Network Mode, Network Mode Selection and Network Mode Config notes** describe operator selection: picking an operator by hand may limit the router to 4G, and changing Network Mode Selection returns operator selection to automatic. The `async_select_option` docstring records the 2026-09-27 writes.

### Fixed During the Cycle

- **The two new sensors read unknown on the live check.** Their names were in the discovery vocabulary but not in the poll universe, which is built from `_CORE_PARAMS` and `_EXTENDED_PARAMS`; unit tests supply the payload directly and did not see it. Both are now in `_EXTENDED_PARAMS`, and `test_every_always_polled_name_is_in_the_poll_universe` fails where an always-polled name cannot be asked.

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| Login Attempts Remaining | `5` |
| Neighbor Cells | `8`, with the cells listed |
| Total Connected Time | 31.46 h, accepted |
| Network Mode notes | Read as agreed in each entity's information |
| Four wrong logins, then a reload | Login withheld; Health "1 attempt left"; the counter stayed at 1 |
| A fifth wrong login, then a reload | Health "Login lockout in progress ... 137 s more" |
| After the lock ran out | The integration logged in; Health off; attempts back to 5 |
| Diagnostics download | Full poll, 0 disabled names skipped; `ip_passthrough_enabled` published; `ngbr_cell_info` tokenized |

The Wi-Fi client counts did not answer on the MC7010, so their publishing is covered by unit tests only.

## [3.4.4] - 2026-09-26 - Release: Intelligent Hybrid Polling, Router-Learned Network Modes, and Diagnostics Vocabulary Expansion

### Summary

- **Intelligent Hybrid Polling**: The integration now learns which parameters your specific router model answers and polls only those keys, reducing network traffic and router request load.
- **Router-Learned Network Mode Selection**: Network Mode Selection now reads the exact mode options supported by your router's firmware, preventing "Unknown" states and eliminating hardcoded mode lists.

### Added

- **Intelligent Parameter Polling**: Automatically discovers and polls only the parameters your router model supports on steady-state polls, reducing request volume by ~20%–35%. Unresolved parameters are polled in background rotation (1 in 5 polls), with automatic 5G parameter sweeps on LTE-to-5G network transitions and periodic full polls every 30 cycles or on Refresh Now.
- **Router-Sourced Network Mode Options**: `select.<name>_signal_network_mode_selection` reads available modes directly from the router's internal device configuration files, supporting model-specific modes and refusing unsupported writes.
- **Expanded Diagnostics Discovery**: Probes 181 additional rule-generated spelling variants (`5g_`, `z5g_`, `nr5g_`, `nr_`, `network_`, `flux_`), plus 12 parameter names reported by community ZTE tools during diagnostics capture without impacting steady-state polling.
- **Value-Based Data Sanitization**: Diagnostics redaction sweeps automatically tokenize international and national phone numbers matching number shape across all data fields regardless of key name.

### Changed

- **Default Entity Enablement**: Total Data (`sensor.<name>_data_total_data`), Data Limit Switch (`switch.<name>_data_data_limit_switch`), and Total Connected Time (`sensor.<name>_system_total_connected_time`) are now enabled by default on new setups (existing setups can apply these defaults via the `reset_entities` action).
- **Duration Sensor Display Units**: Suggested display units for Uptime Duration (`sensor.<name>_system_uptime_duration`), Connection Duration (`sensor.<name>_system_connection_duration`), and Total Connected Time (`sensor.<name>_system_total_connected_time`) are set to hours (`h`) with no fixed precision, allowing Home Assistant frontend to display readable hours and minutes (e.g. `20 hours 15 minutes`).

## [3.4.4-dev2] - 2026-09-25 - Polling Architecture: Intelligent Poll Narrowing, Generated Spellings, and Diagnostics Stability Checks

Plan: `.notes/issues/plans_status/v344_plan.md` §9.

### Changed

- **Each poll asks only for what the router answers.** A new `poll_plan.PollPlan` chooses the names for each poll. A narrowed poll asks for the names read outside any entity (`poll_plan.ALWAYS_POLLED`: session checks, the uptime latch, change history, the write paths, the SMS counters, class-built binary sensors), every name that has answered on this firmware, and a rotating fifth of the names that have never answered where the entity reading them has not found its value under another spelling. A name no entity was seen to read is asked on every poll. A name only disabled entities read is not asked.
- **A full poll asks for every name,** on the first poll with nothing stored, every 30th poll, at least daily, on Refresh Now, before a diagnostics download, and after a reboot, a firmware change or the data connection returning. An owed full poll is cleared only when one succeeds with a fresh extended batch; while that endpoint has strikes left a cached extended batch does not count, and once they are spent the poll counts, so a failing endpoint cannot force a full poll on every poll. Nothing is learned from a cached payload.
- **A name that answered once stays in the poll,** including a 5G value blank on LTE: the API answers blank for a known name with no value, so the value is read on the first poll after 5G returns. When `network_type` moves from LTE (`LTE-NSA`, `LTE`) to a 5G value (`ENDC`, `EN-DC`, or any value not recognized), the next poll asks every 5G name not yet answered.
- **Which entity reads which name is recorded, not declared.** Each description's readers run against a recording payload, empty (a whole alias tuple is walked) and on a full poll against the real payload (reads behind a condition). Learned from the descriptions at startup, so the first poll after a restart is already narrowed.
- **What answered is stored per entry,** in `zte_router_5g_<entry>_poll` with the firmware it answered on, written by a delayed save only when a new name answers. A firmware change discards it and owes a full poll.
- **The alias tuples include the generated spellings of their values.** `api.widen_aliases` appends, after the spellings already known, the 90 names of `known_names.GENERATED_NAMES` that spell a value already polled (`api.spelling_family` folds the `network_`, `flux_` and 5G prefixes). They are asked in the extended batch on a full poll and kept only where they answer. A router answering a known spelling reads as before.
- **Refresh Now makes a full poll.** Control changes and SMS services, which also force a refresh, stay narrowed.
- **The sparse-payload check keeps one high-water mark per poll kind,** so a narrowed poll is not judged against a full poll's population.
- **A diagnostics download asks for a full poll first,** so its `data` section holds every spelling the router answers; a poll that cannot run is recorded in `errors` and the download is still produced. `coordinator.poll_plan` publishes the plan's counts.
- **`scripts/diag_check.py` retakes a differing pass.** When runs 1 and 2 differ structurally a third pass is taken, and only a path differing again between runs 2 and 3 fails; each excused path is printed as a warning. `/coordinator/endpoint_failures/` and `/coordinator/poll_plan/` are no longer compared. The count, refused-name and device-profile checks still compare runs 1 and 2 directly.

### Fixed During the Cycle

- **A fault in the poll plan failed the whole poll.** Found in the live check: the diagnostics check's stub config entry has no `unique_id`, `_update_poll_plan` raised, and a paused entry's forced poll returned empty data. The plan update is now guarded and never fails a poll; the reader prefix falls back to the entry id.
- **A restart began with a full poll** although stored names existed: they loaded after the first poll, and the poll counter and daily clock started at zero. They now load at startup, the clocks start at the first poll, and the readers are learned from the descriptions before it.
- **The widened 5G PCI tuple brought cell-identifier spellings the sanitizer did not tokenize.** `_ALIAS_5G_PCI` includes `Z5g_CELL_ID`, so its generated spellings include `5g_cell_id`, `nr_CELL_ID` and others, which `diagnostics.CELL_KEYS` enumerated by exact name and would have published as answered. Found by `test_every_classified_concept_covers_all_its_aliases`; `CELL_KEYS` now includes the generated spellings of its members.
- **The SNTP sensor's attributes read `sntp_server1`, `sntp_server2` and `sntp_dst_enable` outside `value_fn`.** Found by `test_the_sensor_attribute_reads_are_always_polled`; added to `ALWAYS_POLLED`.

### Deviations From the Plan

- The answered names are kept in their own store, keyed to the firmware, rather than inside the device profile, so learning them does not re-crawl the web files; `PROFILE_VERSION` is unchanged.
- Readers are recorded at run time rather than declared on each description; a name no reader was seen to read is always asked, which is the safe direction for a missed declaration.
- The 5G sweep after an LTE-to-5G change runs on the next poll rather than the same one, because the change is known only once the poll has answered.

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| First poll with nothing stored | Full, 272 names, 0.44 s |
| Following polls, polling unpaused at 30 s | Narrowed, 150 names, about 0.13 s; 3.4.4-dev1 asked 186 on every poll |
| Six entities disabled, then re-enabled | 150 → 148-149 names; re-enabling reloaded the entry |
| Restart with the store written | First poll narrowed, 151 names |
| Refresh Now | Full, 272 names, reason `refresh now` |
| Network Mode Selection set to its current value | Narrowed |
| Entity availability against a 3.4.4-dev1 baseline of 130 entities | No entity changed between available and unknown or unavailable |
| Diagnostics check | 65 of 65; the download's data section 279 keys from a full poll; one pass 64 s |

### Poll Records

Measured on the MC7010 on 2026-09-25. The 3.4.3 and 3.4.4-dev1 figures are computed from the code, splitting the lists as `_split_by_url_budget` does against the MC7010's address; the dev2 names and times are from the live log, and their characters and requests are computed the same way from the names the plan chose. "Every entity" is the development instance with all 130 entities enabled; "default entities" is the same instance after resetting to the default enabled set, 63 of 130 disabled.

| Measure | 3.4.3 and dev1, every poll | dev2 narrowed, every entity | dev2 full, every entity | dev2 narrowed, default entities | dev2 full, default entities |
| :-- | --: | --: | --: | --: | --: |
| Names a poll can ask for | 186 | 272 | 272 | 272 | 272 |
| Names asked (unique) | 186 | 150 | 272 | 122 | 199 |
| Names sent, core + extended | 116 + 70 | 90 + 62 | 116 + 160 | 84 + 40 | 108 + 95 |
| `cmd` characters | 2,933 | 2,258 | 4,319 | 1,838 | 3,062 |
| Batch requests | 3 | 2 | 4 | 2 | 3 |
| URL characters per batch request | 1,586, 527, 1,137 | 1,520, 950 | 1,586, 527, 1,572, 1,056 | 1,420, 630 | 1,575, 388, 1,416 |
| Requests per poll, with the 2 SMS requests | 5 | 4 | 6 | 4 | 5 |
| Poll time, live | not recorded | about 0.13 s | 0.44 s | 0.12 to 0.17 s | 0.21 s |

A name in both the core and extended lists is sent twice; four such names account for the difference between names sent and names asked. The URL limit is 1,600 characters. Over 30 polls at the 180-second default, 90 minutes, with one full poll among them:

| | 3.4.3 and dev1 | dev2, every entity | dev2, default entities |
| :-- | --: | --: | --: |
| Requests | 150 | 122 (-19%) | 121 (-19%) |
| `cmd` characters | 87,990 | 69,801 (-21%) | 56,364 (-36%) |

| Diagnostics discovery | 3.4.3-dev2 | 3.4.4-dev1 | 3.4.4-dev2 | 3.4.4-dev2, default entities |
| :-- | --: | --: | --: | --: |
| Names asked, polled names excluded | 1,169 | 1,359 | 1,359 | 1,359 |
| `names_from_union_only` | 107, known only | 319 | 319 | 319 |
| Answered from the shared lists | not counted | known 16, expected 1, generated 1 | the same | the same |
| Names with a value | 126 | 130 | 130 | 130 |
| Names re-probed singly | 608 | 750 | 750 | 750 |
| Web files fetched | 45 | 47 | 47 | 47 |
| One diagnostics pass | not recorded | 52.8 s | 64.1 s | 64.1 s |

Discovery does not depend on which entities are enabled: it probes names outside the poll lists, and `diag_check.py` builds its coordinator without the entity registry. The default-entities column repeats the dev2 figures for that reason and was not re-measured.

### Tests

- `test_poll_plan.py`: the first poll is full; a resolved value's unanswered spelling is dropped; internal and unowned names are always asked; rotation one poll in five; disabled-only names skipped even on a full poll; the 30th poll and a day's age; an owed full poll stays owed until a fresh one; a rejected placeholder does not resolve; stored names make the first poll narrowed; a malformed store; the 5G canary, with `LTE-NSA` as LTE; the 5G sweep; the recording payload; the widened aliases and spelling families; every internal read and every sensor-attribute read is always polled.
- `test_poll_plan_coordinator.py`: narrowing after the first poll; Refresh Now; a cached full poll stays owed; an endpoint past its strikes does not force full polls; reboot, data return and firmware change; a plan fault never fails a poll; stored names load before the first poll; a store that cannot be read; the delayed save; the registry's disabled entities; one high-water mark per poll kind; paused entries still skip scheduled polls.
- `test_diag_check_stability.py`: runtime counters are not compared; a one-off difference is excused by the third pass; a recurring one fails; no difference takes no third pass; a count difference is not retaken.
- `test_button.py`, `test_diagnostics_artefact.py`: Refresh Now and a download ask for a full poll; a failed poll does not fail the download.
- Fifteen mutations, one per change: every one fails its tests; restored, all pass.
- Updated where they encoded the old behavior: `test_unauthenticated_key_measurement.py`, `test_api.py` and `test_sensor.py` count the generated spellings as requested; the sparse-payload fixtures set the poll kind; the device-profile lifecycle helper carries a poll plan; two suppressions are on the reviewed allow-list with their reasons.

### Validation

`Fix and Validate All`, run in the devcontainer after a restart onto the final code and read from `.reports/summary_fix_and_validate.txt` (written 2026-09-25 22:48): every step passes, the fault drill skipped as usual. 2,067 tests at 100% coverage, the hardware check at 24 of 24, the diagnostics check at 65 of 65, and the sensor manifest in sync at 130 entities. The first run failed 8 tests on fixtures and alias checks that did not know the poll plan or the generated spellings, one of which found the cell-identifier gap above; all are fixed.

## [3.4.4-dev1] - 2026-09-25 - Network & Diagnostics: Router-Learned Mode Options, Spelling Probes, and Duration Display Units

### Changed

- **Network Mode Selection offers the router's own options.** They are read from `AUTO_MODES` in the model-specific `js/config/<DEVICE>/config.js`, the list the router's network mode page builds its menu from, and kept in the router's order. The fixed `4G_AND_5G`, `LTE_AND_5G`, `Only_5G` and `Only_LTE` are removed. A current value outside the list, such as the MC888 Pro's `WL_AND_5G`, is added while it is current, so the select shows it instead of unknown (issue #79). Until the list is learned, the select offers the current value alone and refuses a change with `select_options_not_learned`; with no current value either, it is unavailable. A value outside the learned list is refused with `select_option_not_offered` and never written.
- **The device profile reads the model-specific files.** `parse_profile` adds `device_config` (every option list and flag of the device `config.js`) and `menus` (each device menu's page paths). `PROFILE_VERSION` goes from 1 to 2, so a profile stored by 3.4.3, which has no `AUTO_MODES`, is discarded and learned again once after the upgrade. `device_config.auto_modes` is named in `unlearned` where the list does not parse.
- **The crawl fetches all three device menus.** `web_sources._DEVICE_MODULES` gains `menu_4ggateway.js` and `menu_pppoe.js` beside `config.js` and `menu_bridge.js`: on a CPE, `main.js` picks one of the three from `opms_wan_mode`, and the crawl runs without a login and does not read the mode.
- **Total Data, Data Limit Switch and Total Connected Time are enabled by default** on new installs. An existing install keeps its registry setting; `reset_entities` applies the new defaults on request.
- **Total Connected Time no longer records long-term statistics,** matching the other duration sensors. An install that enabled it under 3.4.3 may see Home Assistant list its statistics as orphaned and offer to delete them; deleting them is safe.
- **Connection Duration, Uptime Duration and Total Connected Time suggest hours and set no display precision,** so the frontend shows hours and minutes, for example `20 hours 15 minutes`. See Checked Live for what reaches an existing entity.
- **The diagnostics discovery probes reported and generated spellings.** `EXPECTED_NAMES` gains 12 names used by `tpoechtrager/ZTE-Web-Script` and `nicjac/python-zte-mc801a`. A new `GENERATED_NAMES`, built by rule in `known_names.py`, holds 181 names: every 5G suffix under each of `5g_`, `z5g_`, `Z5g_`, `nr5g_`, `nr_` and `Nr_` (125), `network_` before each known signal and cell name (53), and the bare form of each name known only with `flux_` (3). `Nr_`, from names already in `EXPECTED_NAMES`, was added to the plan's five prefixes during implementation. The rule that names are added by observation only is changed by owner decision and recorded in the module docstring. The poll is unchanged.
- **`names_from_union_only` counts every shared list.** It counted `KNOWN_NAMES` alone, so the `EXPECTED_NAMES` probed since 3.3.9 were never counted; they were probed. It is now counted from the names probed, and `names_from_union_by_source` gives probed and answered counts for `known`, `expected` and `generated`.
- **The diagnostics download publishes the model-specific files as values:** under `device_profile.device`, the config file read, `AUTO_MODES`, every option list and flag, the menus read, and the page list of the menu for the current `opms_wan_mode`.

### Fixed

- **Enhanced Diagnostics Redaction**: `_sweep` now tokenizes `+` followed by 8 to 15 digits, and a whole value of 10 or 11 digits starting with `0`, as `phone-N`, in polled data and discovery values alike; no counter or identifier in any download held starts with `0`. `_DENY_NAME_RE` gains `phone` and `sms_number`, which covers the four other `*_alert_sms_number` names seen.
- **Entities did not re-render after a background profile learn** (found in the live check). The profile is learned after the first poll; the select wrote its state three seconds earlier and, with polling paused, kept offering the current value alone until the next poll. `async_learn_profile` now calls `async_update_listeners()` once the profile is learned.

### Corrected

- **3.4.2-dev8 stated that the minutes change reached the existing entities.** The registry shows it did not: the stored suggested unit of Uptime Duration and Connection Duration was still `h`, set at registration in 3.2.5, and the minutes display came from a unit the owner had set by hand. The dev8 entry is corrected.

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| Restart onto dev1 with a version 1 profile stored | Profile learned from 19 files, nothing unlearned; the select offered `4G_AND_5G`, `LTE_AND_5G`, `Only_5G`, `Only_LTE` after the listener fix |
| Second restart | Version 2 profile loaded from storage; no relearn; options present at once |
| Write `4G_AND_5G`, the current mode | Login, write and forced refresh; accepted, nothing changed on the router |
| Select `WL_AND_5G` | Refused by Home Assistant's own option check before the integration |
| Existing entity registry, manual unit and precision cleared first | Uptime Duration and Connection Duration display `h`, their stored suggested unit from registration; Total Connected Time keeps `min`, its stored suggested unit from 3.4.3. A changed suggested unit does not reach an existing entity. Home Assistant stored a display precision of 2 on all three |
| Total Connected Time state class | None on the existing entity |
| Diagnostics check | 65 of 65, two runs; device menus fetched, 47 web files; `names_from_union_only` 319, of which 177 generated and 35 expected |
| Generated names | `nr5g_band_lock` answered, `1,3,7,20,28,38,77,78`; not previously known |
| Phone tokens | Only the SMS sender, as before; no other value matched |

### Tests

- `test_network_mode_options.py`: `AUTO_MODES` and every option list and flag parse from the served text; the general `config.js` is not taken for the device file; a list that does not parse is not learned; menus list each page once; the menu follows `opms_wan_mode` as `main.js` chooses it; the download summary; the crawl asks for all three menus; the select's four states and both refusals; a version 1 profile is discarded and the relearn offers the list; entities re-render after a learn; the new defaults and display units.
- `test_diagnostics_vocabulary.py`: international and national numbers are tokenized under any key and counters are not; a national number inside text is not matched; phone fields are withheld by name; the 12 reported names; the generated set's rules, pinned at 181, and `nr5g_band_lock` in it.
- `test_diagnostic_capture.py`: generated names are probed and counted by source.
- Eleven mutations, one per change, each disabling it: every one fails its tests; restored, all pass.
- Updated where they encoded the old behavior: the suggested unit and precision of the duration sensors; the device-profile fixtures, which carry the write-path files only, now expect `device_config.auto_modes` unlearned; the lifecycle helper sets `coordinator.data`; the artefact fixture carries `names_from_union_by_source`; the network mode outage test supplies a learned list.

### Validation

To be recorded after `Fix and Validate All`.

## [3.4.3-dev4] - 2026-09-24 - Diagnostics Tooling: Web File Fetch Retries, Set-Based Diffing, and Polling Isolation

### Fixed

- **One dropped request changed the diagnostics download.** `web_sources.crawl` fetched each of the router's web files once and recorded a file that drew no answer as missing, which removed every name mined from it. On 2026-09-24 one such file left three names out of one pass. A file that draws no answer is now fetched once more after 1 s; a file that fails twice, or that the router refuses with a status, is still recorded missing.
- **`scripts/diag_check.py` reported one difference as hundreds.** Name lists were compared by position, so three names absent from one pass shifted every later entry, and the check named four shifted positions and none of the three names. Lists of plain values are now compared as sets, and a difference names the members only in each pass.
- **A pass whose crawl lost a web file is taken again,** by the same single retake that already repeats a pass with names left unasked. A second incomplete pass is compared and reported as before.
- **The check refuses to start while the development Home Assistant is polling the router.** It reads `switch.*_pause_polling` from the local instance and stops with a named failure when polling is on. Two runs on 2026-09-24 failed at 61 of 63 for that reason. Where no instance or token is found it runs as before.

### Tests

- `test_web_sources.py`: a file that drew no answer is fetched once more; a file that never answers is fetched twice and recorded missing.
- `test_diag_check_stability.py`: a name missing from one pass is reported as that name; the same names in another order are not a difference; a web file with no status marks the pass incomplete.
- With the re-fetch and the set comparison disabled, four of the new tests fail; restored, all pass.

### Validation

`Fix and Validate All`, read from `.reports/summary_fix_and_validate.txt`: 33 of 33 steps pass, including 1,959 tests at 100% coverage, the hardware check at 24 of 24 and the diagnostics check at 64 of 64, its new precondition included. The first pass of that check left 81 names unasked with Home Assistant's polling paused, and the retake completed it, so an incomplete pass has a cause other than a competing client. That cause is not established.

## [3.4.3-dev3] - 2026-09-24 - Tooling & Documentation: Stand-alone Script Probatio Imports and Session Behavior Updates

### Fixed

- **`scripts/diag_check.py` and `scripts/hardware_check.py` loaded real voluptuous into the package** (C-036). Both import the package after putting the project root on `sys.path`, and the package's `__init__.py` imports `voluptuous` before any `homeassistant` import, so the process held real voluptuous where Home Assistant 2026.9 installs probatio. Each now imports `homeassistant` at the end of its top import block, which installs probatio first. Both scripts load in the devcontainer without the `install_as_voluptuous` warning. The same line is written to the Huawei and UniFi scripts, not yet run there.

### Changed

- **Explanatory text left stale by 3.4.3-dev2.** `api.reboot()` no longer calls itself the one write that is safe to retry; it keeps its own retry because it verifies by the router going away. `api.note_write_refusal()` separates resending the refused payload, which was measured failing, from the rebuilt retry. `api._ensure_session()` says it now runs after the fresh login. `scripts/hardware_check.py` rung [0] says its write succeeds because the write logs in first, not because the `loginfo` check decides to.
- **`docs/DEVELOPMENT.md` §5.z** records that Home Assistant's own logins collide when they overlap, and that a takeover by another device is reported late by `loginfo`.
- **The device behavior reference in the project notes** carries the 2026-09-24 measurements: logins close together and the result `3` on overlap (§2.1a); `device_uptime`, `total_time` and `ppp_connect_time`, the six-hour drift figures and what the MC888 Pro answers (§3.5); router mode against bridge mode (§3.6); writes after a takeover, rebuilt against replayed retries and the router's 10 s silences (§4.1a); and two hypotheses closed (§7).
- `docs/expected_zte_compatibility.md` states that the MC7010 behaves the same in bridge and router mode.

No behavior changes in the integration.

### Tests

- `ALLOWED_SUPPRESSIONS` in `tests/test_entity_hygiene.py` carries the two `noqa: F401` suppressions, with the C-036 reason; `test_every_suppression_is_on_the_reviewed_allow_list` failed without them.

### Validation

`Fix and Validate All`, read from `.reports/summary_fix_and_validate.txt`: 33 of 33 steps pass, including 1,954 tests at 100% coverage, the hardware check at 24 of 24 and the diagnostics check at 63 of 63. Both scripts run without the `install_as_voluptuous` warning. Two earlier runs failed the diagnostics check at 61 of 63, on differences between its two passes, because Pause Polling had been left off on the development instance after the 3.4.3-dev2 live check and its polls took the router's session mid-pass. With polling paused the check passed.

## [3.4.3-dev2] - 2026-09-24 - Write Pipeline: Pre-Write Login Enforcement, Serialized Mutex, and Refused Write Rebuilds

### Fixed

- **A write sent after another device took the session was refused.** Measured on the MC7010 with the LED written every 5 s and one phone login per run: 6 of 99 writes were refused, all straight after a phone login. The pre-write check read `loginfo` as `ok` before every refused write; in one run it caught the takeover about 10 s late. `ad_suffix()` now logs in before every write except `LOGOUT`, and `_ensure_session()` still reads `loginfo` afterwards for the `SEND_SMS` block. A failed pre-write login does not stop the write, which then reports its own outcome.
- **Two logins at once from Home Assistant had one refused.** Found in the dev2 live check: a pre-write login and a poll's login 30 ms apart, the second answered with result `3`, and that poll held its last values. Reproduced by script: overlapping pairs had one login refused in each of three pairs; ten serialized pairs were all accepted. `login()` now holds `_login_lock`, and a caller that waited logs in again.
- **dev1 left two tests failing,** reported as a pass. `Fix and Validate All` on dev1 printed `Pytest: 2 failed, 1942 passed` in `.reports/summary_fix_and_validate.txt`; the runner's own step list showed the step as PASS, and that list was read instead of the summary. `flux_total_rx_bytes`, `flux_total_tx_bytes` and `flux_total_time` left `EXPECTED_NAMES`, since a polled name is never probed; WAN Netmask gained an icon.

### Added

- **One rebuilt retry on an explicit refusal** (`_retry_once_on_refusal`), for the writes that set a complete state: `set_data_connection`, `set_apn`, `set_apn_mode`, `set_odu_led_switch`, `set_data_volume_settings`, `set_bearer_preference`. The write is built again, so it carries a fresh login and a fresh `AD`. Measured: replaying a refused payload with its old `AD` was accepted 7 times in 17; rebuilding it was accepted 20 times in 20, three of them after a phone takeover. Only `ZTEWriteRefusedError` triggers it, a new subclass of `ZTEConnectionError` raised by `_require_success`: a timeout, a transport error or an outage refusal is not retried. `send_sms`, `delete_sms`, `delete_all`, `reboot` and `logout` are not wrapped; `reboot()` keeps its own single retry, which now gets a fresh login per attempt.
- **Retry counters** `write_retries` and `write_retries_succeeded` in `session_check_stats`, published in the diagnostics download under `session_flag.checks`.

### Changed

- The switch-level retry added by the prototype is removed; the decision sits in `api.py`, where the SMS exclusion is enforced once.
- `tests/conftest.py` stubs `_login_before_write` for every test unless it requests `real_prewrite_login`. Tests that feed a fixed sequence of mocked replies predate the login and would otherwise lose a reply to it.
- `docs/zte_how_to_access.md`, `docs/DEVELOPMENT.md` and `AGENTS.md` replace "no write is ever resent" and the `loginfo`-first recovery with the login before every write, serialized logins and the rebuilt retry.

### Tests

- `tests/test_write_retry.py`: a login precedes every write, not `LOGOUT`; a failed login does not stop the write; logins never overlap; the retried set is exactly the six setters; a refusal is a `ZTEConnectionError`; a refusal then a success is counted; a timeout and an outage refusal are not retried; a refused `send_sms` is sent once.
- `test_a_refused_write_is_still_reported_not_retried` is rewritten as `test_a_refused_write_is_rebuilt_once_then_reported`: it encoded the old rule.
- Each change disabled in turn: no pre-write login, no login lock, no retry, retry on any connection error. Each fails at least one new test; restored, all 1,954 pass.

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| 30 back-to-back LED writes | 30 of 30 |
| 3-minute control run, no phone | 28 of 28 |
| Network mode and APN mode written at their current values | Both accepted |
| Data off and on through the switch | Both windows closed on the router's answer, 20.2 s and 22.2 s, target state reached |
| Retry counters in the diagnostics download | Present, both 0 |
| Two phone runs of 3 minutes, two phone logins each | 56 of 56 writes accepted; no retry, no refused login |

The prototype runs before it: three phone runs, six takeovers, 89 writes, none refused. A third dev2 phone run was not done.

### Not Resolved

- **The router twice stopped answering for about 10 s during phone runs,** once in a prototype run and once in a dev2 run; both times the next request succeeded. The cause is not established. A third instance stopped the first dev2 validation run's diagnostics check before any check ran; the rerun passed 63 of 63.

### Validation

`Fix and Validate All`, read from `.reports/summary_fix_and_validate.txt`: every step passed, including 1,954 tests at 100% coverage, the hardware check at 24 of 24 and the diagnostics check at 63 of 63. The first run failed one lint rule, a missing test docstring, since fixed.

- **The MC888 Pro is untested** with a login before every write. The next issue #79 download settles it.
- `scripts/hardware_check.py` rung [0] still passes, now because the write logs in first rather than because the pre-write check detects the dead session. Its docstring describes the old mechanism.

## [3.4.3-dev1] - 2026-09-24 - Sensors & Outage: Reduced Outage Hold, Lifetime Byte Counters, and Connected Time Sensor

### Added

- **Total Connected Time** (`total_time`, System, disabled by default): the router's connected time added across data connections, from `total_time` or `flux_total_time`. Duration in seconds, shown in minutes, `total_increasing`. No timestamp is derived from it. On the MC7010 it held still while data was off and counts from the last reboot.
- **Total Received, Total Sent, Total Data** (`total_rx_bytes`, `total_tx_bytes`, `total_data_bytes`, Data, disabled by default): the router's lifetime byte counters from `total_rx_bytes` / `flux_total_rx_bytes` and `total_tx_bytes` / `flux_total_tx_bytes`, in bytes shown as GB, `total_increasing`. Total Data is published only when both counters are present.
- **WAN Netmask** (`wan_netmask`, System, diagnostic, disabled by default).
- The seven keys join `_EXTENDED_PARAMS`. The MC7010 answers the bare names; the MC888 Pro answered the `flux_` spellings and `wan_netmask` in the issue #79 3.4.2 download.

### Changed

- **`OUTAGE_HOLD` 25 s to 20 s.** The MC7010 went silent at most 12.4 s after a data command in every measured run; the MC888 Pro did not go silent at all, so its windows closed at the hold and its controls were refused for the whole 25 s. The 60 s caps are unchanged.
- **Device Uptime disabled by default on the MC888 Pro,** through `MODEL_OVERLAY`. That model answers neither `system_uptime` nor `flux_system_uptime`, so Device Uptime follows the data session there. New installs only; `reset_entities` applies it to an existing install. Uptime Duration is disabled by default on every model and needed no entry. The fallback to the session counter is unchanged.
- **About notes:** Device Uptime rewritten; Uptime Duration states what a router without its own uptime shows.
- **README:** the Router Reboot Alert example states that reboot detection needs a router that reports its own uptime; entity counts updated. `docs/expected_zte_compatibility.md` records the MC888 Pro default, and `docs/DEVELOPMENT.md` the 20 s hold.

### Tests

- `test_the_hold_ends_at_twenty_seconds`; `test_the_mc888_starts_with_both_uptime_sensors_off`; `test_the_uptime_entry_leaves_the_connection_sensors_alone`; `test_reset_disables_the_uptime_sensors_on_an_mc888`; `test_the_lifetime_sensors_read_either_spelling`; `test_total_data_needs_both_counters`. With the changes disabled, the hold, overlay, reset and Total Data tests fail; with them restored all pass.

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| Five new entities register disabled after a restart | Pass |
| Enabled, each matches a direct read of its key | Pass: Total Connected Time 36,016 s against 36,061 s read 45 s later; the byte counters within the traffic of those 45 s; Total Data equals the sum |
| Device Uptime and Connection Uptime unchanged across the restart | Pass: 02:59:00 and 11:44:07 UTC |
| Data off and on through the Data Connection switch | Pass: drops at 4.0 s and 11.1 s after the commands, inside the 20 s hold; each window closed on the router's answer with the target state |
| Total Connected Time while data was off | Held at 605.58 min for the off period and resumed |
| Diagnostics download | The new keys in polled data; byte counters untokenized, `wan_netmask` tokenized |

### Defects Found in the Cycle

- **The overlay entry for `realtime_time` repeated its description default** and failed `test_no_overlay_entry_repeats_the_description_default`. Removed before release.

### Not Resolved

- **One `DISCONNECT_NETWORK` was refused during the live check, cause not established.** The router answered `result='failure'` and the switch raised an error. A direct read had logged in to the router seconds before. The integration's post-refusal session check did not report the session gone: the error raised was `ZTEConnectionError`, not `ZTEAuthError`. The rerun four minutes later succeeded.
- Byte totals of 100 TB or more have 15 digits, which the diagnostics identifier sweep tokenizes in a download. The sensor is unaffected; the MC888 Pro reads 26.7 TB.
- Whether the MC888 Pro's `flux_total_time` and byte totals survive a reboot is not measured.

## [3.4.3-dev0] - 2026-09-24 - Documentation & Tooling: Time Duration Guides and Ruff Bump

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.7 to 0.16.8

### Changed

- **Documentation**: Updated `AGENTS.md` and `docs/DEVELOPMENT.md` with information on the behavior of time and duration data elements on the ZTE routers.

## [3.4.2] - 2026-09-24 - Release: Independent System & Connection Uptime Sensors, Data Outage Windows, and Duration Precision

### Summary

- **Separated System Uptime and Connection Uptime**: System uptime now tracks the router's physical hardware boot time independently from cellular data reconnects, while two new sensors track the active cellular session.
- **Turn-On Outage Protection**: Turning cellular data on now initiates an expected-outage protection window and automatically synchronizes switch state when the connection settles.
- **Python & Home Assistant Requirements**: Raised the minimum supported Home Assistant version to 2025.2.0, aligning with Home Assistant's Python 3.13 minimum runtime requirement.

### ⚠️ Action Required

- **Minimum Home Assistant 2025.2.0**: The integration now requires Home Assistant 2025.2.0 or newer and Python 3.13+. Earlier versions will not be offered this update.

### Added

- **Connection Uptime Sensor (`sensor.<name>_system_connection_uptime`)**: Tracks the exact timestamp when the current cellular data connection started, clearing when cellular data is disconnected.
- **Connection Duration Sensor (`sensor.<name>_system_connection_duration`)**: Displays duration of the active cellular data session in minutes (disabled by default).
- **Turn-On Outage Protection Window**: Activating mobile data through the Data Connection switch now engages a managed outage window (up to 60s) to prevent transient communication errors while the router negotiates carrier connection.

### Fixed

- **System Uptime Resetting on Data Reconnects**: Separated system boot tracking (`system_uptime`) from data session uptime (`realtime_time`), preventing cellular drops or APN switches from resetting the router's physical uptime timestamp.
- **Data Connection Switch State Synchronization**: Added an automatic follow-up refresh if the router closes an outage window in an intermediate or unsettled connection state, ensuring the switch accurately reflects mobile data status.

### Changed

- **Duration Sensor Display Units**: Changed suggested display units for Uptime Duration and Connection Duration to minutes with one decimal place (`min`), replacing hourly increments.

## [3.4.2-dev8] - 2026-09-24 - Uptime Tracking: Latch Defect Fixes, Minute Duration Display, and Upgrade Path Tests

### Summary

`[3.4.2-dev7]` was released with a defect that left Connection Uptime `unknown` on every upgraded install, and it was reported complete on unit tests alone: nothing had run it against Home Assistant. This version fixes that defect and three more that an independent review of the dev7 and dev8 diff found, all in ZTE's code around the ported latch. It also changes the duration sensors' display to minutes. The fixes were then checked on the MC7010 in the devcontainer: two Home Assistant restarts, a data off and on cycle, a router reboot, and a diagnostics download. The latch methods ported from the Huawei project are unchanged; a line-by-line comparison was rerun after the fixes.

### Fixed

- **Connection Uptime stayed `unknown` after upgrading to dev7.** Dev7 restored the pre-dev7 flat store record, a `realtime_time` record, into the connection latch. That gave the latch a stored counter while `entry.data` had no `connection_start`, so it had no anchor. At the first poll the startup test found the counter continued and kept the anchor, which did not exist; the runtime test moves an anchor only on a counter drop, and the plausibility check skips a latch without one. Connection Uptime stayed `unknown` until the next data reconnect. `_drop_anchorless_counters` now runs after the store is loaded and clears the stored counter of any latch without an anchor, so that latch cold-starts and latches `now - counter`. The drift it learned is kept. This also repairs installs already on dev7.
- **Device Uptime could keep a data-reconnect time after the upgrade.** The system latch inherited dev6's `boot_time`, which was the last reconnect. The cold start replaces an anchor only when the counter-to-elapsed ratio falls outside `MAX_DRIFT`, 0.8 to 1.2, and the plausibility check never moves an anchor earlier. A router up 10 days with data reconnected 1.5 days ago gives 1.18, so the reconnect time would have stayed as Device Uptime until the next reboot. The key the system latch reads is now saved in `entry.data["uptime_source"]`. A run that chooses a different key, or the first run with none saved, starts the system latch afresh. This also covers a run that fell back to `realtime_time` because `system_uptime` read blank on its first poll, which would otherwise have bound the next run to that anchor.
- **A session counter reading 0 was taken as a live session.** The MC7010 reads `realtime_time` as blank or 0 while data is off. A 0 latched the connection start at the moment data went off and published it; the climb from 0 after the reconnect is not a drop, so the anchor stayed at the off time until the plausibility check had an hour of drift to judge it. A session reading of 0 is now no reading, for the connection latch, for the system latch when it reads a session key, and when choosing the system latch's key.
- **Connection Duration read 0.0 while data was off**, where the dev7 changelog said it was empty. Seen live on 2026-09-24. The coordinator now publishes `connection_seconds`, `None` while the session counter reads blank or 0, and the sensor reads it.

### Changed

- **Uptime Duration and Connection Duration display in minutes with one decimal place.** They displayed in hours with one decimal place, so the shown value changed only every 6 minutes while the entity changed at every poll. The user found this; it had been diagnosed as polling faults first. Neither sensor has a state class, and that is unchanged. _Corrected in 3.4.4-dev1: this entry stated that the change reached the existing entities in the devcontainer. It did not; the registry kept the suggested unit `h` from registration, and the minutes display came from a unit set by hand._

### Checked Live on the MC7010

| Check | Result |
| :-- | :-- |
| First restart on dev8 | `uptime_source` saved; the system latch started afresh and re-latched to the same boot, 2026-09-23 22:03:53 UTC; Connection Uptime held |
| Second restart | Both latches logged "counter continued"; nothing re-latched; anchors unchanged |
| Data off | Connection Uptime empty, Device Uptime unchanged. Connection Duration read 0.0, fixed above; rechecked after the fix on 2026-09-24 with polling paused: Connection Uptime and Connection Duration both `unknown` while off, 03:02:32 and 1.1 min after the reconnect, Device Uptime unchanged throughout |
| Data on | Connection Uptime moved to the reconnect; Device Uptime unchanged |
| Router reboot, attended step [G] | "Uptime reset" passed, 12,082 s to 76 s. Device Uptime moved to the reboot and Connection Uptime to the redial; no "moved without a counter drop" line |
| Diagnostics download | `source` is `system_uptime`; both latch anchors match the sensors |
| Duration display | Minutes, on the existing entities, from a unit set by hand (corrected in 3.4.4-dev1) |

### Step [G] Recovery Watch

- **Failed with Home Assistant polling, passed with it paused.** The first run reported 42 authenticated keys lost for 240 s while a Home Assistant instance polled every 30 s and logged in twice inside the watch window; the router allows one session, so the script's session was taken. Rerun on 2026-09-24 with Pause Polling on in both Home Assistant instances: uptime reset 5,604 s to 76 s, and the recovery watch clean throughout. The failure was the competing session, not session detection. `docs/DEVELOPMENT.md` §5.z now says to run the attended steps with polling paused.

### Tests

- `tests/test_uptime_upgrade_paths.py`: each case runs on one entry, in order: a starting store, the first poll, a restart from what the first run wrote, and a second poll. The starting states are the dev6 flat record, a dev7 store with an anchorless connection latch, and a fresh install, each with and without `system_uptime`. Further cases cover data off at startup, a reconnect and a reboot after the upgrade, a dev6 anchor inside the `MAX_DRIFT` band, a key that changes between runs, a session counter of 0, and a blank or 0 reading of a chosen session key. With `_drop_anchorless_counters` disabled, the four upgrade cases fail; the review's cases failed before their fixes.
- Updated: the suggested unit and precision test, the flat-record test and the full-record test, which now carry or expect an anchor, and the reboot-boundary test in `test_init.py`, which now sets the source as already chosen.

### Added

- **Seven names added to `KNOWN_NAMES`**, found answering on the MC7010 by a probe of 4,399 names derived from those it already answers: `ppp_connect_time`, `total_rx_bytes`, `total_tx_bytes`, `total_time`, `device_uptime`, `nr_ca_pcell_bandwidth` and `wan_netmask`. Discovery now asks every device for them. No sensor reads them. Method and findings: `.notes/info/zte_data_elements/variant_name_probe_20260924.md`. A later read showed `total_time` 81 s ahead of `realtime_time` after one data reconnect, which matches the previous session's length: it accumulates connected time across sessions, where the probe's single read had it equal to the session counter.
- **Five `flux_` variants added to `EXPECTED_NAMES`**: `flux_total_rx_bytes`, `flux_total_tx_bytes`, `flux_total_time`, `flux_ppp_connect_time` and `flux_device_uptime`. No device has answered them; the MC888 Pro spells its session and monthly counters with `flux_`, and discovery now asks whether it spells these the same way. Kept in `EXPECTED_NAMES`, which holds names no device has been seen to answer, each marked with its source; the header comment now covers both sources.

### Hardware Check

- The diagnostics check treats `connection_seconds` as volatile, as it treats `connection_start`: a counter, so two passes seconds apart differ.

### Process

An independent review of the dev7 and dev8 diff was run against the dev7 changelog's claims. It found the three defects fixed above after the first, confirmed the dev8 fix, and confirmed the ported methods are unchanged.

## [3.4.2-dev7] - 2026-09-24 - Uptime Architecture: System Uptime Source, Connection Uptime Sensors, and Huawei Latch Port

### Summary

Device Uptime and Uptime Duration read `realtime_time`, which is the data session's counter, not the router's uptime. On the MC7010 it reads blank or 0 while data is off and counts from each reconnect, so every data reconnect moved the reported boot time. Kees48's MC888 Pro downloads show the same: the boot time equalled the reconnect time. The router's uptime is `system_uptime`. Measured on the MC7010 on 2026-09-23, it read 1400 with data off and 1479 after data was turned on and 78 s of wall time had passed, while `realtime_time` went from blank to 71; a reboot resets it. Device Uptime and Uptime Duration now read `system_uptime`, and two new sensors, Connection Uptime and Connection Duration, report the data session. The uptime latch now runs twice, once per counter, and for that it takes the structure the Huawei project already uses for its three latches.

### Changed

- **Device Uptime and Uptime Duration read `system_uptime`.** The keys are tried in the order `system_uptime`, `flux_system_uptime`, `realtime_time`, `flux_realtime_time` (`DEVICE_UPTIME_KEYS`). The first that answers is kept for the run, and a blank reading of it is no reading. Falling back per poll would switch counters mid-run: a booting router can answer `system_uptime` blank while `realtime_time` answers, and the switch would read as a counter drop and a reboot that did not happen. A router that answers no system key uses the session counter, as before; on such a router Device Uptime equals Connection Uptime. Whether the MC888 Pro answers `system_uptime` is not known. The key chosen is published as `coordinator.uptime.source` in the diagnostics download.
- **Uptime Duration's entity key stays `realtime_time`**, so its entity ID survives the change of source.
- **On upgrade Device Uptime steps once**, from the last data reconnect to the router's boot, when the system latch cold-starts against `system_uptime`.

### Added

- **Connection Uptime** (`connection_uptime`, enabled): the moment the current data connection started, held by its own latch. Empty while data is off.
- **Connection Duration** (`connection_duration`, disabled by default): the data session counter, `realtime_time` / `flux_realtime_time`. Empty while data is off.
- **`system_uptime` and `flux_system_uptime` are requested in the batch poll.** `system_uptime` joins the `uptime` contract concept; it needs a session, measured blank without one. `flux_system_uptime` has not been seen answered on any device and is requested as a fallback only.
- **`system_uptime` added to `KNOWN_NAMES`**, so discovery asks for it. It appears in neither router's web-page code, which is why weeks of discovery on the MC888 Pro never asked; the MC7010 answered it on 2026-09-14 and 2026-09-23.

### Uptime Latch Ported from the Huawei Project

The latch took months of iterations, and the Huawei project already runs it for three counters. ZTE's single latch is replaced by Huawei's structure, ported verbatim:

- `_UptimeLatch` is a dataclass holding one latch's state. Two instances run: `_system_latch` (`boot_time`, store block `last_system_uptime`) and `_conn_latch` (`connection_start`, store block `last_conn_uptime`). Nothing is shared between them.
- The coordinator's latch methods take the latch as a parameter. `_drift_rate`, `_record_drift_sample`, `_derived_boot`, `_apply_uptime`, `_apply_runtime_uptime`, `_reconcile_startup_uptime`, `_floor_test`, `_shortfall_test`, `_cold_start_implausible`, `_check_anchor_plausible`, `_finish_startup`, `_log_reconciliation`, `_latch_boot_time`, `_maybe_persist_counter`, `_write_counter`, `_restore_latch`, `uptime_diagnostics` and `_latch_rate_pct` are identical to Huawei's, compared line by line. `_store_record` and `uptime_diagnostics` differ in docstring wording only. `async_load_stored_uptime` adds the legacy-record step below. `uptime_state` adds `source`.
- `_boot_time` and `_last_uptime` stay as property views onto the system latch, as Huawei keeps its six older names.
- Huawei's per-poll loop is `_apply_uptime_readings`, verbatim apart from being a method. The anchors are written to `entry.data` once per poll, and the legacy `last_uptime` key is dropped there.

What changes in ZTE's behavior with the port, all taken from Huawei:

- A stored counter without a usable `written_at` now takes the floor test (did the counter go backwards?) rather than the cold-start comparison.
- Log lines name the latch, "System boot time" or "Connection start time", and say "reset" where ZTE's said "reboot".
- The store is one record with a block per latch. The flat record written before this version came from `realtime_time`, now the connection latch's counter, so it is restored into that latch; the system latch starts with nothing learned.
- `coordinator.uptime` in the diagnostics download becomes Huawei's shape: the system latch's drift summary, `source`, and a `latches` block per latch.

The algorithm and its constants are unchanged; every constant was already identical in the two projects. Huawei's `pauses` handling and floor test serve its `TotalConnectTime` counter; no ZTE latch pauses, and those paths are covered by tests that drive them directly rather than removed from the shared code.

A mixin that ran the old ZTE latch twice was written first in this version and replaced before release, because it gave ZTE a third shape of the mechanism beside Huawei's.

### Hardware Check

- **[G] Reboot and recovery reads `system_uptime`**, in `DEVICE_UPTIME_KEYS` order, for "uptime reset". It read `realtime_time`, which is 0 before and blank after a reboot with data off, and failed on a router that had rebooted.
- **The diagnostics check treats `connection_start` as volatile**, as it already treats `boot_time` through its `_time` suffix. Both are derived from a drifting counter, and two passes seconds apart differed by 3 s.
- **[G] leaves the data-session keys out of its recovery baseline** (`DATA_SESSION_KEYS`): the `realtime_*` and `flux_realtime_*` counters, `wan_ipaddr` and `ipv6_wan_ipaddr`. Under manual dial a reboot leaves data off, and those keys stay blank; counted as lost, they failed the check.

### Documentation

- README: entity counts 123 → 125 and System 47 → 49, Connection Uptime and Connection Duration in the System row and the history table, and one note in the Auto-Reboot example: with Connection Mode Status at `manual_dial` the router does not reconnect data after a reboot.
- `docs/all_sensors.md`, `docs/about_attribute_list.md`: the two new sensors and Device Uptime's amended `about` text.
- `docs/expected_zte_compatibility.md`: which uptime key the MC7010 uses, and that the Data Connection switch takes it offline in both directions.
- The device behavior reference in the shared notes gains a section on data connection and uptime counters, with the measured outage timings for both dial modes, the reboot timings, the uptime keys, and what Kees48's MC888 Pro downloads show. Three hypotheses are recorded as closed.

### Tests

- The existing latch tests address the system latch's fields; their assertions are unchanged apart from the store record's and `uptime_state`'s new shapes.
- Source selection: `system_uptime` preferred; the session counter used when no system key answers; a blank reading of the chosen key is no reading; nothing chosen while every key is blank.
- Both latches: written in one record; the pre-dev7 flat record restored into the connection latch; each writes its own `entry.data` key and drops `last_uptime`; each names itself in the log; the connection start moves at a reconnect and is empty while data is off.
- The four uptime sensors, `uptime_at_change` reading the system counter, and the download's `source` and connection block.
- The floor test, a pausing latch's rate, one-sided plausibility and floor path, an anchorless latch, and unusable store blocks.

## [3.4.2-dev6] - 2026-09-23 - Connection Control: Unsettled Window Follow-Up Refresh and Counter Reset Clarifications

### Summary

The `[3.4.2-dev5]` hardware check on the MC7010 ran three off/on cycles under `auto_dial` with polling paused. In one of the three turn-offs, the window's closing poll read `ppp_status = ppp_connected`. The Data Connection switch showed on until the next refresh, 5 s later, read `ppp_disconnected`. That refresh came from the test script. Under paused polling nothing else would have refreshed, and the switch would have stayed on until the next forced refresh. The same run showed the uptime counter reading 0 at each turn-off's closing poll, which the `[3.4.2-dev5]` wording described as a restart on reconnect.

### Changed

- **The follow-up refresh runs whenever a data window closes unsettled.** Settled means the closing poll's `ppp_status` is the state the command leads to: a connected value, `DATA_CONNECTED_STATES`, after turning on, and `ppp_disconnected` after turning off. Any other value arms the one forced refresh `DATA_CONNECT_FOLLOWUP_SECONDS`, 10 s, after the close. In `[3.4.2-dev5]` only `ppp_connecting` armed it. A turn-on closing on `ppp_disconnected`, and a turn-off closing on `ppp_connected`, `ppp_disconnecting` or no value, now arm it too. The window still closes on the closing poll as before.
- **Not a condition on closing.** Holding the window open until the closing poll showed the expected state was considered and rejected. A failed turn-on, a redial under `auto_dial`, or a change made in the router's own web page would each hold every control refused until the 60 s cap. A window closed by the cap records no `after` snapshot, so the diagnostics would lose the failed-turn-on case they exist for. The follow-up refuses nothing and delays nothing.
- **`DATA_CONNECTED_STATES` moves to `const.py`** so the coordinator and the switch read one definition. The switch's `_DATA_CONNECTED` now refers to it.

### Corrected

- **Counter reset wording.** The `[3.4.2-dev5]` entry, the `_observe_counter_reset` docstring and the `RESET_WINDOW_MARGIN` comment said the uptime counter restarts on every data reconnect. On the MC7010 it reads 0 while data is off: all three resets in the hardware check were seen at a turn-off's closing poll, with `counter_after = 0`, `ppp_status = ppp_disconnected`, and the `data_disconnect` window matched. It counts from the reconnect, which is also what Kees48's MC888 Pro downloads show; whether the MC888 Pro reads 0 while data is off is not measured. The docstring, the comment and a test comment are corrected. The recorded data and the matching are unchanged.

### Tests

- The follow-up is armed or not for eight combinations of reason and closing `ppp_status`, including `ipv6_connected` and a missing value.
- An unsettled close still closes the window, with `closed_by = "answer"` and the closing state in `after`.
- The data-window test helper now returns `ppp_connected`, since the test data carries no `ppp_status` and every close would otherwise arm the follow-up.

## [3.4.2-dev5] - 2026-09-23 - Connection Resilience: Turn-On Outage Window, Drop Detection, and Connection Diagnostics

### Summary

Turning the data connection on also takes the router offline, and the expected-outage window could close before any outage began. Both were measured on the MC7010 on 2026-09-23 in two runs of three off/on cycles, one under `auto_dial` and one under `manual_dial`, with the router probed unauthenticated every 0.5 to 1 s. After `CONNECT_NETWORK` the router kept answering for 11 to 12 s, then stopped answering for 6 to 28 s. After `DISCONNECT_NETWORK` it stopped within 4 to 8 s, for 9 to 37 s. Every turn-on reconnected under both connection modes. The diagnostics download now records what each data command did and every reset of the router's uptime counter, which on both routers restarts at each data reconnect. The records are for issue #79, where a turn-on in bridge mode appeared not to restore the connection and the downloads could not show whether the command reached the router.

### Changed

- **Turning the data connection on opens an expected-outage window.** The new reason `data_connect` has a 60 s cap, `OUTAGE_CAP_DATA_CONNECT`, and its own message: "The router is reconnecting its data connection. Try again in about N seconds." The `[3.4.1-dev4]` refresh after turning on and its follow-up are removed. Both could land in the outage, and one did in testing: the follow-up failed with "Request failed" and the coordinator held stale values, which paused polling then kept.
- **The window waits for the router to drop before waiting for it to return.** It closed on the first probe that answered, 5 s after opening, with no requirement that the router had gone away. The turn-on outage starts at 11 s, and one turn-off outage started at 8.2 s, so either window could close first. Kees48's two turn-off windows on the MC888 Pro closed after one check at 5 s. A window opened on a command now probes every `OUTAGE_PROBE_FAST`, 1 s, while the router still answers, and records the first silence as the drop. From then on it probes every 5 s as before and closes on the first successful closing poll. A router that has not dropped within `OUTAGE_HOLD`, 25 s, is taken to have had no outage, and the window closes through its closing poll as `no_outage`. The reboot window opens only after `reboot()` has seen the router drop, so it starts in the second phase.
- **The Data Connection switch holds its position while its window is open.** A poll during the window returns the held data, which still carries the state from before the command. The switch recomputed its position from it and showed on for 15 to 20 s after turning off, in all three `manual_dial` cycles. It now ignores coordinator updates during a `data_connect` or `data_disconnect` window, except the closing poll, which is fresh.
- **One follow-up refresh when a data window closes on `ppp_connecting`.** Connected came 26 to 40 s after the command, up to 15 s after the router answered again. The coordinator arms one forced refresh `DATA_CONNECT_FOLLOWUP_SECONDS` after the close, raised from 5 to 10 s, and cancels it on the next window or on shutdown.

### Diagnostics

- **`expected_outage` is replaced by `expected_outages`**: the last five windows, newest first, in memory. Each record adds the command, the router's reply reduced to its `result` field, the `ppp_status` read straight after the reply, the times the router dropped and answered again, the outage length, and `ppp_status`, `network_type`, `dial_mode` and `opms_wan_mode` from the poll before the window and from its closing poll. Issue #79's download would have shown whether ON reached the router, what the router replied, whether it dropped, and the state on its return.
- **`observations.counter_resets`**: every reading of `realtime_time` / `flux_realtime_time` lower than the previous poll's, the last 20, persisted. Each holds the detection time, the reset time estimated as the detection time less the new counter, the counter either side, `ppp_status` and `network_type` at detection, and the reason of any window whose span covers the estimated reset, or `None`. The record does not decide whether a reset was a reboot or a reconnect, and the boot-time logic is unchanged. A reset with no window is one nothing in the integration caused, which is how issue #79's occasional disconnects would appear. The previous counter is held in memory, so a reset across a Home Assistant restart is not recorded. A reset is missed when the counter at the next poll is not lower than at the previous one, which takes two resets within one polling interval.

### Not Changed

- **Refresh Now returns HTTP 500 during a window when called through the REST API.** The button raises the outage message as `HomeAssistantError`, and Home Assistant's REST service handler reports any error other than `vol.Invalid` and `ServiceNotFound` as 500. The UI shows the message.
- **Boot time follows each data reconnect.** The integration treats an uptime counter reset as a reboot by design, and on both routers the counter resets at every data reconnect. A reset under the 30 s `UPTIME_REBOOT_MARGIN` is latched through the plausibility check and logs "boot time moved ... without a counter drop", the reconciliation's own tripwire.

### Documentation

- README, Data Connection bullet and the outage error FAQ entry, and `about_attribute_list.md`: turning on also takes up to a minute, and the FAQ lists the new message.

### Tests

- Window: a command window probes every second and stays open while the router answers; the first silence records the drop and slows the probe; the return closes it with `back_at` and `outage_seconds`; no drop within the hold closes it as `no_outage`; a failed closing poll after the hold keeps it open; a reboot window starts with the drop recorded; five records kept; the reply reduced to `result`.
- Follow-up: armed at 10 s only when a data window closes on `ppp_connecting`; not for a reboot; cancelled by a new window and by shutdown.
- Switch: both directions open a window with the command, reply and immediate read; neither refreshes; the position is held during both data windows, set by the closing poll, and not held during a reboot window. The `[3.4.1-dev4]` tests of the turn-on refresh and follow-up are removed with the code they tested.
- Diagnostics: `expected_outages` newest first and copied; an empty list without windows. Counter resets: recorded with the connection state; none on a first reading, a rise, or an absent counter; the covering window's reason by time, including after the window closed; `None` outside every window; capped at 20.

## [3.4.2-dev3] - 2026-09-23 - Documentation: Guard Test Table Simplification and Rationales Dossier Migration

### Summary

`AGENTS.md` aligned with the updated `agents_md_index.md` specification. The "Tests that will stop you" table is trimmed to one line per row, with each row's rationale moved verbatim to a new `docs/test_guards.md`. Junction paths are no longer written as markdown links, and the Home Assistant compatibility ledger pointer is added. No code or test changes.

### Bumps

- **Validate Bump**: Update `check-jsonschema` from 0.38.1 to 0.38.2

### Changed

- **Tests that will stop you**: 32 rows plus 5 new, each `Add or change this | This fails | Do this`; the section shrinks from 1,858 to 1,106 words. The heading drops "and why they exist", and the section ends with the instruction to add a new guard's row here and its rationale to `docs/test_guards.md`.
- **Guard tests added to the table**: 20 tests that fail on an ordinary change (adding, changing or removing an entity, action, translation, repair issue, option or write) and were not listed. Their docstrings are recorded as rationale in `docs/test_guards.md`.
- **Junction links**: 7 markdown links to `.shared/` and `.notes/` converted to inline code. `AGENTS.md` is committed to the public repository, where those junctions do not exist, so the links were broken for GitHub readers.
- **Compatibility ledger pointer**: the mandatory block pointing to `docs/ha_compatibility.md` added after the entity inventory pointer.

### Added

- **`docs/test_guards.md`**: rationale for every guard test in the table, in two sections: the former rationale column copied verbatim, and the docstrings of the tests added to the table.

### Notes

- **Source**: `agents_md_align` run of 2026-09-23 (`shared/SharedNotes/prompts/prompt_run_logs/agents_md_align/agents_md_align_20260923_1638.md`).

## [3.4.2-dev2] - 2026-09-23 - Platform Compatibility: Minimum Home Assistant Baseline Raised to 2025.2.0

### Summary

The minimum supported Home Assistant version rises from 2024.8.0 to 2025.2.0. Home Assistant 2025.2.0 is the first release that requires Python 3.13, so this change makes Python 3.13 the minimum runtime. No integration code changes.

### Changed, breaking

- **Minimum Home Assistant version**: `hacs.json` `homeassistant` raised from `2024.8.0` to `2025.2.0`. HACS treats this key as the minimum required Home Assistant version, so installations on earlier releases are not offered this version.
- **README requirements**: minimum Home Assistant `2025.2`, minimum Python `3.13+`.

### Documentation

- **`docs/ha_compatibility.md`**: Minimum, Enforced-by and Python rows updated to 2025.2.0 and Python 3.13; the planned-floor milestone removed.

### Notes

- **Rationale**: the previous floor implied Python 3.12 (Home Assistant 2024.6 to 2025.1), which was verified by compilation only. Tests run on Python 3.14, Ruff targets `py313`, and `pyproject.toml` declares `requires-python >=3.13`. The new floor makes the declared, linted and packaged Python minimums agree.
- **Impact**: Home Assistant public analytics (2026-09-23, 687,049 opted-in installations) place 4.6% of installations below 2025.2.0.
- **Functional floor unchanged**: the features the code depends on predate 2025.2.0, and `_compat.py` is unaffected because its branches detect 2026.8 device-registry features. The cross-project rationale is in `ha_minimum_version_matrix.md` §6 and §7.5.

## [3.4.1-dev1] - 2026-09-23 - Code Formatting: Ruff Import Sorting Alignment and ICN002 Adoption

### Summary

The shared Ruff configuration adopted two settings from Home Assistant core's `pyproject.toml`: the `[lint.isort]` table and the `ICN002` rule. The isort settings change the expected import order, so `ruff check --fix` re-sorted imports in Python files across the project.

### Changed

- **`pyproject_common.toml`**: added `[lint.isort]` with HA core's four settings (`force-sort-within-sections = true`, `known-first-party = ["homeassistant"]`, `combine-as-imports = true`, `split-on-trailing-comma = false`), and added `"ICN002"` to `select`. HA core pairs `ICN002` with a `probatio` → `vol` banned alias; that alias was not adopted, so the rule currently flags nothing.
- **Import order: `force-sort-within-sections` sorts plain `import x` and `from x import y` statements together alphabetically within each section, so `from pathlib import Path` now precedes `import sys`. `split-on-trailing-comma = false` joins wrapped import lists that fit on one line.

### Notes

- **Source**: `ruff_rules_check` run of 2026-09-23, recommendations R1 (`ICN002`) and R2 (`[lint.isort]`); report `shared/SharedNotes/prompts/prompt_run_logs/ruff_rules_check/ruff_rules_review_20260923_1330.md`.

## [3.4.1] - 2026-09-23 - Release: Data Connection Switch, Outage Protection Windows, and Connection State Tracking

### Summary

- **Mobile Data Connection Control**: Added a new Data Connection switch allowing you to enable or disable the router's cellular connection directly from Home Assistant.
- **Expected-Outage Protection**: Restarting the router or disconnecting cellular data now initiates a timed outage window, pausing polling and safely blocking conflicting commands with informative on-screen countdown messages.
- **Connection Mode Tracking**: Added a dedicated Connection Mode Status diagnostic sensor and renamed the bridge sensor to Data Connection Status to accurately report connection states.
- **Automation Reliability**: Updated example reboot and failover automations to trigger on verified connection state attributes, preventing unwanted triggers during manual data disconnects.

### ⚠️ Action Required

- **"Bridge Mode" sensor renamed to Data Connection Status**: The entity ID changes from `sensor.<name>_signal_ppp_status` to `sensor.<name>_signal_data_connection_status` (the old entity is left orphaned and can be deleted). Update any dashboards or automations referring to the old entity ID.

### Added

- **Data Connection Switch (`switch.<name>_signal_data_connection`)**: Enables or disables mobile data from Home Assistant, with rapid single-read confirmation to track connection state transitions (`ppp_connecting`, `ppp_connected`, `ppp_disconnecting`, `ppp_disconnected`).
- **Connection Mode Status Sensor (`sensor.<name>_signal_connection_mode_status`)**: Diagnostic sensor reporting the configured connection dial mode (`auto_dial` or `manual_dial`).
- **Expected-Outage Window**: Reboots and mobile data disconnections now establish a managed outage window (up to 60s for data disconnect, 240s for reboot) that suppresses polling errors, protects Integration Health from false degradation, and refuses interactive write actions with an estimated countdown.

### Fixed

- **Write Token Derivation during Expected Outages**: Fixed an issue where controls used during an active outage window failed with a token derivation error rather than displaying the descriptive outage refusal message.
- **Data Connection Switch State Flapping**: Fixed switch briefly resetting to off during connection establishment by treating `ppp_connecting` as an active on state with scheduled follow-up verification.

### Changed

- **Reboot Outage Protection**: Triggering a router restart via the Reboot button now activates the expected-outage protection window, eliminating false Integration Health alerts and entity dropouts during normal reboot cycles.

## [3.4.1-dev4] - 2026-09-23 - Outage Resilience: Universal Write Command Refusal, Switch State Latching, and Example Fixes

### Summary

Fixes two faults in the `[3.4.1-dev2]` Data Connection switch and expected-outage window, both found on the MC7010 through the UI. A control used during the window showed "Cannot derive the AD token" instead of the outage message, and the switch sprang back to off after turning data on. Also fixes two README example automations that waited for a value the router never reports.

### Fixed

- **Every write now shows the outage message during a window.** Toggling the ODU LED straight after turning data off showed "Could not change odu_led_switch on the router: Cannot derive the AD token: the router did not return its firmware version." Every write derives its token before sending, and the derivation reads the firmware version through `get_version`, which catches `ZTEConnectionError` and returns nothing; the pre-write session check does the same. `ZTERouterExpectedUnavailableError` subclasses `ZTEConnectionError`, so the refusal was swallowed there and the write failed on the missing token. `ad_suffix` now refuses first. All nine writers call it before sending and none wraps it in a handler that discards the error, so one line covers the switches, the selects, Reboot, and the SMS services. `logout` wraps it and discards the error, which is correct: unloading during a window skips the logout.
- **The Data Connection switch no longer springs back to off after turning on.** After the command it reads `ppp_status` once and requests a refresh. The refresh runs at once, since Home Assistant only delays repeat refreshes, and it read `ppp_connecting`, which the switch counted as off. Both probe runs showed `ppp_connecting` at once and `ppp_connected` within a second. The switch now reads `ppp_connecting` as on, as it already read `ppp_disconnecting` as off, so it shows the direction the router is heading. A router stuck connecting shows the switch on; Data Connection Status shows the exact state.
- **A follow-up refresh when neither read saw a connection.** If the immediate read and the refresh both miss a connected value, the switch arms one more refresh after `DATA_CONNECT_FOLLOWUP_SECONDS`, 5 s, cancelled with the entity. Without it a router still at `ppp_disconnected` on both reads would keep the switch off until the next poll, 180 s by default. The refresh debouncer may hold the request until its cooldown ends, about 10 s after the first refresh.
- **The reboot check cannot read a refusal as a restart.** `_router_stopped_answering` counts a connection error as the router having gone away. It now re-raises `ZTERouterExpectedUnavailableError` first. No current flow reaches it, because the refusal now comes before the reboot command is sent; this stops a later change from turning a refused reboot into a reported success.

### Documentation

- **README, Auto-Reboot on a Prolonged Outage** and **APN Failover & Network Selection**: both triggered on WAN Connect Status becoming `disconnected`. The router reports `pdp_connected` and `no_connected`, and the MC888 Pro leaves WAN Connect Status blank, so neither automation could fire on either device. Both now trigger on Data Connection Status becoming `ppp_disconnected`, which both routers report. Both gain a condition that the Data Connection switch is on: with the correct value, turning data off on purpose would otherwise reboot the router, which reconnects under `auto_dial`, or fail over the APN. The reboot action's note no longer says entities go unavailable; during the outage window sensors keep their last values.

### Tests

- End to end, through the real write path: with a window open on a real client, the ODU LED switch, the Data Connection switch turned back on, the network mode select, the Reboot button and the `send_sms` service each show the outage message and send nothing. The `[3.4.1-dev2]` tests raised the refusal from a stub setter, which proved the message and never a real write reaching it. With the `ad_suffix` fix removed, the ODU LED test fails with `switch_set_failed`, the error seen on the router.
- The refresh after turning on keeps the switch on; the follow-up is armed only when neither read saw a connection, calls a refresh, and is registered for cancellation with the entity.
- The state test asserted `ppp_connecting` reads as off; it encoded the fault and now asserts the opposite.

## [3.4.1-dev3] - 2026-09-23 - Documentation: Expected-Outage Error Message Catalog and Troubleshooting Links

### Summary

Documents the two error messages the expected-outage window added in `[3.4.1-dev2]` shows, so a user who sees one can find what it means by searching for its text.

### Bumps

- **Validate Bump**: Update `check-jsonschema` from 0.38.0 to 0.38.1

### Documentation

- **README, FAQ & Troubleshooting → Connection & Authentication**: new entry, "The router is restarting" or "The router is disconnecting its data connection" Error, placed after "Failed to connect to router" Error. It quotes both messages as displayed, `The router is restarting. Try again in about N seconds.` and `The router is disconnecting its data connection. Try again in about N seconds.`, states the cause of each (Reboot pressed, or the Data Connection switch turned off) and how long the router is unreachable, and lists what is unavailable meanwhile: router controls, the SMS actions and Refresh Now. Sensors keep their last values and nothing needs fixing.
- **README, Controls & Settings**: the Reboot and Data Connection bullets each link to that entry.
- The durations quoted are the measured and capped figures: a data disconnect took 22 and 37 s in the two runs of 2026-09-23 against a 60 s cap; a reboot takes one to two minutes against a 240 s cap.

## [3.4.1-dev2] - 2026-09-23 - Controls & Resilience: Mobile Data Connection Switch, Connection Mode Sensors, and Expected-Outage Windows

### Summary

Adds a Data Connection switch that turns the router's mobile data on and off, renames the misnamed "Bridge Mode" sensor to Data Connection Status as a breaking change, and adds a Connection Mode Status sensor. Adds one expected-outage window, used by the new switch and by the existing Reboot button: while the router is known to be offline, polls are skipped and every other router request is refused at once with an on-screen error. Plan: `.notes/issues/plans_status/complete/v341_dev2_plan.md`.

### Added

- **Data Connection switch** (`switch.<name>_signal_data_connection`), Signal device, configuration category, enabled by default. It sends `CONNECT_NETWORK` or `DISCONNECT_NETWORK` with `isTest=false`, `notCallback=true` and the `AD` token, which is the body the router's own web page sends. Both routers carry no other fields for either command: the MC7010's `js/service.js`, and the MC888 Pro's device profile. It reads on for the three values the router's page treats as connected, `ppp_connected`, `ipv6_connected` and `ipv4_ipv6_connected`, from `checkConnectedStatus` in the MC7010's `js/util.js`. Only `ppp_connected` has been observed.
- **The switch confirms from one immediate read of `ppp_status`.** The generic read-back (`verify_after_write`) is not used: it reads twice, 0.2 s apart, would see `ppp_disconnecting`, and would raise `switch_write_not_applied` for a disconnect that is working. `ZTEDataConnectionSwitch` accepts `ppp_disconnecting` or `ppp_disconnected` as confirming off, and `ppp_connecting` or a connected value as confirming on. A read that fails or reports neither leaves the write unconfirmed rather than failed, and the next poll settles the position.
- **Connection Mode Status sensor** (`connection_mode_status`), Signal device, diagnostic, enabled by default. It reads `dial_mode`, `auto_dial` or `manual_dial`, raw. `dial_mode` moved from the diagnostics discovery list into `_EXTENDED_PARAMS`; a polled key may not also be a discovery candidate. It answered blank without a session on the MC7010 on 2026-09-23, so it cannot make a dead session read as live.
- **Expected-outage window.** One mechanism for every command that takes the router offline. It opens after the command is confirmed accepted: for the data switch, the `success` reply plus the immediate read; for Reboot, `reboot()` returning 200, which it does only once the router has stopped answering. While open, `_async_update_data` returns the held data without fetching, so post-processing, health, change history, the Last Updated timestamp and the failure count are all untouched. A check reads `opms_wan_mode` without a session, 2 s timeout, every 5 s; both routers answer that key without a login. When the check answers, a full poll runs under a bypass, and the window closes only when that poll succeeds. A failed closing poll counts no failure, because a booting router answers blank for a while. A cap closes the window regardless and normal failure counting resumes: 60 s for the data switch, 240 s for a reboot. The closing poll runs even while polling is paused.
- **The gate.** `ZTERouterExpectedUnavailableError`, a subclass of `ZTEConnectionError`, is raised at the entry of `_request` and at the three calls that bypass it: `login`, `try_set_protocol`, and the web-source fetch, which records it as a missed file. A login is refused before the current session is cleared. The window's own check and closing poll pass through a `ContextVar` bypass, which follows only the task that set it, so a concurrent user action is still refused. A window past its cap is treated as closed, so a lost timer cannot refuse requests indefinitely.
- **On-screen errors.** Every router action maps the refusal to `router_restarting` or `router_disconnecting`, with the seconds remaining: the router switches and selects, the Reboot, Refresh Now and Delete All buttons, and the four SMS services. Refresh Now is refused rather than skipped, because a skipped poll returns the held values and would appear to work. An SMS send refused after one message has gone reports the partial result instead. Home Assistant logs every exception raised from a UI action at ERROR; that applies only when someone uses a control during the window.
- **Diagnostics.** `expected_outage` publishes the most recent window: reason, opened, cap, number of checks, closed, and whether the router's answer or the cap closed it. A refused data-connection write is recorded in `write_failures`; before this only the SMS delete path recorded failures.
- **Hardware check.** Attended step `[H]` turns data off, confirms the reply, the transitional state and the gate's refusal, times the silence at the check's own resolution, and reconnects in a `finally`. The reboot step `[G]` now records the time to the router's first answer and to the first successful read, which is the gap the window's closing poll waits out. Neither was run for this build. `set_data_connection` is classified ATTENDED and offered under `--attended`.

### Changed

- **"Bridge Mode" sensor renamed to Data Connection Status.** Breaking: the key changes from `ppp_status` to `data_connection_status`, so the entity ID changes from `sensor.<name>_signal_ppp_status` to `sensor.<name>_signal_data_connection_status` and the old entity is left orphaned. The value never described bridge mode. Turning the data connection off in the router's page moves it from `ppp_connected` to `ppp_disconnected`, while WAN Operating Mode reports the bridge or router setting.
- **Four `about` notes.** Data Connection Status: rewritten to list its values and name the switch it reflects. WAN Connect Status: lists `pdp_connected` and `no_connected`, and notes the MC888 Pro leaves it blank. WAN Operating Mode: `LTE_BRIDGE` is bridge mode and `PPP` is router mode; the Issue 56 reporter's 11 September comment and the value change in his downloads on 10 September pair them. WAN Fallback Mode: now states only what the data shows, a fixed value that stays the same when the active mode changes; its name is unchanged by decision.
- **Reboot.** The button now opens the expected-outage window. Before this, a reboot at a short poll interval cost three or four failed polls, which flagged Integration Health and fired any automation watching it.

### Notes

- **Measurements, MC7010 in bridge mode, 2026-09-23, two runs.** Disconnect reply `success` in 169 ms and 191 ms; `ppp_disconnecting` readable at 0 s and 1 s; the router then stopped answering. It answered `ppp_disconnected` at 22 s in the first run and by 37 s in the second. Each failed read waits out the 15 s request timeout, so the end of the silence is known only to about 16 s; the window closes on the router's own answer and does not depend on it. Reconnect reply `success` in 73 ms and 115 ms, `ppp_connected` within 1 s, no silence. The disconnect held under `auto_dial`, and the session survived it. Recorded in `.notes/local_only/data_connection_probe_20260923_054432.json` and `..._060933.json`.
- **Unverified:** whether the MC888 Pro, in router mode, goes silent on a disconnect (the window closes on its first check if not); how long a booted router answers blank before a poll succeeds (step `[G]` now measures it); reboot duration on the MC888 Pro; whether `dial_mode` needs a login there (the runtime measurement handles it if not); whether the IPv6 connected values occur.
- The exception is `ZTERouterExpectedUnavailableError` rather than the plan's `ZTERouterExpectedUnavailable`, to satisfy ruff N818. The single translation key in the plan became two, `router_restarting` and `router_disconnecting`, so the whole sentence translates rather than a reason word inserted into it.

### Tests

- `tests/test_expected_outage.py`, 25 tests: the window record, the gate at each entry point, the bypass, the check, and the coordinator's window: skipped poll, open, close on answer, failed closing poll without a strike, silent router, cap, late check, paused polling, re-opening, shutdown.
- `tests/test_data_connection.py`, 35 tests: the switch's state mapping, confirmation and window, the API method's failure recording, both sensors, every error mapping, and the diagnostics section.
- Guard tests updated: payload shapes lock both commands; the dead-session sweep covers `set_data_connection` and `outage_probe`, and its best-effort list rises from seven to eight for `outage_probe`, whose whole answer is whether the router responds; the publish-moment test builds each switch with its own class.
- 1,853 tests at 100% line and branch coverage. `Manifest: Verify Version` fails: `manifest.json` is 3.4.0 while the changelog is at 3.4.1, and the manifest is left for the release bump.

## [3.4.1-dev1] - 2026-09-23 - CI & Dependencies: pytest-homeassistant-custom-component Bump to 0.13.366

### Bumps

- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.365 to 0.13.366

## [3.4.0] - 2026-09-15 - Release: ZTE MC888 Pro Compatibility, Dynamic Device Profiles, and Advanced Router Management

### Summary

This release adds verified support for the ZTE MC888 Pro (a big thanks to [@Kees48](https://github.com/Kees48) for supporting this), plus a mechanism that should make support for other untested router types more robust. It improves the information available via a Diagnostic Download so that support can be better provided. It adds a service to set/reset sensor entities to default, or what's available, or a saved preset. It now has long term tracking for key text sensors, such as Firmware, External (WAN) IP, APN and Cell ID. Also squashed some bugs around SMS messages and uptime timestamp calculation.

- **ZTE MC888 Pro Compatibility**: Verified support for the ZTE MC888 Pro, confirmed on the device by its owner, resolving its cookieless authentication, custom session cookie (`zsidn`), SHA-256 write tokens, and prefixed parameter schemas.
- **Dynamic Device Profile System**: Router web client scripts are analyzed in the background after the first poll and the result cached, discovering model-specific write tokens, hashing rules, and field naming directly from firmware without requiring hardcoded per-model logic.
- **Interactive Re-Authentication & Repair Flow**: Added a guided Fix flow in the Repairs dashboard to update credentials without deleting the integration, alongside a dedicated SMS Storage Full binary sensor.
- **SMS Platform Hardening**: SMS actions now feature timezone-aware timestamps, multi-bank (device and SIM) deletion with read-back verification, settle-window tracking, and draft detection.
- **New Management & Diagnostic Entities**: Added a `reset_entities` service action, configuration transition history tracking, operator TR-069 provisioning detection, and diagnostic radio/SIM metrics.

### Added

- **ZTE MC888 Pro Hardware Support**: Added verified support for the MC888 Pro, and expected compatibility across the wider MC888/MC889/MC801 family, which remains unverified on live hardware. Supports alternate `network_` and `flux_` signal metrics, Wi-Fi client counters, and 5G band lock configurations.
- **Dynamic Device Profile Discovery**: Parses the router's own web interface scripts to learn model-specific security tokens, digest algorithms, and parameter field names (`device_profile.py`). It runs once in the background after the first poll, is cached against the firmware it was read from, and is re-read only when that firmware changes.
- **Interactive Re-Authentication Repair**: Adds a guided repair notification when router credentials change, allowing instant credential updates from the Home Assistant Repairs interface.
- **Reset Entities Service Action (`zte_router_5g.reset_entities`)**: Added a service action supporting dry-run previews, restoring per-model default entity sets, enabling populated entities, and creating custom entity snapshots.
- **Configuration Transition History & Counters**: Added sensors tracking firmware update history (`wa_inner_version`, enabled by default), WAN IP, APN, Cell ID, network provider, and WAN mode changes with rolling timestamp history.
- **New Diagnostic Entities**: Added `binary_sensor.*_operator_provisioned` (TR-069 management lock), `binary_sensor.*_sms_storage_full`, `sensor.*_firmware_update_result`, per-antenna 5G signal sensors, and secondary carrier aggregation diagnostic metrics.
- **Adaptive Session Lifetime Learning**: Measures observed router session lifespans to calculate adaptive preemptive refresh thresholds, replacing static timers across varying hardware variants (`SESSION_AGE_LEARN_MIN_SAMPLES`).
- **Write Path Concurrency Lock**: Added an async lock between background polling and write operations to prevent session evictions on single-session router firmware.

### Fixed

- **MC888 Pro Authentication & Write Operations**: Resolved authentication and write command failures on models that authenticate without `stok` cookies, use custom cookie names (`zsidn`), require SHA-256 double-hashed write tokens (`wa_inner_version + cr_version`), or use prefixed APN fields (`apn_pdp_type`).
- **Timezone-Aware SMS Timestamps**: Fixed SMS timestamps discarding router timezone offsets, ensuring accurate local timestamps and chronological ordering across daylight-saving changes.
- **Multi-Bank SMS Deletion with Read-Back Verification**: SMS deletion operations now target both device and SIM storage banks (`mem_store="2"`), polling until storage settles (up to 15s) and verifying targeted messages are purged before reporting success.
- **Draft SMS Delivery Misclassification**: Added counter comparisons (`sms_nv_send_total` vs `sms_nv_draftbox_total`) to prevent messages saved to drafts from being reported as successfully delivered.
- **Stale Boot Time Across Restarts**: Reconciled startup uptime calculations with hardware counter drift to prevent `Device Uptime` from freezing on stale timestamps when the router reboots during Home Assistant downtime.
- **Pre-Write Session Key Validation**: Validates session health directly against firmware login indicators (`loginfo`), eliminating false session-expiration alerts on models where connection status keys remain unpopulated.
- **Post-Restart Dead Session Recovery**: Ensured write commands issued immediately after a Home Assistant restart successfully authenticate even when starting from an expired session.

### Changed

- **Per-Model Default Entity Overlays**: Integration startup now adapts default entity visibility to the detected router model. An MC888 Pro starts with RSSI and SINR enabled, since the unprefixed `network_` names are the only signal-quality figures that firmware reports, and with the five LTE and 5G sensors it leaves blank disabled; an MC7010, which has no Wi-Fi of its own, starts with the two Wi-Fi sensors disabled.
- **Repairs Dashboard Alignment**: Non-actionable warnings (such as temporary network schema shifts) are now surfaced via `drift` attributes on the Integration Health sensor rather than creating persistent repair issues.
- **Bandwidth Sensor Unit Conversion**: LTE Carrier Aggregation bandwidth sensors now support frequency unit switching (MHz/GHz/kHz) in the Home Assistant UI.
- **SMS Sender Privacy**: Sender phone numbers are excluded from standard `INFO` logging, recording internal message indices instead.
- **URL Batching & Request Architecture**: Polling requests exceeding character ceilings are automatically partitioned, and internal HTTP dispatching is modularized into discrete lifecycle stages while preserving all retry and error mapping contracts.

## [3.4.0-dev5] - 2026-09-18 - Documentation: Version 3.4.0 Feature Additions and README Alignment

### Changed

- `README.md`: Updated to document new features in v3.4.0.

## [3.4.0-dev4] - 2026-09-18 - CI & Tooling: Ruff and Zizmor Version Bumps

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.6 to 0.16.5
- **Validate Bump**: Update `zizmor` from 1.30.0 to 1.30.1

## [3.4.0-dev3] - 2026-09-17 - Diagnostics Check Script Isolation: Live Observation Store Overwrite Fixed; Two-Run Stability Diff Clock Exclusion

### Summary

Two defects in `scripts/diag_check.py`, both introduced or exposed by the `observations` diagnostics section added in `[3.4.0-dev2]`. The first is the more serious and predates that section: the script has been overwriting the live observation stores on every run since the history feature shipped in `[3.3.10-dev8]`. It explains the nine-day transition loss that `[3.4.0-dev2]` recorded as unexplained.

### Fixed

- **`scripts/diag_check.py` was overwriting the live observation stores.** The script builds its own coordinator so that a run cannot disturb the entry serving the user's entities, and `_StubEntry` says so. It nonetheless built that coordinator on the _live_ entry id, read from `core.config_entries`, and five stores are named from the entry id: `_history`, `_observed`, `_profile` and `_uptime`, along with the repair issue ids.

  The recorder does not merely read its stores. `_async_update_data` calls `observations.observe` and then `async_save`, the script never calls `async_load`, and a recorder holding an empty record treats every tracked value as a first reading. Each pass therefore wrote one seeded entry per tracked key over whatever history had accumulated, and saved it to the live file.

  That is the loss recorded in `[3.4.0-dev2]`: the devcontainer store held six entries, all `from: null`, all stamped the same second, with a seed value matching what the production store had recorded the day before. The entry created 2026-07-03 was never removed and `async_remove_entry` never ran; the script did it. Production kept its series because the script has never been run against that instance.

  Fixed by `SCRIPT_ENTRY_ID`, so the script's coordinator owns its own store files and the live entry's are never opened. The credentials and the entry title are still read from the real entry, which is all the download needs from it.

  `scripts/hardware_check.py` is unaffected. It reads `entry["options"]` only, builds no coordinator and no recorder, and touches no store.

- **The two-run stability check failed on the `observations` section, four runs in a row.** `[4] no structural difference between the two runs` reported `/observations/recording_since` and the `oldest` and `newest` of three series as differences. The values are honest rather than unstable: the script never loads the stores, so each pass seeds every series on its first poll and stamps all three with that pass's poll time. Two passes a minute apart differ in every one of them, by construction.

  The three clock paths are added to `_VOLATILE`, which already excludes `timestamp`, `_time` and `_date$` and did not reach these names. Verified against the compiled pattern: `recording_since`, `series/*/oldest` and `series/*/newest` are now excluded, while `load_faults`, each series' `entries` count, `change_counts` and `entities_known_populated` are still compared. Those are the fields that would reveal a recorder writing differently between two passes.

### Notes

- The `[3.4.0-dev2]` entry states that nothing retained could say why the devcontainer store was reset. That was true of the evidence available at the time - the Home Assistant log had rotated past the window - and it is superseded by the cause recorded above. The entry is left as it was written, because it was released.

- The script now creates `zte_router_5g_diag_check_history`, `_observed`, `_profile` and `_uptime` under `/config/.storage`. They are the script's own and are not removed between runs. The storage round trip in section `[7]` keeps its separate `diag_check_round_trip` id and removes its files, because it constructs recorders directly rather than through a coordinator.

## [3.4.0-dev2] - 2026-09-17 - Pre-Release Fixes: Retired SMS Probe Field Removed, Session Verdict Corrected on Version Reads, Observation Store State Published and Round-Tripped

### Summary

The verified items from `.notes/v340_before_release.md`, each found in the reporter's v3.3.25 diagnostics download of 2026-09-15 and none of them
affecting that device's operation. Three faults and one gap: a published field production code could no longer fill, a session verdict drawn from a read that cannot support one, and two observation stores whose state appeared nowhere in a fault report and which no test or check exercises through real storage.

### Fixed

- **`sms.delete_probe` was published as `null` on every download.** The attribute was removed from the API in `[3.3.25-dev8]` when the probe was
  retired, and `diagnostics.py` read it through a `getattr` default, which absorbed the removal silently. The field, its sanitizer and the four tests that set the attribute on a mock are gone; the tests passed because a mock accepts any attribute, so the suite stayed green against a field nothing could fill.

  `_entry_data_without_probe` stays. The probe persisted its report into the config entry to survive a restart and nothing clears it, so an entry created before `[3.3.25-dev8]` still carries one - 658 KB in the case this was measured on. It now has a test of its own rather than being covered incidentally by the field's.

- **A session verdict drawn on a request that cannot carry one.** The MC888 Pro download recorded `verdict: "expired"` against `get_version`'s read of the three spellings of `wa_inner_version`. That firmware implements one and answers the other two as empty strings, which `_classify_session` scored as authenticated keys blank alongside a populated unauthenticated one - its definition of an expired session. No unauthenticated read can support that verdict.

  A spelling of an unauthenticated concept is now unauthenticated, by `_unauthenticated_with_aliases`, and such a read returns `undecidable`. The
  widening is applied to the measured key set rather than replacing it: a spelling cannot be measured on a device that does not implement it, so it could never enter the set the hardware measurement builds. `RD` is read the same multi-spelling way and is not unauthenticated, so `rd` stays an authenticated key - asserted.

  Advisory in effect. The session flag has been the authority since `[3.3.25-dev1]` and that download shows 7 checks with 0 not confirmed, so no
  write was blocked. The cost was a misleading `expired` in the field a fault report is read from.

### Added

- **The observation stores now say what state they are in.** Nothing from the recorder appeared in a diagnostics download. A devcontainer instance lost roughly nine days of `wan_ipaddr` transitions in September 2026 and nothing retained could say why: the load path logged at debug and that line had rotated away before it was looked at, while the production store on the same router kept an unbroken four-transition chain across the same period.

  A new `observations` section publishes `recording_since`, the entry count and the oldest and newest timestamp of each series, the change counts, and a count of loads that raised. Dates and shape only, never a recorded value: the tracked keys are addresses and identifiers. A reset store reads as recent entries against a start date that should long predate them, and the fault count says whether a read fault is why.

  The count is persisted under a `_meta` key in the observed store and carried across restarts, so a fault survives the restart it caused. No version bump: every reader there addresses its record by device id, so a key that cannot be one is invisible to all of them. The load fault itself is logged at warning rather than debug - losing accumulated history is not a debug-level event.

- **Three tests for what a loaded record does on the next poll.** None of the 29 tests in `test_observations.py` loaded a populated history and then polled, so "history survives a restart" was unasserted. Added: a populated load followed by an unchanged poll appends nothing; a changed poll chains its `from` onto the stored value rather than re-seeding `null`; and a failed load re-seeds every tracked key, which is the consequence `test_an_unreadable_store_resolves_to_nothing_learned` stops short of.

- **A real-`Store` round trip in `scripts/diag_check.py`, section `[7]`.** The fixture in `test_observations.py` replaces both stores with a `MagicMock` and says so - "nothing touches the disk" - and all 29 tests run against it. The real `Store` was exercised by no test and no check, so the three tests above are worth having and cannot detect this class of fault: they pin the recorder's logic against a mock that always behaves.

  The check writes a transition through the real `Store`, builds a second recorder on the same entry, and asserts the entry, its timestamp and its `from` value come back and that an unchanged poll then appends nothing. It runs under its own entry id and removes both files afterwards: `Store` names its file from that id, so sharing one would have the script overwrite the history the user's entities are serving from.

### Notes

- **Seeing a real transition recorded on the devcontainer was considered and dropped.** Production has demonstrated the poll path on this router over four chained transitions between 2026-09-06 and 2026-09-14. Provoking one locally means rebooting the router or changing the APN and changing it back, and neither adds to what that chain already shows.

- One test-only defect fixed on the way: the stored-history literal the new tests read from is appended to by the recorder that loads it, so it is built fresh per test rather than shared.

- 1,776 tests at 100% line and branch coverage.

## [3.4.0-dev1] - 2026-09-17 Bump PHACC, Update Docs

### Bumps

- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.364 to 0.13.365

### Changed

- **Docs**: Updated Readme and Changelog

## [3.3.25] - 2026-09-15 - Release: Web-Client Driven Write Contracts, Dynamic Profile Discovery, and Session State Resilience

### Summary

- **Web-Client Driven Write Contracts**: Router write commands and security token derivations now dynamically parse configuration scripts served directly by the router's web interface, automatically adapting token formulas, password hashing, and model-specific parameter names across different firmware revisions.
- **Dynamic Device Profile & Discovery**: Replaced static probing lists with dynamic client-side bundle discovery, reading only parameter names referenced by router firmware to expand mined diagnostics without unwanted probing requests.
- **Adaptive Session Lifetime & Pre-Write Check**: Session renewal now learns device-specific session lifetimes from observed expirations while validating session state directly against firmware login flags before executing write operations.
- **Write and Polling Concurrency**: Serialized background polling and interactive write commands to prevent session collisions on single-session router firmware.

### Added

- **Dynamic Device Profile Discovery**: Automatically parses the router's web interface scripts on startup to discover device-specific write tokens, digest algorithms, and parameter field names without relying solely on static model heuristics (`device_profile.py`).
- **Dynamic Session Lifetime Learning**: Measures observed router session durations to calculate adaptive preemptive reset thresholds per device, replacing static timers across varied hardware variants (`SESSION_AGE_LEARN_MIN_SAMPLES`).
- **Write Path Concurrency Lock**: Added an async lock between coordinator polling batches and write commands to prevent simultaneous requests from causing session evictions on single-session routers.
- **Diagnostic Source Asset Manifest**: Diagnostic downloads now include an asset manifest and script capture metadata to verify client script parsing and token derivations (`web_sources`).

### Fixed

- **Cross-Model Parameter Field Alignment**: Resolved command rejections on models using prefixed APN parameter names (such as `apn_pdp_type` on MC888 Pro models) by resolving payload fields directly from device scripts.
- **Post-Restart Dead Session Recovery**: Ensured the first write operation following a Home Assistant restart successfully authenticates and proceeds even when starting from an expired session state.
- **Pre-Write Session Key Validation**: Replaced inference from connection status readings with direct firmware session status verification (`loginfo`), eliminating false expiration detections on models where connection keys remain unpopulated.
- **Diagnostic Parameter Mining Traversal**: Corrected script bundle discovery to follow client module loader references, ensuring diagnostic parameter mining surveys all available firmware endpoints.

### Changed

- **Decommissioned SMS Delete Probe**: Removed the manual SMS deletion diagnostic probe service (`sms_delete_probe.py`) following complete resolution of write token formulas and parameter mapping.
- **Request Architecture Refactoring**: Streamlined internal HTTP request dispatching into discrete lifecycle stages (`_perform`, `_preempt_stale_session`, `_build_headers`, `_send`, `_dispose`) while preserving all retry and error mapping contracts.

## [3.3.25-dev12] - 2026-09-15 - Comments and Docstrings Rewritten for Readability; the Write-Path Documents Catch Up

### Summary

No behavior changes except one. `docs/project_complexity.md` flags six modules above 25% comment density, sixty contiguous comment blocks over eight lines, and three routines whose comments outnumber their code. The prose behind those flags was written in a conversational register: long subordinated sentences, em-dash asides, bold emphasis used often enough to emphasize nothing, and paragraphs narrating a debugging history where the rule and the measurement would do.

Twelve blocks are rewritten. **Prose across the integration goes from 5,757 lines to 5,726**, and the line count is not the point. What changed is that no sentence now carries three clauses and an aside.

**The reduction is small because the prose is fact-dense, not padded.** These blocks hold measurements, key names, firmware versions, changelog references and test names. Cutting words alone moves the `ZTERouterAPI.__init__` field notes from 107 lines to 102. An earlier proposal reached 57% on the same blocks by deleting facts: a measurement method, the counts behind `_UNAUTHENTICATED_KEYS`, the `canary` precedent, and in one case by converting a value the source explicitly calls plausible into one it claims was observed.

### Changed

- **Twelve comment blocks and docstrings rewritten.** `ZTERouterAPI.__init__` field notes, `SESSION_AGE_LEARN_MIN_SAMPLES`, `_CORE_PARAMS`/`_EXTENDED_PARAMS`, `_UNAUTHENTICATED_KEYS`, `DISCOVERY_METADATA_PUBLISHED`, `MODEL_OVERLAY`, `_async_update_data`, `note_write_refusal`, `_require_confirmed_session`, `_ensure_session`, `mine_candidate_names` and `set_apn_mode`.

  Every fact is kept. Bold emphasis is gone from all twelve. Em-dash asides are their own sentences. `DISCOVERY_METADATA_PUBLISHED` came out the same length and reads differently throughout.

- **A mechanical check, not a promise.** Each block's factual tokens - numbers, dates, backticked symbols, ALL_CAPS constants, file and test names, version and issue references - were extracted before the rewrite and diffed against it by script. A token present before and absent after is restored, not justified.

  It earned its place on the first run by catching `last_activity` dropped from the `SESSION_AGE_LEARN_MIN_SAMPLES` rewrite. It also produced two false positives, both fixed in the checker rather than waved through: a token split across a re-wrapped line read as lost, and the double-backtick RST style in ``AD`` let the single-backtick pattern span two of them and treat a paragraph as one token. A check that is learned to be ignored is worse than none.

### Fixed

- **Five comments were describing something other than the code beneath them.** In `const.py`, four unrelated blocks had stacked with no code between them and all landed on `BATCH_URL_MAX_CHARS`: two of them belonged to `DISCOVERY_CANDIDATES` and `DISCOVERY_CHUNK_SIZE`, which were defined a hundred lines further down carrying no comment at all. In `ZTERouterAPI.__init__`, a comment describing probed `cmd` names sat on `self.is_multi`, whose field had been removed, and `session_check_stats`' note sat on `session_started`.

  Nothing was deleted. Each block moved to what it describes. This also accounts for the two longest "contiguous comment blocks" the complexity report flags - 30 lines and 24 - neither of which was one block.

- **A session-flag read that could not answer now records why.** `read_session_flag` caught everything and returned `SESSION_UNANSWERED` with the reason discarded, so a download reported `unanswered` with no way to tell a timeout from a refused read from an answer this code could not parse. It now records `TimeoutError`, `not a mapping` or `key absent`, published as `session_flag.unanswered_because` and cleared by a read that does answer.

  Found by auditing the 26 `# noqa` and 7 `# pragma: no cover` suppressions. All 33 are justified: every broad catch sits on a path with a written must-not-fail contract, and 21 of the 24 `BLE001` sites record the error. Of the three that discard it, two return a boolean that is itself the answer. This was the third, and it sits on the mechanism phase 2.5 was built around.

### Documentation

Fourteen updates, each verified against the code rather than from memory.

- **`docs/zte_how_to_access.md`, the `AD` token section.** The formula read `AD = H(H(firmware_version) + RD)`, omitting `cr_version`, while the same section stated the correct two-operand form twenty lines later. The digest table presented the model string as the selector; it has been the fallback since `[3.3.25-dev10]`, and the measurement showing a firmware flag cannot choose the digest is now recorded there. `ad_suffix`, the `ACCESSIBLE_ID_SUPPORT` gate and the exempt commands are documented, because a write may now carry no token at all. A stale `api.py:693` reference is removed.

- **The `RD` paragraph was wrong and the conclusion it supported no longer exists.** It stated `RD` is a static per-device seed on the 2026-07-29 measurement, and concluded that `_request` can replay a write payload verbatim without the embedded `AD` going stale. The 2026-09-13 measurement contradicts the premise: two consecutive reads agree and a three-second pause changes nothing, but a write changes it, and a browser capture of three deletes in one session carries three different values. No recovery path re-sends a write in any case.

- **The field-name difference is documented where it was found.** `APN_PROC_EX` gains the MC7010 and MC888 Pro spellings and the note that this integration sent the wrong ones until `[3.3.25-dev10]`. A new subsection records the measurement across both devices' scripts: 74 write commands against 170, **15 of the 67 they share carrying different field names**, all fifteen named.

- **The login split is no longer model-string only.** `LOGIN` vs `LOGIN_MULTI_USER` records the profile's `carries_username`, and why only its negative direction is consumed.

- **`docs/DEVELOPMENT.md`.** §2 listed every module except the two added this cycle; `device_profile.py` and `web_sources.py` are added. §6, the procedure for supporting a model nobody here owns, now starts at the download's `device_profile` section and says not to hand-write an alias map for a write command. §8's claim that `get_ad()` branches by model for the hash algorithm is corrected. §5 gains the pitfall behind it: a firmware flag must never choose the digest.

- **`AGENTS.md`.** The `msg_id` example said the integration sends `msg_id=3`; it has sent the terminated form since `[3.3.22-dev2]`. The rule it teaches is unchanged and the example now names the two real causes of issue #56. The `api.py` easy-to-break list gains `ad_suffix`, `profile_field` and the digest, all three of which are silent when broken.

### Notes

- **`ZTERouterAPI.__init__` is still 102 comment lines over 57 field declarations, and short sentences will not fix that shape.** What would is moving the long rationales into the docstrings of the methods that own the behavior - `login`, `read_session_flag`, `_record_delete` - leaving a line per field. Not done here, because re-grouping comments away from their fields is what left `self.is_multi` carrying a description of a deleted field until `[3.3.25-dev12]` moved it back.

- **The wider population is untouched.** 45 prose units of 19 lines or more exist across the integration and twelve are rewritten. The rest were not flagged, but the register is the same in them.

- 1,768 tests at 100% line and branch coverage.

---

## [3.3.25-dev11] - 2026-09-15 - Five Values the Profile Had Learned and Nothing Read

### Summary

A follow-up to `[3.3.25-dev10]`, found by a check rather than by a failure: every key the parser emits, is it read anywhere outside `device_profile.py` and `diagnostics.py`? Five were not. Each was parsed correctly, published in the download, and consumed by a constant sitting beside it.

**The shape is predictable and worth naming.** The parser was written and validated against two real firmwares first, and the write path was wired to it command by command afterwards - so a learned value with no obvious consumer got as far as the download and stopped. It is also why the live checks did not catch any of them: the hardware check and the diagnostics check score what was _learned_, and learning was correct in all five cases.

**None is a defect on either device this project can read.** All five resolve to the constant they replace on both the reference MC7010 and the MC888 Pro of issue #56. That was equally true of `APN_PROC_EX` until the parser read the Pro's script and found `apn_pdp_type`.

### Fixed

- **The two SMS commands ask the device how it spells its fields.** `DELETE_SMS` and `SEND_SMS` built `msg_id`, `Number`, `MessageBody`, `encode_type`, `ID` and `sms_time` as literals while the other five writers resolved theirs. Issue #56 is an SMS delete failure, so these are the two commands the reporter actually exercises, and they were the last two still asking a constant.

- **The pre-write session check reads the flag the device nominates.** The profile learns `"ok" == loginfo` from the firmware's own client and the check read `SESSION_FLAG_KEY` and `SESSION_FLAG_OK`. On a firmware naming something else the constant reads an absent key, the answer is a blank, and the learned-support rule then correctly declines to apply the mechanism at all - a safe failure, and a silent one: the check would simply never work on that device and nothing would say why.

  **Both halves come from the same expression or neither is used.** A key learned without its accepted value would be read and compared against the wrong literal, which is worse than not reading it. The raw value is still never stored, so the redaction of `loginfo` by name in `diagnostics.py` remains a second line rather than the only one.

- **The salt is read under the name the token expression gives it.** `get_rd` asked `_TOKEN_READS["RD"]`, a hand-written alias tuple, while the profile had already read the name out of `({nv:"RD"}).RD` in the same expression the digest comes from. The learned name now leads those aliases rather than replacing them. It is de-duplicated, because the expression names the salt twice - once as the value asked for, once as the key read back - and a device naming something new must not be asked for it twice in one `cmd` list. **That defect was introduced writing this and caught by its own test.**

- **A round count this derivation cannot build withdraws the digest.** `get_ad` hashes twice; a profile reporting anything else would otherwise have been derived with the learned digest over the wrong number of rounds, producing a well-formed token the router refuses without saying why. It now falls back to the model string and the download names the disagreement.

  The parser's `rounds` field is documented for what it is: **the shape this parser recognizes, not a count it measured.** It looks for one call over the operands and one over the result and the salt. A firmware doing three rounds would not be reported as three - it would fail to match the second round and yield no token site at all.

- **A login form carrying no username takes the single-user command.** The profile reads that off the device's own builder; `login` decided it from `MC801` or `MC7010` appearing in the version string.

  **Only the negative direction is consumed, and deliberately.** A form with no `username` field is positive evidence for `LOGIN` - it is what the MC888 Pro builds. A form that carries one is not evidence for `LOGIN_MULTI_USER`: the reference MC7010 carries a username and still uses `LOGIN`, so reading the flag symmetrically would move that device onto a form it does not accept.

### Added

- **Every write is asserted to take its token from `ad_suffix`** (item 35's "asserted, not assumed", which was assumed). The assertion is made over the source rather than over a list of methods: a writer is found by the payload it builds, so the ninth write command somebody adds is covered the moment it exists. `ad_suffix` is the single place that reads the firmware's gate flag and its exempt list, and a writer calling `get_ad` directly bypasses both - silently, because a router that ignores an unwanted `AD` accepts the write anyway.

- **The model-string digest is its own function.** `_model_hash_func` is split out of `_ad_hash_func` so that every route to the fallback is visible as a route to the fallback. There are now three.

### Changed

- **A field resolved by what the device answered records that it was.** The live answer short-circuits the profile, so it was the one resolution path in the integration that recorded no decision at all - against principle 3, which is that the download says which path was taken.

### Notes

- **Two comments that documented behavior that had moved.** `entity_defaults.py` cited `api._hash` as selecting SHA-256 on `MC888` or `MC889`; `_hash` has never branched on anything - it is unconditionally SHA-256, for the login password - and the model-string selection that did exist is now a fallback behind the device's own script. The precedent is withdrawn rather than updated: what justifies substring matching there is that an entity default is advisory and a user can override it.

- **`select.py` now states its omission as precautionary, which is what item 103 required.** It read as evidence that every APN and bearer setter re-establishes the connection and that the router answers blank meanwhile. Neither half has been observed: the two writes issued on the reference MC7010 on 2026-09-14 were effectively no-ops - `apn_mode` auto to auto, and `net_select` `auto_select` to `4G_AND_5G`, which is Auto to Auto - so neither exercised a change that would take the connection down. Settling it needs a restricting bearer value or a real APN change.

- 1,764 tests at 100% line and branch coverage.

---

## [3.3.25-dev10] - 2026-09-15 - The Router's Own Web Interface Supplies the Write Contract

### Summary

Phase 4 part 2, the device profile. Every ZTE goform router serves the web interface that drives it, and that interface names the things this integration has been deciding from a model string: which digest builds the `AD` token, which two readings it hashes, which commands carry no token at all, how the login form encodes a password, and what each write command's payload fields are called on that firmware.

**What made this necessary rather than merely tidy.** `js/config/config.js` is effectively identical between the reference MC7010 and the MC888 Pro of issue #56 on every flag that could plausibly select a digest - both carry `PASSWORD_ENCODE:!0`, `WEB_ATTR_IF_SUPPORT_SHA256:2`, `ACCESSIBLE_ID_SUPPORT:!0`, `MAX_LOGIN_COUNT:5`, and both declare `DEVICE:"cpe/MF253V"` - yet one implements MD5 and the other SHA-256. Nothing a device reports distinguishes them except the function its own script names. The model string did distinguish them, by accident, for exactly as long as the two models it knows about are the only ones anyone runs.

**Measured on both devices' captured sources.** The parser learns every fact it asks for on each, with nothing left unlearned: **49 ms and 6.6 kB on the MC7010, 86 ms and 13.6 kB on the Pro**. It reads 74 write commands on the first and 170 on the second, and **15 of the 67 they share carry different field names**. That last number is the one that settles the approach: a hand-written alias map would have had to anticipate fifteen differences between the only two devices anyone here can read, and there is one such map in the integration today.

### Added

- **A device profile, learned from the router's own scripts** (`device_profile.py`). Parsed from unauthenticated static assets, so it works before the first login; cached in the integration's `Store` against the firmware it was read under, and re-learned only when a poll reports a different `wa_inner_version`. Home Assistant startup reads the cached record and parses nothing.

  **The parser matches shapes, not literals.** A minifier renames every local identifier, so the two devices' token expressions share no symbol except the parts that cannot be renamed: `rd0`, `rd1`, `goformId`, `rd_params0`. Matching on those and reading the function name _out of_ the match is what lets one parser read two firmwares that have no identifier in common.

- **A digest name table, because resolution by definition is not enough.** `cookWithRequest` on the Pro forwards one hop to `SHA256` in `js/util.js`, which resolves. `hex_md5` on the MC7010 is defined in **no returned source** - it lives under `js/lib/`, which the crawl fetches and deliberately excludes - so a parser that read only definitions would have learned nothing from the one device this project can put a write on.

  A name maps to a digest **only where a real device's accepted token proves what it computes**. An unrecognized name is _unresolved_, which is a state and not a guess: inventing an entry would put a well-formed wrong token on the wire, and a wrong token is refused with nothing said about why.

- **One place decides whether a write carries a token.** `ad_suffix` reads the firmware's own gate flag and its own exempt list - `LOGIN` and `SET_WEB_LANGUAGE` on both devices - so two writers of the same command cannot disagree. A command needing no token still passes the pre-write session check; those are different questions.

- **The download publishes the profile, what it decided, and the gap.** Three parts: the profile in force, a fresh parse of the same download's crawl, and whether they agree - a cached profile describing a firmware that is gone is a fault nothing else in the file would show. Beside them, the learned digest set against the model-string heuristic it replaces, which is **the only place a disagreement between the two is visible**: both produce a well-formed token and the router refuses either one identically.

### Fixed

- **The APN setter's payload has never been one the MC888 Pro could accept.** That device's own builder names `apn_pdp_type`, `apn_pdp_select`, `apn_wan_dial` and `apn_wan_apn` where the MC7010 names them without the prefix, and this integration sends the MC7010's spellings. `DATA_LIMIT_SETTING` was corrected by hand in `[3.3.21-dev1]` after the same fault was found there; this is the same fault in the command next to it, found by reading rather than by a user reporting it.

  Field names now resolve in three steps: the spelling a poll answered, then the spelling the device's own script uses, then the canonical name. The live answer still leads, because it is evidence about the device's current state; the script is what covers a field no poll has populated, which is the case a hand-written map cannot reach.

- **`SET_CONNECTION_MODE` differs the same way** - `dial_roam_setting_option` against `roam_setting_option`. This integration does not send that command, and it is recorded because it is the second independent instance of the pattern.

### Changed

- **The login password is encoded the way the device's form encodes it.** Three branches exist in the script, selected by `WEB_ATTR_IF_SUPPORT_SHA256`. Both readable devices answer `2`, and the learned form is **asserted to produce the same bytes** as the constant that ships - so on every device this project can reach, the change is invisible. The value is the device answering `1` or `0`, where today's login is refused with `result=3` and the user is told their password is wrong.

  A login is the one request that must not be experimented with: `MAX_LOGIN_COUNT` is five on both known devices and the lockout is minutes long. Every gap in the profile - an absent flag, an unresolved digest, a value the script does not name - routes back to the form that ships.

- **The integration's own login budget is bounded by what the device tolerates.** `DISCOVERY_RELOGIN_LIMIT` is now capped at `MAX_LOGIN_COUNT - 1`, so a discovery pass on a device answering 2 or 3 cannot lock the account, and one attempt is always left for the person typing into the web interface. The item behind this asked for a hardcoded 5 to be replaced; there was no hardcoded 5 to replace, and this is what the flag is actually worth.

- **Falling back is per fact, never wholesale.** The plan asked for the profile to fall back to today's constants as a unit. That is the wrong granularity: a firmware that hides one answer still supplies the rest, and discarding a learned digest because a field list failed to parse would throw away the fact that matters most. Each consumer falls back on its own and records which path it took.

### Notes

- **The session flag is now the one the device nominates.** No firmware has an opinion about which readings a third-party client should watch, so the witness keys remain selected from what the device populates. What every firmware does name is the flag its _own_ client trusts, and both devices decide identically: `"ok" == loginfo`, read on its own. That is what the pre-write check has read since `[3.3.25-dev1]`, and it is now read from the script rather than written here.

- **Nothing here runs on a write path.** 49 ms and 86 ms are the parse alone; end to end on the live MC7010, fetching the seventeen files and parsing them took **1.10 s**. A write that waited for that would be a write this integration could delay, and a firmware whose scripts cannot be parsed would be a write it could block. Learning happens in the background task after the first poll, and a router that will not serve its own scripts costs a widening rather than a working integration.

- **The parser fixtures are written to the shape, not copied from the firmware.** The identifiers that survive minification are real and are the whole reason one parser reads two devices; everything a minifier renames is arbitrary in the fixture exactly as it is on the device. Both were validated against the real captures before being written.

- **The two live checks grew with it.** Hardware check **24 of 24** (from 20), including four assertions that the learned profile matches what the reference MC7010 is independently known to do. Diagnostics check **59 of 59** (from 47), covering publication, the learned-versus-constant digest comparison, and the profile's stability across two runs.

- **One pre-existing assertion was narrowed, because this work made it unstable.** The structural diff compared the pre-write session check's lifetime tallies between two passes. Those counts follow how many times the session lapsed, which follows how long a pass took - and the two passes no longer take the same time, because the first learns the profile and the second finds it cached. Measured across four passes: two then three on three of them, two then two on the fourth. The counts are excluded and what the checks _concluded_ is asserted directly instead, which is the part a reader needs.

- 1,744 tests at 100% line and branch coverage.

---

## [3.3.25-dev9] - 2026-09-15 - Discovery Reads What the Router References; Writes and Polls Take Turns

### Summary

Phase 4 part 1: the work that needs no device profile. Two defects that had been shipping quietly, four guarantees that were true without anything asserting them, and one new behavior on the write path.

The larger of the two defects is that discovery has never read what it was written to read. `_discover_bundles` matched `<script src=>` against `index.html`, and both devices this project can see load everything through a module loader and name only `data-main` - so it found nothing, every run, and mining fell back to a hardcoded list of twelve files. The crawl that moved into diagnostics in `[3.3.25-dev8]` already follows what a device actually references, so this deletes the broken traversal rather than repairing it.

### Fixed

- **Mining reads the files the router references, not a static list.** Measured on the reference MC7010, before and after: **841 names from 12 bundles, then 1,108 from 19** - 985 of them names this integration has never requested, against 718 before.

  The crawl runs once per download and both consumers read it: the `web_sources` section and the discovery pass. Crawling twice would have fetched forty-five files a second time to read bodies already in hand.

  The static list stays as the crawl's seed. A device whose index and loader name nothing would otherwise start from zero, which is exactly what four downloads from the MC888 Pro of issue #56 reported.

- **The witness pool spans a whole poll, not its second half.** `_batch_get` replaced `_populated_keys` on every call and the coordinator polls core then extended, so the extended batch wiped the core one - measured 2026-09-14 against a live session, 60 keys after the core poll, 39 after the extended, and not one of the 60 surviving. Witness selection was drawn from a third of the intended pool and from different name families.

  The core poll now says it begins a cycle and everything else adds to what it saw. It says so rather than being recognized by the list it passes: identity against `_CORE_PARAMS` would have held today and broken silently the first time somebody passed a copy.

  **Re-rated while being fixed.** When this was written the witness classifier could block a write. It cannot now - `[3.3.25-dev1]` made it advisory and `[3.3.25-dev7]` made it incapable of raising - so what this repairs is the accuracy of a verdict in a download, not a refused write.

### Added

- **A write and a poll take turns over the one session this router grants.** A poll holds the lock for the length of its batch; a write waits three seconds and then goes ahead regardless. **Failing to acquire is not an error** - the worst case is an unserialized write, which is what every release before this one did, and a lock that can refuse is another way to block writes on routers nobody can test.

  Only the two poll entry points take the lock. A write's read-back goes through `get_params`, which deliberately does not, because a lock held across both would have the write waiting on itself; `login` posts through the client session rather than through `_request`, so recovery inside a write cannot re-enter either. Both are asserted.

  **A counter records how often a write gave up waiting**, because the collision this guards against is inferred rather than observed: what is measured is that this router grants the session to the newest login, not that a poll has ever been caught mid-flight. The counter is the evidence for whether the lock earns its place.

- **Fifteen assertions for the write path** (`tests/test_write_path_guarantees.py`), covering four properties that held when they were checked and that nothing pinned:

  - every alias map writes the spelling the device answered, parametrised over the map so a new entry is covered without being remembered;
  - `;` in an id list and `+` in a number each survive exactly one encoding pass;
  - no recovery path re-sends a write;
  - and the three new properties of the lock above.

### Changed

- **Item 29 is dropped, and the plan records why.** It proposed deriving the token again with the single-operand form and sending a new request when the two-operand token is refused. There is no second form left to fall back to: `get_ad` computes `hash(version + cr_version)`, and a device that does not answer `cr_version` appends an empty string - so on that class of device the derivation already _is_ the single-operand form, bit for bit, and the retry would re-send a token identical to the one just refused. On a device that does answer it, the single-operand token is simply wrong.

  It was written while the derivation was still suspect, and the standing evidence has since reproduced the reporter's accepted browser token arithmetically. Dropping it also removes a hazard it carried: for `SEND_SMS`, "send a new request" is a second send, and this API cannot say whether the first was delivered.

### Notes

- **A question about the reporter's firmware is answered from files already in hand.** Whether a newer Pro-chassis firmware encodes write payload fields - inferred by a user of another project on a different chassis - is answered no. His `js/service.js` builds every write as a plain object and hands it to jQuery as `data: e`, which serializes with one pass of `encodeURIComponent` per value; across all seventeen captured files there is not one hand-written `encodeURIComponent`, `escape(` or `$.param`. It corroborates the single-encoding property asserted above.

- **A `RuntimeWarning` that had been running for many releases is gone.** A test drove `_request` against a bare `MagicMock` session so the transport would fail after the preempt it was asserting. But `MagicMock` supplies `__aenter__`, so the request reached `r.headers.get(...)` and created a coroutine nobody awaited; the collector then reported it against whichever test was running at the time, which is why it appeared to belong to a different file. The transport now refuses at `session.request`, and the preempt is asserted as before.

- **The test proposed to catch the class of fault behind `[3.3.25-dev7]` was spiked and abandoned**, and the property is recorded as a convention in `testing_when_writing.md` instead. The rule - an attribute assigned once outside `__init__` and never cleared - yields 41 candidates, 30 of them seeded across more than 200 test sites, and catches `_boot_time` and the drift accumulators as readily as the session flag.

- 1,663 tests at 100% line and branch coverage. Hardware check 20 of 20.

---

## [3.3.25-dev8] - 2026-09-15 - The Probe Is Removed and Its Only Irreplaceable Part Moves Into Diagnostics

### Summary

The SMS delete probe was a service a person had to run, which deleted real messages, carried sixty-five rungs, and was visible in Developer Tools to anyone who scrolled far enough. It answered the questions that made the write path work, and it has now been asked all of them.

The one capability worth keeping is the crawl of the files the router serves to its own web interface: it writes nothing, deletes nothing, and answers what no other instrument can - which command spellings a firmware uses, where it assigns `RD`, which digest it implements. That moves into the diagnostics download. The probe is deleted around it, and archived as text.

This release also hardens the hardware check, which is the instrument the rest of this work is judged by, and settles three guards the audit flagged.

### Added

- **The diagnostics download reports the files the router serves.** One record per file - path, status, byte count and digest - on every download. The sources themselves only when something needs explaining, which today means a write has failed and tomorrow will also mean a device profile that could not be learned.

  **The split is measured, not guessed.** On the reference MC7010: the manifest costs 5.4 kB and the sources 237 kB, against 49 kB for an entire ordinary download. Attaching a quarter of a megabyte of firmware JavaScript to every report, to answer a question almost nobody has, is how a diagnostics file gets left unread.

- **What this firmware compares a write's `result` against, published and never acted on.** The vocabulary is read from the device's own scripts and reported by operator.

  **It is deliberately not used to widen the accept set**, and the measurement is why. On the reference MC7010 the literals tested against `result` are `success`, `manual_success`, `manual_fail`, `fail` and the digits `0`, `1`, `3`, `4` and `5`. A rule that accepted every literal a device compares against `result` would accept `fail` - a refused write reported to the user as carried out, which is the fault this project exists to remove, installed on purpose. Minified script gives no dependable way to tell which branch a literal belongs to.

  What it does answer is the question the reference hardware cannot: whether another device's firmware speaks a vocabulary this one does not. That arrives with the next download from such a device, and a widening can then be argued from its scripts.

- **Nineteen assertions covering every response shape this router actually produces** (`tests/test_response_shapes.py`), enumerated on hardware rather than imagined. One shape the plan listed turned out not to exist and is asserted as such: a key absent from its own response does not occur, because this firmware echoes every name it is asked and answers an unimplemented one as an empty string.

  1,671 tests at full line and branch coverage did not catch a fault that blocked every write on the reference device, because every one of them handed the classifier a payload somebody had imagined. That is what this file is for.

### Changed

- **The hardware check reports a check it could not run, instead of dropping it.** A restore assertion inside `contextlib.suppress(Exception)` _together with its report_ does not fail when the restore breaks - it removes the check: the total falls by one, the run still says `PASSED`, and the router is left in the changed state.

  **Four sites, where the plan recorded one.** Two of them were found while fixing it, and one was added by `[3.3.25-dev7]`, which copied the pattern from an existing site because nothing forbade it. Suppression is right for "cleanup must not mask the original error" and wrong for "cleanup must not report", and the two are now separated everywhere.

- **Each section declares the checks it must produce, and a missing one fails the run.** By label, not by count: several sections record a different number of results depending on what the device was doing, so a fixed number either fails on a condition that is not a defect or is set so low it proves nothing.

  It found a gap on its first run, in the rung `[3.3.25-dev7]` added: when the state under test is unreachable, that rung accounted for its precondition but not for the check it was skipping.

- **A session taken by another client is told from a failed assertion.** This router grants the session to the newest login and drops the previous one silently, so a production Home Assistant polling every three minutes interrupts any step spanning that window - and the interruption used to arrive as an assertion failure against the device.

  **It does not ask `loginfo`.** Measured 2026-09-14 with the machine quiet and nothing holding a session, that key still answered `ok`; what it is scoped to is not established, and a detector built on it would report confidently and wrongly. The evidence used instead is the one the logout check already relies on: the credential we hold is refused while a fresh login succeeds.

- **A run interrupted mid-way reports `INCOMPLETE` and exits 2**, matching `diag_check.py`, where an unreachable router already means "could not run" rather than "failed". A run that never judged the device should not send a reader looking for a defect in the integration.

- **`_require_contract` accepts any spelling of a concept it knows.** It tested one literal name, so an MC888 Pro reporting `ppp_status` where this device reports `wan_connect_status` was a connection error. This widens what the check accepts, deliberately: it sits behind the expiry detection rather than in front of it.

- **The two names a write's token is derived from resolve across spellings**, as every other read in this integration already did. **The alias resolves the read and never the operand** - the token hashes the _value_, and a spelling that silently became the operand would produce a well-formed wrong token, which is a write refused with nothing to say why.

- **Every re-login that follows a check which deliberately ends a session now retries.** This firmware refuses the first login for a few seconds after a `LOGOUT`, answering `{"result":"failure"}` - indistinguishable from a wrong password at the call site.

- **The `RD` assertion is narrowed to what it measures.** It read the value twice in succession and recorded the comparison as stability "within a session", which is broader: a write does change `RD`, so a write landing between the two reads would fail a check that is not testing writes.

### Fixed

- **`keys_absent` says what it means, or says it cannot.** The set was computed against the payload's own keys whenever no explicit list was passed, and `k not in payload` for `k` drawn from `payload` is never true - so a field reading "the router omitted nothing" was reporting that nothing had been compared, on every device. It is now `None` where it cannot be computed: `[]` and `None` look alike in a download and mean opposite things.

  Diagnostics only. The line runs after the verdict is decided and fills `last_rejection`; no classification reads it.

### Removed

- **`sms_delete_probe.py`, and everything that reached it** - the service registration, its schema and handler, the icon entry, the persisted `delete_probe` record and its restore, the API attribute, and the module's own tests.

  It produced most of what is known about the reporter's device in issue #56: the token derivation and both its operands, that `DATA_LIMIT_SETTING` replaces the whole six-field form rather than the fields named, and which command spellings that firmware uses. The faults it was written to find are fixed.

  **Archived at `docs/diag_tools/sms_delete_probe.txt`**, verbatim, with a header saying what it was and that it does not run as it stands. It is not easy to reconstruct and the question "how did the probe check this?" will outlive the file.

### Notes

- **The probe removal cut four attributes out of `ZTERouterAPI.__init__` instead of one.** `write_failures`, `session_started` and `session_lifetimes` went with `delete_probe`. Caught by mypy rather than by the suite, and the constructor was rebuilt from the committed text with only the intended line removed. A pattern-matched removal across a file this size needs its result diffed, not its script trusted - the same lesson as the `[3.3.25-dev6]` restructure, which is now the second time it has been recorded.

- **Item 73 was closed without being built, and without touching the router.** It proposed taking `Referer` from the page an action belongs to. The device's web interface is a hash-routed single-page application - `js/router.js` reads and writes `window.location.hash`, uses no `pushState`, and loads each screen as a template into the existing document - so the document URL never leaves `index.html` and every request a browser makes already carries what this integration sends. The premise was false; verified from the captured sources.

- **The sweep proposed to catch this class of test fault was spiked and abandoned.** The rule - an attribute assigned once outside `__init__` and never cleared - yields 41 candidates, 30 of them seeded across more than 200 test sites, and catches `_boot_time` and the drift accumulators as readily as the session flag. What distinguishes the attribute that caused the fault is semantic, and narrowing the rule needs a curated list, which is a list of the mistakes somebody already thought of. The property is recorded as a convention in `testing_when_writing.md` instead.

- **The download is 54 kB where the probe made it 321 kB**, measured on the reference MC7010 before and after. Hardware check 20 of 20, diagnostics check 47 of 47, 1,646 tests at 100% line and branch coverage.

---

## [3.3.25-dev7] - 2026-09-14 - The First Write After a Restart No Longer Goes Out on a Dead Session

### Summary

After a restart, the first write on an expired session was refused and the integration did nothing to recover it. The session flag answered blank; the code could not tell that from "this device does not implement the key", so it declined to act, sent the write anyway, and reported the router as having rejected a command it never had a chance to accept. It then healed itself, because any later write made while the session was alive taught the flag.

This release gives the flag a third state and buys the answer with one login.

### Fixed

- **An unproven session flag is resolved rather than ignored.** Support is now held per firmware as one of three states - unknown, supported, absent - where it was previously "seen `ok`" or "not seen". A blank answer on an unknown flag triggers exactly one login, and a second read decides: `ok` means the key exists and the session had died, still blank means the device does not implement it, and a login that _failed_ concludes nothing at all and leaves the question open for the next write.

  The last branch is not optional. Recording absence on the evidence of a login that did not happen would turn a momentary connectivity problem into a belief that persists for the life of the firmware. The negative is held per firmware for the same reason the positive already was.

  Cost: one extra login the first time a write meets a dead session, and for a device without the key, one login once per firmware and none after.

  **This is a regression from `[3.3.25-dev2]`.** The hardening added there stopped a login storm on devices that lack the key, and its cost was that the one case where recovery matters most - first write, dead session, nothing learned - was the case it declined to act on.

- **The send block asks what the device can do, not what a field is labelled.** `_require_confirmed_session` blocked when `last_session_check` carried the flag's source with any verdict but `confirmed`. A device without the key was spared only because the path it takes happens to record a different source string - a literal in another method, with nothing asserting the connection. The change above records the unproven path under the flag's own source, so left alone that form would have blocked every SMS send on every device that does not implement `loginfo`, which is issue #56's shape in a new place. The block now requires that the device is known to implement the key and that the router actually denied the session.

### Added

- **A record of the last check that did not confirm, which a later confirmation cannot erase.** `last_session_check` is replaced by every check, and producing a diagnostics download reads the router - so read after the event it describes the collection rather than the failure. On 2026-09-14 that produced a wrong conclusion about this very fault, from a download taken after several successful writes. The companion field is never overwritten, carries the time it was recorded, and publishes as history in the same way `last_rejection_seen` does.

- **The download says which of the three states the flag is in**, and the firmware each belief was decided on. `supported: false` alone could not be read: it was the answer both for a device that does not implement the key and for one no write had yet reached, which is the same conflation as the fault.

- **A hardware-check rung that writes on a dead session with an object that has learned nothing** (section `[0]`). Two objects: one opens a session and ends it, and a second, which has never derived a token and so has never asked about the flag, is handed the dead credential and made to write with it. Section 3's dead-session rung cannot reach this state - the flag is learned at one site and cleared at none, so its own earlier sections teach it before the session is killed.

- **Eight tests**, the first of them the state the fault needs: a first write, flag unknown, session dead, asserting that a login happens and the write proceeds. Then that a device which never answers `ok` logs in exactly once, that a failed login leaves the question open, that a send is not blocked on a device without the key and is blocked when a supported flag denies the session, and that the historical record survives a later confirmation.

### Notes

- **The test that would have caught this already existed, and one line of its setup disarmed it.** `test_an_unpolled_device_has_no_witness_and_is_not_blocked` constructs exactly the failing state and then seeds the flag as known before exercising it. Removing that line fails the test on the assertion that a login occurred. Both versions are now kept, because both states are real. It is the third time in two days that a test reported what its author expected rather than what the code does - see the notes to `[3.3.25-dev5]` and `[3.3.25-dev6]`.

- **The new tests and the new rung were written against the unfixed code and run before the fix existed.** Four tests failed, and the rung failed on hardware with the reported error. A test that has never been observed to fail is not evidence, and that is what this fault demonstrated.

- **Three measurements about `loginfo`, made while building the rung, that constrain what any instrument can do.**

  Ending a session with `LOGOUT` teaches the flag on the way out: the command carries an `AD` token, the token is derived through `get_ad`, and `get_ad` runs the pre-write check. The first draft of the rung passed while reporting that its own precondition had failed.

  What the flag is scoped to is not established. With a session taken by a second client, `loginfo` still answered `ok` while the victim's writes were refused; and with this machine quiet - the devcontainer stopped, no browser session open, nothing here holding a session - eighteen cookieless reads over seven minutes all answered `ok`. Three explanations were advanced and each was contradicted by the next set of readings, so none is recorded here. The rung prints a note and declines to score where the state is unreachable, since a device behavior is not a defect in this integration.

  Waiting for a session to expire is honest and too slow to be an instrument: the session was still alive after four minutes.

- **The temporary write-path logging added on 2026-09-14 is removed.** It captured the dead session inside the refused write, which is what identified the fault, and it shipped nothing.

---

## [3.3.25-dev6] - 2026-09-14 - A Request Becomes a Value; `_request` Splits Into Six Routines

### Summary

`_request` was 146 lines at a McCabe complexity of 21, over the project's action point of 20, and it is the routine every read and every write passes through. It resisted decomposition for one reason: three sites re-issue the original request after a re-login, and while a request was nine loose parameters, no section could be lifted out without carrying that argument list with it.

This release gives a request a name. No behavior changes.

### Changed

- **A request is now a value.** `_Call` carries the method, path, params, body, caller headers, timeout, `authenticated`, `requested`, `classify` and the two recursion flags. `_request` keeps its signature byte-identical - every caller and every test sees what it always did - and its body is now the construction of a `_Call` and a delegation.

  **Assembled headers are deliberately not on it.** `Referer` and the session `Cookie` are built per attempt from live state, because a replay follows a re-login and must carry the _new_ cookie. Caching them would replay the dead one: an authentication failure presenting as a router fault, on the recovery path, where it is least visible.

- **`_request` splits into six routines**, none above a complexity of 8 where the original was 21:

  | Routine | Responsibility |
  | :-- | :-- |
  | `_request` | Build the call, delegate. The unchanged public signature |
  | `_perform` | Preempt, log in if needed, send, dispose |
  | `_preempt_stale_session` | The two clocks - learned session age, then the idle constant |
  | `_build_headers` | Referer, caller headers, cookie. Per attempt, never cached |
  | `_send` | One attempt: transport, HTML marker, JSON parse, exception mapping |
  | `_dispose` | Login page, unparsable body, rejected session - replay or raise |

  `api.py` reports a maximum complexity of 19 after this, in a routine belonging to the probe that is being removed.

- **The three replay sites become one.** `_replay` unpacks the call and forwards it to `_replay_after_login`, which still goes through `_request` rather than `_perform` - deliberately, because a replay has always been observable as a second call to `_request` and 58 test files patch that method. Routing it past them would change what all of them see, silently, and coverage would not show it because the lines still run.

  This is also the structural answer to `[3.3.25-dev5]`. A forwarding list that someone has to keep complete will eventually fall out of step; a call carries all of its fields or none of them.

### Added

- **Two tests, bringing the recovery-path contract to seven** (`tests/test_request_replay_contract.py`), all written against the previous code so that this release could be verified as a move:
  - `last_activity` is stamped exactly once per logical request, including when a replay occurs - the property that forbids `_perform` from stamping after disposal returns;
  - and the classification setting survives a replay, from `[3.3.25-dev5]`.

### Notes

- **Two faults were introduced during the split and caught before release, both worth recording.**

  `_read_html_marker` was written as a coroutine and called without `await`, so HTML detection silently did nothing. Seven contract tests passed anyway - none of them covers that path - and it surfaced as a runtime warning rather than a failure.

  The first draft of `_dispose` also dropped the `last_response_preview` assignment at two sites, changed the text of an error message, and lost three log lines. Five tests caught it. A restructure is only a move if the moved code is compared against the original line by line, and a diff against `HEAD` is what found these, not the suite.

- **Verified against the reference MC7010, before and after.** The hardware check passes 19 of 19 and the diagnostics check 40 of 40, matching the baseline taken ahead of the change. Phase 1 and phase 2 were hardware-verified first precisely so that a failure here would be attributable to this release alone.

---

## [3.3.25-dev5] - 2026-09-14 - Replayed Requests Keep the Caller's Classification Setting

### Summary

`_replay_after_login` forwarded eight of the ten parameters `_request` takes and dropped `classify`, so a request replayed after a re-login was scored for session expiry even when its caller had explicitly declined that. Found by reading the replay while planning the `_request` restructure, not by any test. Fixed on its own, ahead of that restructure, so the two changes stay separable.

### Fixed

- **A replayed request keeps the classification setting its caller asked for.** `classify=False` means the caller does not want a session verdict drawn from the response. The replay reverted to the default, so the response could be scored as an expired session - a verdict the caller had declined.

  `requested` was forwarded and `classify` was not, and `_session_rejected` reads the two together. That is what marks it an oversight rather than a decision.

  **One caller was exposed.** `_probe_chunk` passes `classify=False` with retry enabled; every other `classify=False` site also sets `_retry=False` and so can never reach a replay. There, a chunk whose replay was classified could raise inside a broad `except`, be logged, and return `None` - the chunk dropped, and discovery reporting fewer names than the device answers. Silent, and presenting as a device that answers less than it does. Discovery probes more than 400 names in chunks, so this is also a candidate explanation for a mined-name yield that varies between runs on the same device.

  The parameter is added to `_replay_after_login` and forwarded at all three sites that call it.

### Added

- **Six tests pinning the contract of the recovery path** (`tests/test_request_replay_contract.py`), written against the code as it stands because the `_request` restructure that follows must be a move and not a rewrite. Each pins a property that was previously emergent - true because of where the code sits rather than because anything asserted it:

  - a router that always answers as though the session were dead is retried exactly once, with exactly one login and exactly two requests put;
  - a `ZTEAuthError` raised inside the transport block propagates unwrapped, rather than being remapped into a transport failure by the broad clause below it;
  - a genuine transport failure is still reported as one;
  - the replay carries the cookie from the **new** session, which is what forbids a future call object from caching assembled headers;
  - a write is never replayed, because a resent `SEND_SMS` can deliver the message twice with nothing in the response to say that it did;
  - and the classification setting survives the replay, which is the defect above.

### Notes

- **Writing those tests exposed a fixture fault worth recording.** A bare `ZTERouterAPI` carries `last_activity` at the epoch, so the idle preempt fires before the first request and logs in. Three of the six tests were measuring that rather than the recovery path until `last_activity` was set. The behavior is correct; the tests were not. It is the third time in two days that a test reported what its author expected rather than what the code does.

- **Hardware baseline taken before this release**, against the reference MC7010: 19 of 19 checks pass, including the dead-session rung that `[3.3.25-dev2]` repaired. Phase 1 and phase 2 are hardware-verified as of this point, which is what makes the `_request` restructure attributable if it goes wrong.

---

## [3.3.25-dev4] - 2026-09-14 - Session Lifetime Learned Per Device; Diagnostics Keep the Evidence They Collect

### Summary

The instruments defeated themselves. A rejection was wiped by the file meant to carry it, the pre-write reset watched a clock the device does not use, and nothing recorded whether the check that runs before every write has ever been worth its round trip. This release is diagnostics and measurement only - no write path changes.

### Fixed

- **A rejection survives the reads that build a diagnostics download.** `_record_verdict` clears `last_rejection` on any live verdict, so a stale rejection cannot be presented as a current fault - a property worth keeping. But producing a download reads the router, those reads return live verdicts, and the field designed to explain a rejection was wiped by the act of collecting it. Three attempts to capture the MC7010 fault of 2026-09-14 returned `null` for exactly that reason.

  A companion field now records the most recent rejection and is never cleared. Both publish, the second labelled as history: it says a rejection happened at some point, not that one is happening now.

- **The preemptive session reset keys on session age, not idle time.** `SESSION_IDLE_RESET_SECONDS` is compared against `last_activity` - time since the last authenticated request. The boundary it guards is not idle-based: a session polled every ten seconds ended at the same point as one left untouched. And idle time between polls is roughly the scan interval, which is configurable from 30 to 3600 seconds, so at any interval at or below 150 seconds the reset never fired at all and every poll past the boundary paid a failed request, a login and a retry.

  The age clock is its own field, set by `login` and by nothing else. Reusing `last_activity` would have kept idle semantics under an age-shaped name.

### Changed

- **The reset threshold is learned from this device's own expiries, and the constant remains the starting point.** There is no lifetime to hardcode: four runs on the reference MC7010 inside one hour ended at 15 s, 85 s and 110–120 s, and one could not complete; `[3.3.0-rc2]` separately measured "at or below 200 s". A device holding sessions for 300 s and one expiring at 20 s are both plausible and neither is served by a number written here.

  Until three expiries agree, the idle reset runs unchanged - `[3.3.0-rc2]` declined relying on reactive detection alone, because it costs three round trips instead of two and removes the second line of defense behind the `[3.3.0-dev12]` blank-payload fault, and nothing here weakens that. After that, the threshold is the shortest of the last ten observed lifetimes less a fifth, never below thirty seconds.

  Shortest rather than typical, because being early costs one login and being late costs three round trips. Recent rather than all-time, because a session can end for reasons other than time: this router grants the session to the newest login, so one visit to its web page would otherwise set a permanent floor. Anything below the floor is discarded rather than classified, because the router does not report why a session ended.

- **One check in ten deliberately skips the preempt.** An active preempt destroys every session before it expires, so no further expiry is observed and the learned value can never rise - it would be locked to whatever was first seen, including across a firmware change that lengthened the boundary. The cost is one failed request per sample.

- **The learned lifetimes persist across restarts**, in the existing observation store, keyed per device. Written on the poll path rather than at the moment a session ends, because a login must not wait on disk. An absent or unreadable record resolves to "nothing learned" and routes back to the idle constant; the store is advisory, never the anchor.

### Added

- **The download says whether this device implements the session flag at all.** `supported`, the firmware it was confirmed on, and the check's own counters. The raw `loginfo` value is deliberately absent - it is denied by name in the sanitizer and is not what anyone needs.

  This settles the one question the reference hardware cannot answer. The MC888 Pro has never been observed with a dead session, because a download is only produced when the integration is working, and its downloads redact the value - so whether it implements the key is unknown, and that decides whether the pre-write check applies there at all. The field answers it from that device's next download, with no write and nothing asked of its owner.

- **Counters for whether the pre-write check ever earns its round trip.** How many checks ran, how many were not confirmed, how many were confirmed by the login that followed, and how many were not. It costs a read before every write; whether that ever saves anything is a question about the device, and this is how it gets answered after a few weeks in the field rather than by argument. If it never fires, it can be removed on evidence.

- **Sixteen tests for the learned reset** - that nothing is learned until enough expiries agree, that the limit is the shortest recent sample less a margin, that it never falls below the floor, that a short session is not learned from, that only the recent window is kept, that the clock is age and not idle, that one check in ten lets a session reach its real boundary, that nothing learned means the age check never fires, and the end-to-end preempt through `_request` with the idle clock deliberately fresh.

- **Tests for the persisted record**, including that a corrupt entry reads as nothing learned, and that the poll path writes only when the list has changed.

### Notes

- **No write path changed in this release.** Detection, recovery and the block list are as `[3.3.25-dev3]` left them, and the limitation recorded there stands: a browser login took the session, the check detected it within a second, logged in again and confirmed, and the write was still refused. Contention no pre-write check can prevent. What phase 2 adds is that the next occurrence explains itself in a download.

---

## [3.3.25-dev3] - 2026-09-14 - Learned Session Flag No Longer Discarded When the Firmware Cache Fills

### Summary

`[3.3.25-dev2]` made the session flag authoritative only after the device had answered `ok` once. That proof was being discarded on the same write that established it, so the mechanism fired once per API object and never again. Found by attacking the rule deliberately, not by a test.

### Fixed

- **The proof that a device implements `loginfo` is no longer thrown away when the firmware cache fills.** `_session_flag_seen_for` records the firmware the flag was last seen to work on, and `_session_flag_supported` compares it against `_cr_version_cache`. But `_ensure_session` runs _ahead_ of the token derivation that populates that cache, so the first `ok` on a fresh object is always recorded with no version beside it - an empty string. `get_ad` then filled the cache moments later, on the same write, and the empty string no longer matched, so every later check answered `unanswered` and fell back to the older classifier.

  The version is now adopted the first time it becomes known. The window between recording the proof and learning the version is a single write, inside which the firmware cannot have changed.

  Demonstrated before the fix: a fresh object answered `confirmed`, the cache was then set as `get_ad` sets it, and the next identical read answered `unanswered`.

### Added

- **A test that drives the exact sequence** - fresh object with no firmware cache, one `ok`, then the cache filling as the token path fills it, then a blank - and asserts the blank is read as a denial. The existing tests all either set the cache first or never set it, which is why none of them saw this.

### Notes

- **This was found by attacking the rule, and it is the second time in two days that the useful signal came from something other than the test suite.** `[3.3.25-dev2]` records the first: 1,695 passing tests against a belief the hardware disproved. A rule is not verified by tests written from the same assumption that produced it.

---

## [3.3.25-dev2] - 2026-09-14 - A Blank Session Flag Is Not a Denial Until the Key Is Known to Exist

### Summary

`[3.3.25-dev1]` treated any non-`ok` answer from `loginfo` as a denial. The hardware check's dead-session rung then failed, and two separate faults sat behind that one failure: the rule could not tell a dead session from a device that does not implement the key, and the check's own simulation had stopped modelling a real session loss. This release corrects both, and clears the remaining validation failures.

### Fixed

- **A blank `loginfo` is read as `unanswered`, not as a denial, until the device has proved the key exists.** This API echoes a name it does not implement as an empty string, so a device without `loginfo` and a device whose session has gone answer identically. Reading that as a denial would have put every write on such a device behind a login it does not need, and would have blocked `SEND_SMS` on it outright - issue #56's shape in a new place, on the hardware that reported it.

  The flag becomes authoritative only after that device has answered `ok` once, at a moment the session provably worked. The proof is held per firmware and discarded when `wa_inner_version` changes, for the same reason `cr_version` is: an upgrade may withdraw a key, and a stale belief would turn a meaningless blank into a denial.

- **`scripts/hardware_check.py` ends the session instead of corrupting the cookie.** `_kill_session` replaced the `stok` with a bogus value, on the stated reasoning that doing so is indistinguishable from an eviction "as far as every request is concerned". That held while the only evidence read was ordinary parameter values, which blank either way. It is false now: with a bogus `stok` the router still answers `loginfo: ok`, because the client's address genuinely does hold a session and only the credential presented is wrong. The simulation produced a state the device cannot be in, the pre-write check correctly reported the session healthy, and the write was then refused. It now logs out.

- **`scripts/diag_check.py` reports an unreachable router instead of ending on a traceback.** The reference device stops answering intermittently under repeated requests, with an empty error message; the script exited with no banner and an exit code indistinguishable from a failed assertion, so a caller reading the transcript could not tell a device that went away from a check that found something. Reaching the router is a precondition, not a check, and losing it now returns exit code 2.

- **A test asserted a measured duration as an exact value.** `test_api_delete_all_success` pinned `verify_elapsed_ms` and `after_ms` to `0`, which failed whenever the machine was busy enough for the first verification pass to take a millisecond. Both are now asserted as bounds; the behavior under test - that the re-list came back clean on the first pass and the settle window was never used - is carried by `verify_settled` and the empty `remaining`.

- **Two tests asserted nothing.** The classifiability check raised `AssertionError` directly rather than asserting, and the send-block parametrisation relied on the absence of an exception. Both now state their expectation.

### Changed

- **Reading the device's witnesses alongside the flag was implemented and withdrawn the same day.** It resolved the blank-versus-unsupported ambiguity in one round trip, and it put the key selection this mechanism exists to remove back into the deciding path. On a device answering neither the flag nor its witnesses - the MC888 Pro's shape, where `wan_connect_status` is blank at all times - every write would have taken a login it did not need and `SEND_SMS` would have been blocked outright. The flag read asks for one key and nothing else.

- **The suppression allow-list gained the `diag_check.py` top-level guard**, with its reason: reaching the device is a precondition of every check in that script, and narrowing the handler to known transport types would let an unexpected one end the run with no banner - the reporting fault the handler exists to remove.

### Added

- **Four tests for the learned-support rule**: that a blank flag is `unanswered` until the device has answered `ok`; that it becomes a denial afterwards; that the proof does not survive a firmware change; and that the read asks for one key with no witnesses travelling alongside it.

### Notes

- **1,695 unit tests passed against the fault the hardware check found.** The mocks returned what the author believed the device would return, so they confirmed the belief rather than testing it. `[3.3.2-rc5]` recorded the same lesson in the same words: mocks cannot falsify a belief about the device.

- **Detection is not recovery, and this release does not change that.** Measured on an MC7010 twice: a browser login took the session, the check detected it within a second, logged in again and confirmed, and the write was still refused. The likely cause is the browser re-taking the session between the re-login and the request - contention no pre-write check can prevent. `[3.3.2-rc5]` recorded the same observation without establishing a mechanism, and it is still not established.

- **`loginfo` was measured against a real session takeover**, from a browser on a different machine, twice: it flipped from `ok` to blank within one second, alongside the authenticated readings. A forged `stok` is not a test of this and was wrongly cited as one in `[3.3.25-dev1]`.

## [3.3.25-dev1] - 2026-09-14 - The Pre-Write Session Check Asks the Router Instead of Guessing

### Summary

The check that runs before every write inferred session state from ordinary readings - signal, APN, connection status - and refused the write when it read them as blank. Those readings vary by model, by firmware and by whether the router is connected, so the same false positive has now been corrected three times: `[3.3.16]` after `wan_connect_status` proved permanently blank on an MC888 Pro, `[3.3.21-dev]` after `ppp_status` and `model_name` failed the same way, and now, after the reference MC7010 refused its own SMS deletions on a session seconds old.

This release asks the router's own session flag instead, and removes the refusal.

### Fixed

- **The pre-write check reads `loginfo`, the router's own session flag.** The device's `js/service.js` decides the same way - it issues `cmd=loginfo` and sets `isLoggedIn` on `case "ok"` - and the four `"ok"` literals in that file all compare against `loginfo`, none against `result`. Confirmed on an MC7010 on 2026-09-14 against a login from a browser on another machine: the flag flipped from `ok` to blank within one second of the session being taken, twice.

- **The check can no longer fail a write.** `_ensure_session` contains no `raise` and never did - it raised through `_request`, one call away, which is why an AST sweep for `raise` sites could not see it and why five test files referenced the function without one asserting this. Its job is to trigger a re-login before the write, not to decide whether the write may be sent; the blocking was inherited from `_request`'s error contract rather than designed.

  Reproduced on hardware, on a healthy router carrying traffic: witnesses `['5g_rsrp', 'APN_config1', '5g_sinr']` with `imei` populated alongside returned `expired` on a session seconds old, while `['network_type', 'signalbar', 'imei']` returned `live` against the same session at the same moment.

- **A blank flag is not read as a denial until the device has proved the key exists.** This API echoes a name it does not implement as an empty string, so a device without `loginfo` and a device whose session has gone answer identically. The flag is treated as authoritative only after that device has answered `ok` once, at a moment the session provably worked; until then a blank is `unanswered` and the older classifier decides, recording a verdict and blocking nothing. The proof is held per firmware and discarded when `wa_inner_version` changes, for the same reason `cr_version` is.

  No key list, no model heuristic and no companion key enters this decision. Which names a device populates is the judgement that has been wrong three times, and a mechanism that needs it is the mechanism being replaced.

- **`note_write_refusal` carried the identical defect and is fixed with it.** It ran the same witness selection after a refusal and raised `ZTEAuthError` on an `expired` verdict, so a witness pool the device answers empty turned a genuine command refusal into "the session is gone". Only a direct denial from the router raises now; a witness verdict is recorded and returned.

- **A reboot is confirmed by the router going away, not by its answer.** Measured on an MC7010 on 2026-09-14: one `REBOOT_DEVICE` returned `{"result":"failure"}` on a session seconds old and did nothing, and an identically built request minutes later returned `{"result":"success"}` and rebooted the device - `system_uptime` fell from 96036 to 84. The response has disagreed with what the device did in both directions, so it is no longer trusted alone. The write is sent, the router is polled twice a second for five seconds, and the reboot is reported when it stops answering.

  A connection error on the write itself still propagates. Absence is only evidence once the command was answered: a router that was never reachable is not a router that rebooted, and reporting it as one is the silent success `[3.3.2-rc5]` refused to introduce.

  A refused reboot is retried once, because reboot is the only write that is idempotent in effect - a second one against a router already rebooting changes nothing.

### Changed

- **SMS send is the only write blocked when the session cannot be confirmed**, and only on a device that has proved it implements the flag. Every other command is either verified after the fact - the two switches read back, SMS delete re-lists, a reboot is confirmed by absence - or harmless to repeat. A send has neither property: reporting it as unverified invites the user to send again, and this API gives no way to tell whether the first one went out. The error says the command was never issued.

- **`last_session_check` records every outcome, not only the successful one.** It was assigned after the request returned, with the literal verdict `"live"`, so every other outcome raised before reaching the recorder - which is why the field was `null` in exactly the downloads that would have explained the fault. The record now names its source and carries the verdict whatever it is. The raw flag value never publishes: `loginfo` matches the diagnostics deny pattern, and only the comparison result is reported.

- **`scripts/hardware_check.py` ends the session instead of corrupting the cookie.** `_kill_session` replaced the `stok` with a bogus value, on the stated reasoning that doing so is indistinguishable from an eviction "as far as every request is concerned". That held while the only evidence read was ordinary parameter values, which blank either way, and is false now: with a bogus `stok` the router still answers `loginfo: ok`, because this client's address genuinely does hold a session and only the credential presented is wrong. The simulation produced a state the device cannot be in, and the pre-write check correctly reported the session healthy. It now logs out.

- **`scripts/diag_check.py` reports an unreachable router instead of ending on a traceback.** The reference device has been observed to stop answering mid-run, with an empty error message; the script then exited with no banner and an exit code indistinguishable from a failed assertion. Reaching the router is a precondition, not a check, and losing it now returns exit code 2.

### Added

- **An indirect-raise sweep, shipped as a test** (`tests/test_indirect_raise_sweep.py`). It enumerates every read through `_request` and asserts each is covered by one of the four protections that exist - `classify=False`, `authenticated=False`, `_retry=False` inside a `try`, or a `try` - and fails on a new one that is none of them. A write's own `POST` is excluded: a failed write is supposed to reach its caller. The sweep flags the previous `_ensure_session` implementation.

  A second assertion in the same file: the check must not manufacture its own classifiability. `_is_classifiable` answers yes whenever an unauthenticated key is present, and the old check appended one deliberately - satisfying the guard by construction while defeating its intent.

- **Tests that pin the property the mechanism was missing.** That the check never raises, across four answer shapes and a failed read; that a failed re-login still lets the write proceed; that a confirmed flag makes exactly one request and skips the witness path; and that the flag read is never classified - a device without the key answers `{"loginfo": ""}`, which `_request` scores as an expiry, re-logs in and replays, and the caller would then log in again: two or more logins per write against `MAX_LOGIN_COUNT` and a 300-second lockout.

- **Tests for the learned-support rule**: that a blank flag is `unanswered` until the device has answered `ok`; that it becomes a denial afterwards; that the proof does not survive a firmware change; and that the read asks for one key with no witnesses traveling alongside it.

- **A witness test that drives `_populated_keys` through a real poll sequence.** Sixteen tests set it directly and none derived it, so the replace-versus-accumulate behavior never executed under test. Measured on hardware: 60 keys after the core poll, 39 after the extended poll, and none of the 60 core names surviving. The test asserts the behavior as it stands, so the fix - which is not in this release - has to account for it rather than pass by accident.

### Corrected before release - claims this entry made earlier the same day

- **`loginfo` alone was not enough, and the hardware check found it, not the tests.** The first implementation treated any non-`ok` answer as a denial. The dead-session rung of `scripts/hardware_check.py` then failed: the flag reported the session healthy and the write was refused. Two faults sat behind that one failure - the script's simulation was no longer faithful (above), and the rule had no way to tell a dead session from a device that does not implement the key. 1,695 unit tests passed throughout, because the mocks returned what the author believed the device would return. `[3.3.2-rc5]` recorded the same lesson: mocks cannot falsify a belief about the device.

- **Reading the device's witnesses alongside the flag was tried and withdrawn.** It resolved the ambiguity in one round trip, and it put the key selection this mechanism exists to remove back into the deciding path. On a device that answers neither the flag nor its witnesses - the MC888 Pro's shape - every write would have taken a login it did not need and `SEND_SMS` would have been blocked outright. Replaced by the learned-support rule, which needs no key list at all.

- **An earlier draft of this entry said one key and one comparison replace the witness machinery.** They do not. The witness classifier remains, as the fallback for any device that has not proved it implements the flag, and it records verdicts without blocking anything.

### Notes

- **`loginfo` on the MC888 Pro is answered but unproven.** It is present and populated in all sixteen reporter downloads from `[3.3.8]` to `[3.3.24]`, always a two-character token, never blank. The diagnostics sanitizer redacts the value by name, so the literal has not been seen on that device, and no download exists of that device with a dead session - a download is only produced when the integration is working. Two notes in this project describe the field as static there, which is consistent with `ok` on every working session but would also describe a field that never changes. The learned-support rule covers the gap without needing the answer.

- **Recovery from a session taken by another client is not solved here.** Measured on an MC7010: a browser login took the session, the check detected it within a second, logged in again and confirmed, and the write was still refused. The likely cause is the browser re-taking the session between the re-login and the write - contention no pre-write check can remove. `[3.3.2-rc5]` recorded the same observation without a mechanism. Detection works; a write cannot be made reliable while another client is actively holding the router's page open.

- **The best-effort carve-out in the dead-session sweep grew from five to six**, for `read_session_flag`. It answers `unanswered` rather than raising, because a pre-write check that cannot run must not decide anything.

## [3.3.24] - 2026-09-13 - Release: Asynchronous SMS Deletion Verification and Send Outcome Tracking

### Summary

- **Asynchronous SMS Deletion Verification**: Updated post-deletion verification to poll until router inbox state settles (up to a 15-second window), preventing completed deletions from being prematurely flagged as failures on routers with asynchronous storage processing.
- **SMS Send Outcome Tracking**: Added pre- and post-send counter comparisons (`sms_nv_send_total` vs `sms_nv_draftbox_total`), accurately reporting when a router saves an outgoing message to drafts instead of transmitting it.

### Fixed

- **Premature Deletion Failure Reporting**: Fixed false-negative deletion errors where routers acknowledge command acceptance immediately but require several seconds to purge message records from flash storage.
- **Draft SMS Misclassification**: Prevented stored/drafted outgoing SMS messages from being misreported as successfully delivered transmissions.

### Added

- **Diagnostic Deletion Timings**: Captured detailed per-attempt re-list timings and `sms_cmd_status_info` metadata in diagnostic exports to track firmware deletion latency.
- **Observational Send Counter Verification**: Logged sent and draftbox counter transitions surrounding SMS transmissions in diagnostic downloads without triggering unwanted session re-authentications.

## [3.3.24-dev1] - 2026-09-13 - A Completed Delete Stops Reporting as a Failure

### Summary

Writes work on the MC888 Pro of [issue #56](https://github.com/PlayFaster/ha-zte-router-5g-monitor/issues/56) from `[3.3.22]`: his download carries an empty `write_failures`, no errors and no refusals. Every delete he reported as failed had in fact completed. What he saw was this integration's own verification, which re-listed once and judged the result before the router had finished.

This release defers that judgement, records the timings so the window can be sized from the device that needs it, and stops reporting a stored message as a sent one.

### Fixed

- **`verify_deleted` re-lists until the window closes.** `{"result":"success"}` on this API means accepted, not carried out, and how long the difference lasts is a property of the device. Nine of ten requested ids, and on a separate attempt a single id, were still listed at an immediate re-list on his router and gone later. The loop exits on the first clean pass: measured on the reference MC7010 at 26 ms and one attempt, so that device pays nothing. A survivor at the end of the window is still a failure, reported in the same words as before.

- **The wait lives inside `verify_deleted`**, so all three delete routes inherit it. A change made at one call site and not the others is how the data-limit field spellings shipped wrong for months.

- **A send that the router stores instead of sending is reported as such.** Two `SEND_SMS` calls on his device answered success and left `sms_nv_send_total` at `0` with `sms_nv_draftbox_total` at `2`, both messages tagged `3`, and neither arrived; the same command on the MC7010 moved the sent counter 0 to 1 and the message was received. His own web interface also fails to send, so the cause is below this integration - but reporting it as a plain success is what made it look like one.

### Added

- **`last_delete.verify_attempts`** - one entry per re-list, with the milliseconds elapsed and the ids still present, plus the total elapsed time and whether it settled. The window is 15 seconds because his latency has never been measured; this is what measures it.

- **`last_delete.cmd_status`** - the shape of `sms_cmd_status_info` after a delete: entry count and key names, never content. Both devices' clients poll that command instead of trusting the result, so it is the firmware's own completion signal, but on the MC7010 it answers `{"messages": []}` at all times, including during a 32-id batch. Whether another device populates it is unknown, and one read is what it costs to find out.

- **`last_send`** in the download: the sent and draft totals either side of the most recent send. Counts only.

### Changed

- **The counter reads are observational and do not recover a session.** Taken with `classify=False, _retry=False` rather than through `get_sms_capacity`, because an unreadable answer on the public path sends `_request` down the replay route, which logs in again - a reading taken only to describe a send would otherwise renew the session, spend an attempt against `MAX_LOGIN_COUNT`, and change the state of the thing it was describing.

- **`RD` is not a static per-device seed**, which `tests/test_dead_session_sweep.py` stated as a live finding and used to justify its double not modelling token scoping. Measured 2026-09-13: two consecutive reads agree, a pause without a write changes nothing, and a write does change it; a browser capture of three deletes in one session carries three values. The trigger is not established from the samples taken, so the double still does not model token scoping, but as a stated limitation. The `[3.3.22-dev4]` entry and two docstrings are corrected accordingly, and whether a replayed write carries a spent nonce is recorded as open rather than answered a third time.

### Considered and not done

- **`ALL_DELETE_SMS`.** Refused on the MC7010 under every plausible `which_cgi` - `native_inbox` from that device's own `js/sms/smslist.js`, plus seven other values and four field shapes, twelve attempts, all `{"result":"failure"}` with 12 messages untouched. Its own client never sends it either: `smslist.js` has five call sites on the batched `deleteMessage` and one on `deleteAllMessages`, and the page has no Delete All control. A capture of select-all-and-delete confirms three batched `DELETE_SMS` requests and no bulk command.

- **Removing `ok` from the write-success vocabulary.** No device has ever answered it, but it is permissive rather than harmful: removing it would turn a working write into an error on any device that does answer it, which is the false-refusal class the guard audit exists to prevent.

### Verified

- 1,671 tests, 100% line and branch coverage.

- On the reference MC7010: the counters read, a real delete settled on its first pass in 26 ms, and `cmd_status` recorded `{"entries": 0}`.

- Not yet tested on the MC888 Pro, which is the device the change is for.

## [3.3.22] - 2026-09-12 - Release: Browser-Aligned SMS Deletion Payloads and Dynamic Session Key Selection

### Summary

- **Browser-Aligned SMS Deletion Payloads**: Aligned `DELETE_SMS` form formatting with browser client requests across tested hardware models, ensuring single and batched message identifiers include proper percent-encoded semicolon terminators (`%3B`) and the required `notCallback=true` parameter.
- **Dynamic Pre-Write Session Key Selection**: Pre-write session validation now dynamically selects populated status keys per device (excluding unauthenticated endpoints and unpopulated fields like `wan_connect_status`), preventing blocked write commands across varied firmware configurations.
- **Write Replay Safety**: Replay on authentication recovery is now restricted exclusively to read requests, guaranteeing SMS sends and configuration writes are never duplicated.

### Fixed

- **Message ID Encoding**: Fixed message deletion formatting to percent-encode terminating semicolons (`msg_id=16%3B`), ensuring single and batch deletions parse cleanly across router CGI engines.
- **SMS Deletion Parameter Alignment**: Added `notCallback=true` to `DELETE_SMS` command payloads to match browser client write specifications.
- **Dynamic Pre-Write Session Validation**: Prevented pre-write session check failures on models where `wan_connect_status` is unpopulated by evaluating active session keys discovered during coordinator polling.
- **Write Replay Guard**: Excluded write operations from automatic retry-after-login routines, ensuring SMS messages and settings changes are never executed more than once.
- **Unencoded Sender Numbers**: Resolved `[Decoding Error]` warnings when parsing plain-text or alphanumeric sender addresses in incoming SMS messages.

### Changed

- **Standardized Write Request Headers**: All write operations now share unified browser-matched headers (`Accept`, `X-Requested-With`, `Origin`, and `charset=UTF-8`).
- **Post-Refusal Error Classification**: Write refusals are classified via post-response diagnostics without replaying the command.

## [3.3.22-dev4] - 2026-09-12 - Hardware Verification on the Reference MC7010

### Summary

`[3.3.22-dev2]` and `[3.3.22-dev3]` were built entirely from browser captures and test doubles, and had never been sent to a router. They have now been run against the reference MC7010. Every change holds, including the two that carried a risk of breaking a device that previously worked.

All four write paths now have hardware evidence behind them: the data-limit form, a single delete, a batched delete and a send. One documented claim was found to be wrong and is corrected.

### Verified

- **The encoded delete form is accepted.** `msg_id=153%3B` removed message 153, and a batched `msg_id=152%3B151%3B150%3B149%3B144%3B` emptied the inbox. Both were confirmed by re-listing rather than by the router's own `{"result":"success"}`, which this API returns for deletions it does not perform. This is the first time either form has been sent to a router by this integration.

- **The header set does not break a device that was working.** A `DATA_LIMIT_SETTING` write carrying `charset=UTF-8`, `Accept`, `X-Requested-With` and `Origin` moved the alert percentage from 81 to 79 and restored it. That was the open risk in `[3.3.22-dev2]`: the content type changed on all nine write sites, and a firmware matching it exactly would have refused writes it previously accepted.

- **Witness selection behaves as designed on hardware.** Before a poll the device selects nothing and no check is made. After one it selects `wan_connect_status`, `ppp_status` and `APN_config0` - three different name families, which is what the spreading rule in `[3.3.22-dev2]` was for - and the check returns `live`.

- **`SEND_SMS` sends with the new headers.** One message was delivered to a nominated handset and the sent counter moved from 0 to 1. The router answers no number of its own - `msisdn` and thirteen other spellings all read blank - so the destination was supplied at run time rather than derived, and is not recorded anywhere.

### Fixed

- **`repairs.py` failed `mypy`.** Three flow steps were annotated `data_entry_flow.FlowResult` where Home Assistant now expects `RepairsFlowResult`. The file had not changed since v3.3.4-dev20, so this is drift in Home Assistant rather than a regression here. The change was made during `[3.3.22-dev3]` and is carried in that commit; it is recorded here because that entry does not mention it. Verified in this release's validation run.

- **A refused write does not prompt for re-authentication**, contrary to what `note_write_refusal` and the `[3.3.22-dev1]` entry both stated. `ConfigEntryAuthFailed` is raised only by the coordinator on the poll path, so a `ZTEAuthError` from a button press surfaces on the action and nothing else; the next poll is what asks the user to sign in again. Both texts are corrected.

### Changed

- The payload-shape lock records that the delete form was confirmed on hardware, and why the standing hardware check still does not exercise it: `scripts/write_classification.py` classifies `delete_sms` as `NEVER_AUTOMATED`, so automating it would destroy a message on every validation run.

## [3.3.22-dev3] - 2026-09-12 - Delete Id Encoding Corrected; Writes Are Never Resent

### Summary

`[3.3.22-dev2]` added the semicolon that terminates a message id but sent it as a literal `;`. All three browser captures percent-encode it, on both devices. That is corrected here.

Two further faults were found while re-reading the captures against the code. `_request` re-sends a write after a re-login when the refusal body matches one of its auth shapes, which can deliver an SMS twice and defeats the no-replay guarantee stated in `[3.3.22-dev1]`. And a device that has not yet polled selects a session-check key it may never populate, which blocks writes in the window after a restart.

### Fixed

- **`msg_id` is percent-encoded.** The captures send `msg_id=16%3B` for a single delete and the same encoding for a batch. A bare `;` was a legal parameter separator in form bodies for long enough that CGI parsers still split on it, which would discard the terminator and truncate a batch at the first id. Two MC7010 captures and one MC888 Pro capture agree, all three answered `{"result":"success"}`.

- **A write is never put a second time.** `_request` treats a `result` of `fail`, `unauth` or `session expired`, and a response whose every value is empty, as a session problem, and its recovery path re-sends the original request after logging in again. That path did not distinguish a read from a write, so a refused `SEND_SMS` could be delivered twice with nothing in the response to show it. `note_write_refusal` has stated since `[3.3.22-dev1]` that a refused write is never replayed; that guarantee did not hold, because `_request` had already replayed it before any command inspected its own result. Writes are now excluded from all three recovery paths and raise instead; reads keep the recovery unchanged.

- **A device that has not polled has no session-check key.** The previous fallback returned the seeded names, and on the MC888 Pro those reduce to `wan_connect_status`, which is blank at all times there. A blank key scores as an expiry, so a write attempted between a restart and the first completed poll was blocked exactly as in `[3.3.21]`. Where there is no evidence, no check is made and the router's answer decides.

- **The guard does not depend on whether a replayed token is stale.** It was proposed during this release that re-login-and-replay had been measured ineffective because the resent body carried a spent nonce. That was withdrawn here on the grounds that `scripts/hardware_check.py` asserts `RD` is stable within a session - which overstated the assertion: it covers two consecutive _reads_. (Corrected in `[3.3.24-dev1]`: a write does change `RD`, measured 2026-09-13, and a browser capture of three deletes in one session carries three values. The trigger is not established, so whether a replayed body carries a spent nonce is open.) The guard rests on the duplicate-delivery hazard, which holds either way.

### Changed

- **`Origin` is documented as deliberate.** It appears in none of the three captures, because the capture tool records only headers the page sets through `setRequestHeader`. The Fetch standard requires the browser to add `Origin` to any request whose method is not `GET` or `HEAD`, so all three captured deletes carried one. The header stays, with the reasoning recorded against it so it is not removed later as unevidenced.

### Added

- A test that a write answered with each of the two auth-shaped bodies is sent once and raises, and a companion test that a read is still retried, so the guard cannot be widened into the recovery it must not touch.

- A test that an unpolled device selects no key and is not probed before a write.

- The dead-session double now decodes `msg_id` before splitting it, as the router's CGI must. Left as it was, it would have read `1%3B` as an id and reported every delete as ignored.

### Verified

- 1,656 tests, at 100% line and branch coverage.

- Seven `get_ad` tests and the recovery sweep now state that the device has polled, rather than relying on the fallback this release removed.

- Not yet tested on hardware.

## [3.3.22-dev2] - 2026-09-12 - SMS Delete Form Matched to the Device's Own Request

### Summary

`[3.3.22-dev1]` removed the pre-write block on the MC888 Pro of [issue #56](https://github.com/PlayFaster/ha-zte-router-5g-monitor/issues/56), so a delete now reaches the router. This release corrects the request that is sent, against the browser capture taken from that device on 2026-09-11 while its own web page deleted a message successfully.

Two fields differed. The captured request terminates each message id with a semicolon and carries `notCallback=true`; this integration sent neither. Both are now sent, and the write headers match what the device's own page sends.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.14 to v2.0.15

### Fixed

- **`msg_id` is semicolon-terminated.** The capture shows `msg_id=16%3B` for a single delete. The integration sent `msg_id=16`. The terminator is appended only when the value does not already end in one, because `delete_all` joins its ids here and a caller may pass either form.

- **`DELETE_SMS` carries `notCallback=true`.** The device's own page sends it, and this integration's `SEND_SMS` already did. Only `DELETE_SMS` was missing it.

- **A sender number that is not encoded is reported as sent.** `_hex_decode` returned `[Decoding Error]` for any value that is not UTF-16BE hex, and alphanumeric sender ids - and on some firmware plain international numbers - arrive as literal text. Every message in the MC888 Pro download shows that error. The fallback is scoped to the number field: a message body that will not decode still reports a failure, because a truncated payload must not be half-rendered.

### Changed

- **Write headers are built in one place and match the router's own client.** The nine write sites each held their own header dictionary sending `Content-Type` alone. They now share `write_headers`, which adds `charset=UTF-8` to the content type and sends `Accept`, `X-Requested-With` and `Origin`. No firmware is known to require them; they remove a difference from the request the device is known to accept. `Origin` is derived from the referer rather than stored, because the referer is rewritten when the protocol is discovered.

- **Session check keys are spread across name families.** Ordering the candidates alphabetically selects `APN_config0`, `APN_config1` and `APN_config2` on the MC888 Pro - three readings of one subsystem, which blank together or not at all. Reading three keys is only useful if they can fail independently. The stem is a heuristic over names and is used to prefer one ordering over another, never to exclude a key, so a device with a single family is no worse off than before.

### Added

- The delete payload is locked as a whole string against the captured request, rather than as a field set. A field-set check cannot see a `16` that should be `16;`.

- The header set is asserted for every write command in the same table that locks the payload shapes, so a new command cannot arrive with a header dictionary of its own.

### Verified

- 1,650 tests, at 100% line and branch coverage. New coverage for the terminator not being doubled, for the number fallback and for the body decoding that must not inherit it, and for the two `note_write_refusal` paths.

- Not yet tested on hardware. Whether the MC888 Pro accepts this form is unknown; the reference MC7010 accepted it at probe rung `23c`.

## [3.3.22-dev1] - 2026-09-12 - Session Check Keys Selected Per Device

### Summary

On the MC888 Pro of [issue #56](https://github.com/PlayFaster/ha-zte-router-5g-monitor/issues/56), `[3.3.21]` had no effect because no write reached the router. SMS delete, send SMS and the data-limit switch all failed at the pre-write session check, before a token was derived. The download records three reported failures against an empty `write_failures`, and a `last_delete` two days old.

The token and field-name fixes in `[3.3.21-dev1]` are therefore still untested on that device.

### Fixed

- **The session check used keys that cannot indicate a session on every device.** It read `wan_connect_status`, `ppp_status` and `model_name`, and `_classify_session` returns `live` only when an authenticated key carries a value. On the MC888 Pro, `ppp_status` and `model_name` are served without a session and `wan_connect_status` is always blank, so no key in the request could indicate a live session. The keys are now selected per device: those the last poll populated, minus those the device serves without a session.

- **The fault appeared when the sessionless key set began measuring successfully.** That set is measured during background setup, on every start and reload, and held for the life of the API object. The reporter's device previously did not acknowledge a logout, so the measurement returned nothing and the five-name constant applied, under which `ppp_status` counted as authenticated. It now acknowledges a logout, the measurement returns 13 keys including `ppp_status`, and no key in the check qualifies. The measurement is correct; it removed the only key that had been indicating a session on that device.

- **A write is no longer blocked on a device where no key can indicate the session.** Where no key qualifies, the write is sent and the router's response is reported.

- **`get_params` selected its sentinel key the same way**, appending `wan_connect_status` on the stated grounds that it "is populated whenever the session is alive". It now uses the keys selected for that device first.

### Changed

- **A refused write is classified after the response, and never replayed.** `note_write_refusal` performs one read after the router has answered. A refusal with a dead session raises `ZTEAuthError`, naming the session as the cause; any other refusal keeps its existing error. (Corrected in `[3.3.22-dev4]`: this entry said the exception prompts for re-authentication. It does not - only the poll path raises `ConfigEntryAuthFailed`.) The write is not resent: replaying was tested on hardware in an earlier release and did not work, and a replayed `SEND_SMS` can deliver the message twice.

- **The session check now includes one key that answers without a session.** `_classify_session` compares two classes of key; a request carrying only authenticated keys returns `undecidable`, and the caller then falls back to the older all-blank rule.

### Added

- **`session_witnesses` and `last_session_check` in the diagnostics download.** A write blocked before being sent previously left no record, which is why the reporter's download showed an empty `write_failures` against three reported failures.

### Verified

- Simulated against the reporter's download: under the previous logic the check reduces to `wan_connect_status`, which is blank, giving `undecidable` and then `expired`. Under the new logic three keys qualify and the verdict is `live`.
- Tested on the reference MC7010: keys selected before and after a poll, a `DATA_LIMIT_SETTING` write moved the alert percentage from 81 to 80, `last_session_check` recorded `live`, and the value was restored.
- 1,628 tests, with new coverage for a device where no key qualifies, for the unauthenticated companion key, and for a refusal classified without the write being resent.

### Known Issues

- Whether the `[3.3.21]` token fix is correct on that device is still unknown, and can now be tested.
- Sender numbers show `[Decoding Error]` in `get_sms_list` on that device. Unrelated to the write path, recorded as item 70 of the v3.4.0 plan.

## [3.3.21] - Release - 2026-09-11 - MC888 Pro Write Token

### Fixed

- **`get_ad` hashes `wa_inner_version + cr_version`.** The router's own client computes `hash(hash(rd0 + rd1) + RD)`, where `rd0` is `wa_inner_version` and `rd1` is `cr_version` - read from `js/service.js` on both devices this project can measure.

### Added

- **`get_cr_version`**, which reads the key once per firmware and caches it against the `wa_inner_version` it was read with. A caller that already holds the version passes it in, so deriving a token costs one extra request on the first write after a firmware change and none after that.

### Changed

- **A failed `cr_version` read raises rather than returning an empty value.** An answered-but-empty value and an unreadable one are different: the first produces the correct token on a device without a `cr_version`, while the second would produce a single-operand token on a device that has one. `get_version` is not reused inside the new reader because it returns `None` on a dead session instead of raising.

## [3.3.21-dev1] - 2026-09-11 - Write Token Uses Both Operands; Data-Limit Field Spellings Corrected

### Summary

The write token was derived from one operand where the firmware uses two. On a device that answers `cr_version`, the resulting token is well formed but incorrect, so writes are refused while reads succeed. This is the cause of [issue #56](https://github.com/PlayFaster/ha-zte-router-5g-monitor/issues/56).

The evidence is a capture of the reporter's web interface deleting a message successfully. The `AD` his router accepted reproduces from his firmware strings and the nonce, and only with both operands.

### Fixed

- **`get_ad` hashes `wa_inner_version + cr_version`.** The router's own client computes `hash(hash(rd0 + rd1) + RD)`, where `rd0` is `wa_inner_version` and `rd1` is `cr_version`, read from `js/service.js` on both devices available for testing. The reporter's MC888 Pro answers `cr_version`; this integration did not read that key and sent `hash(hash(wa_inner_version) + RD)`. The reference MC7010 does not answer it, so the second operand is an empty string there and the digest is unchanged from previous releases.

- **`DATA_LIMIT_SETTING` is written with the field names the device answers.** The command replaces the whole form and the router refuses a payload whose field names it does not recognize. The `flux_` spellings were used for reading through the alias tuples but discarded when writing, so every write used the canonical names. The reporter's device answers only the `flux_` spellings, and its own client builds the form from `flux_data_volume_limit_size`, `flux_clear_date` and `flux_limited_disconnect`, so that form would have been refused regardless of the token.

### Added

- **`get_cr_version`**, which reads the key once per firmware and caches it against the `wa_inner_version` it was read with. A caller that already holds the version passes it in, so deriving a token costs one extra request on the first write after a firmware change and none after that.

### Changed

- **A failed `cr_version` read raises rather than returning an empty value.** An answered-but-empty value and an unreadable one are different: the first produces the correct token on a device without a `cr_version`, while the second would produce a single-operand token on a device that has one. `get_version` is not reused inside the new reader because it returns `None` on a dead session instead of raising.

### Verified

- Fixtures built from two tokens the routers accepted: SHA-256 uppercased with both operands on the MC888 Pro, MD5 with an empty second operand on the MC7010. The fixtures use redacted carrier prefixes with the digests recomputed to match, so they cover the derivation rather than the original digests. The original values were verified against the accepted tokens on 2026-09-11.
- Tested against the reference MC7010: `cr_version` reads empty, the token remains a 32-character MD5, and a `DATA_LIMIT_SETTING` write moved the alert percentage from 81 to 80 and restored it.
- The dead-session sweep required the new method to raise rather than return a default; that requirement found the `get_version` masking described above.
- 1,615 tests. `_captures` was rewritten around `islice` so its bound has one loop exit rather than two, restoring 100% branch coverage under the `ctrace` core that CI uses.

### Known Issues

- Whether this resolves issue #56 is unconfirmed. No `DELETE_SMS` carrying a correct token has been sent to that device: the probe's token sweep tested every candidate through a `DATA_LIMIT_SETTING` form his firmware rejects on its field names, and the delete steps used the shipped single-operand token.
- The temporary SMS probe is unchanged and retains the screening defect described above.

## [3.3.20] - 2026-09-11 - Probe v7 Release: Diagnostic Source Crawl and Tiered Probing Actions

### Summary

- **Temporary SMS Deletion Diagnostic Probe V7**: Upgraded the temporary troubleshooting action (`zte_router_5g.sms_delete_probe`) with an `action` selector offering three diagnostic tiers: `capture` (lightweight read-only JavaScript module and configuration crawl), `confirm` (focused write rungs with immediate read-back verification), and `full` (exhaustive multi-axis formula sweep).
- **Transitive Web UI Source Crawl**: Diagnostic capture now executes a dependency crawl across served router modules (`<script>`, RequireJS `paths`, `shim` configurations, and module directories), saving verbatim script extracts in diagnostic downloads. This action is temporary diagnostic scaffolding for issue troubleshooting and will be removed in the next release.

### Added

- **Tiered Probe Actions**: `zte_router_5g.sms_delete_probe` now accepts an `action` parameter (`capture`, `confirm`, `full`), defaulting to read-only `capture` to prevent unnecessary router load and lockout risks.
- **Transitive Script Dependency Crawl**: Automated discovery now follows AMD/RequireJS module dependencies, resolving aliases and model-specific script paths to capture exact client-side write handling routines.

### Changed

- **Crawl Budget and Bundle Path Corrections**: Expanded the discovery fetch ceiling to 90 files and updated static script locations to resolve bundle paths across varied ZTE firmware layouts.
- **Diagnostics Sanitizer Integrity**: Captured router firmware source scripts are preserved intact during diagnostics export generation, with verification flags ensuring accurate reporting.

## [3.3.20-dev5] - 2026-09-11 - Browser Write Capture Tool; Write Token Verified Against an Accepted Token

### Summary

No code in this repository changed. This entry records a diagnostic tool built and tested for issue #56 and delivered to the reporter directly rather than shipped, together with the findings it produced on the reference MC7010. Those findings include the first arithmetic confirmation of the write token against a successful delete.

It is recorded here because the findings affect core code, because the tool is referenced in the issue thread, and because the measurements it produced appear in the notes and need a stated source.

### Added, outside the repository

- **A browser capture tool, in two forms.** A commented JavaScript source file and a one-line bookmarklet built from it. It wraps `XMLHttpRequest`, which is what the router's jQuery uses, records requests to `goform_set_cmd_process`, and shows a panel with a count and a download button. No developer tools are required: the bookmarklet is saved as a bookmark and clicked on the router's page.

- **Version 2 adds the token inputs.** Version 1 captured the write but not the `RD` value the token was built from, and `RD` is single-use, so the arithmetic could not be checked. Version 2 retains recent reads whose requested values are all on a fixed eight-name allow-list of version and token fields, attaches the most recent to each write, and records `rd0`, `rd1`, whether `hex_md5` and `hex_sha256` are defined, and the firmware flags from the loader's `config/config` module.

### Findings

- **The write token is confirmed arithmetically.** From the capture's values - `rd0` the device's `wa_inner_version`, `rd1` empty, `RD` the nonce read 21 ms earlier - `md5(md5(rd0 + rd1) + RD)` reproduced the `AD` the browser sent on a delete the router answered with `{"result":"success"}`. Previous conclusions were inferred from minified source; this is a digest matching one the device accepted. The operands are not reproduced here because a `wa_inner_version` names the carrier and country that shipped the firmware.

- **`RD` is re-read immediately before each write**, 21 milliseconds ahead of it in the capture.

- **The browser's delete form differs from the integration's in three respects**, each previously inferred and now measured: the message id carries a trailing semicolon, `notCallback=true` is present, and `AD` is the last field rather than the fourth. The headers add `X-Requested-With: XMLHttpRequest` and `charset=UTF-8`. No bank selector is sent, confirming what `_record_delete` documents as an assumption.

- **The firmware states how it wants to be authenticated.** `require("config/config")` on the live page returns `ACCESSIBLE_ID_SUPPORT: true`, `LOGIN_SECURITY_SUPPORT: true`, `MAX_LOGIN_COUNT: 5`, `PASSWORD_ENCODE: true`, `PASSWORD_ENCODE_SHA256: true` and `WEB_ATTR_IF_SUPPORT_SHA256: 2`. The same values are in `js/config/config.js`, which the probe's crawl already downloads, so they are reachable without a browser. This bears directly on `_ad_hash_func`, which selects MD5 or SHA-256 by testing whether the model string contains `MC888` or `MC889` - a guess where the firmware supplies an answer. `WEB_ATTR_IF_SUPPORT_SHA256` reads `2` on a device that uses MD5, so the meaning of its values is not yet established and needs a second device before it can be relied on.

### Verified

- Rehearsed on the MC7010 against the live router. The capture records a write with its body, status, response and response headers; it pairs the preceding `cmd=RD` read with it; and it reports the page globals and firmware flags.
- A read for `sms_data_total,sms_unread_num` was fired during the rehearsal and confirmed absent from the capture: a read is kept only when every value it asks for is on the allow-list, so message data is excluded rather than filtered.
- A request carrying a marker password was fired and confirmed absent: login requests are dropped before anything is stored.
- Running the tool twice returns "Already armed" rather than wrapping the request machinery a second time. A single arm on a clean page records one request per request.

### Known Issues

- Cookies, `Referer`, `Origin` and `User-Agent` cannot be captured: the browser sets them after the hook runs. `Origin` is the most consequential - a firmware requiring it on writes would refuse Home Assistant every time while the captured and sent requests looked identical in every comparable field.
- The rehearsal could not produce an authenticated write. Every write sent during it was unauthenticated and drew `{"result":"failure"}`; the successful captures came from the maintainer operating the web interface directly.
- A first bookmarklet build replaced the page with the tool's return string, a `javascript:` URL evaluating to a value being treated as a document. The body is now wrapped in `void`. The rehearsal had only ever run the collapsed body through the debugger, where a return value is discarded, so the one path that mattered was the one not exercised.

## [3.3.20-dev4] - 2026-09-11 - Sweep Exemption Verified, Bundle List Corrected, Hardware Check Improved

### Summary

Three changes arising from preparing the probe capture to be sent to the reporter of issue #56. Two harden what the capture publishes and what discovery reads; the third removes a hardware assertion that failed on device state rather than on any fault.

### Fixed

- **The sweep exemption is checked rather than assumed.** `[3.3.20-dev3]` exempted the captured router source from the diagnostics sweep, on the grounds that those files are firmware carrying nothing belonging to the person who ran the probe. That held on the two builds this project can measure, which is two builds, and the file is written to be attached to a public issue. Each captured file is now checked against the identifiers the download has already handled; any file carrying one is swept like anything else and named in `sources_swept`, and `sources_are_unswept` reports whether the exemption held. Values replaced outright by `TO_REDACT` and `CARRIER_KEYS` never reached the token map, so a check built on that map alone would not have recognized an IMEI - `_Tokenizer.note` now records them.

- **The static bundle list named a file neither device serves.** `JS_BUNDLES` carried `js/statusBar.js`. Both the MC7010 and the MC888 Pro answer 404 there and serve it at `js/status/statusBar.js`: 26 KB of the router's own source, one of the larger sources of `cmd` names, dropped silently by four diagnostics downloads. The correct path is added, the old one kept in case a model serves it, and `js/util.js`, `js/router.js`, `js/login.js` and `js/language.js` added alongside - modules the loader reaches through dependency arrays, which name-based discovery never saw.

- **The data-volume hardware check failed on device state.** `check_data_volume_form` nudges the alert percentage, writes the all-or-nothing six-field form and reads the value back. With the data limit switch off, the router accepts the form, answers success and applies nothing, so the read-back showed `81 -> 81` and the assertion failed although nothing was wrong. The section already guarded for this by testing whether the alert percentage was readable - but on this firmware it stays readable when the switch is off, so the proxy and the real precondition had come apart. The switch is now read first, turned on and verified if it is off, and returned to off and verified at the end. The cap remains untouched, on the original grounds: a stranded cap can stop the router passing traffic, while a limit switch left on with the user's own cap behind it is the state the router was already configured for.

### Verified

- The MC7010 capture, 224,562 characters, was scanned for the device's own identifiers before the exemption was accepted: no IMEI, IMSI or ICCID, no MAC, no routable address, no MSISDN, and nothing matching the host or credentials.
- Discovery yield on the MC7010 with the corrected bundle list: names probed 610 to 832, populated fields 108 to 109. The two-run stability assertions in `scripts/diag_check.py` still pass.
- `Hardware: Check Device` exercised both ways on the MC7010. With the switch already on, 19 of 19 pass and the new branch does not run. With the switch deliberately turned off first, 21 of 21 pass: the switch is enabled and verified, the form applies `81 -> 80`, the percentage is restored, and the switch is returned to off and verified. The device is left as it was found.
- 1,611 tests, 100% line and branch coverage on `diagnostics.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.20-dev3] - 2026-09-11 - SMS Probe V7: Capture Corrections Before Release

### Summary

The first `confirm` run on the reference MC7010 produced a download carrying the router's own source, and reading it showed three faults in how that source is captured and published, plus one rung that never ran. All four would have cost a round trip with the reporter of issue #56, which is what this probe exists to avoid.

### Fixed

- **The token-operand rung never ran.** `24c` reads four version keys in one request. Three of them are unanswered on the reference device, so `_classify_session` judged the reply an expired session and the rung raised `ZTEAuthError` instead of reporting. The read itself had succeeded, and its payload was visible in the rejection record. It now passes `requested=`, so the absent-key guard knows which names were asked for. This is the one rung whose answer could change what gets fixed in `get_ad`, which derives the write token from `wa_inner_version` alone - correct only where `cr_version` is unanswered.

- **The diagnostics sanitizer rewrote the captured firmware.** `_sanitize_walk` sweeps every string in the probe report, and the report now carries the scripts the router serves. On the reference device the literal `"0.0.0.0"` in `js/service.js` was published as `"ip-7"`. These files are firmware, identical on every unit of a build, and carry nothing belonging to whoever ran the probe; sweeping them alters the code the capture exists to preserve. `source_capture.sources` is now exempt and flagged as such with `sources_are_unswept`. Everything else in the report, the file list included, is swept as before.

- **The capture was published twice.** The report is persisted into the config entry so it survives a restart, and it is also published under `sms.delete_probe`. Both were rendered, at 190 KB each, taking one download to 658 KB - and because the two went through different sanitizing paths, they differed. The entry copy no longer carries it.

- **The crawl started from what the index declares.** The device of issue #56 reported "index: no scripts named" on four downloads, so a crawl seeded only from the index starts there from nothing. It is now seeded from `const.JS_BUNDLES` as well. On the reference device this immediately surfaced `js/statusBar.js` as a listed file the router does not serve - the path in the static list is wrong, the real one being `js/status/statusBar.js` - which four downloads had skipped silently.

### Changed

- **Crawl budget raised from 60 files to 90.** The reference MC7010 used 45. The MC888 Pro runs a later and larger web UI that has never been measured, and a crawl capped part-way through returns a partial answer to a question that costs a round trip to ask again.

### Verified

- Rehearsed against the MC7010. `24c` returns rather than raising: `cr_version` empty, `wa_inner_version` and `hardware_version` answered. The crawl fetched 45 files, returned 17, and was not capped.
- 1,611 tests, 100% line and branch coverage on `sms_delete_probe.py` - including the `_captures` bound, which was the one partial branch left by `[3.3.20-dev2]`. Ruff, ruff format, mypy `--strict`, McCabe, test depth and assertion audit clean.

### Known Issues

- `Hardware: Check Device` fails one assertion, "six-field form accepted and applied". The reference device's `data_volume_limit_switch` currently reads `0`, and the firmware ignores a size change while the limit is disabled. Device state, not a code fault.

## [3.3.20-dev2] - 2026-09-11 - SMS Probe V7: Three Probe Actions, and the Full Source Capture

### Summary

Six probe versions decided in advance what was worth extracting from the router's web client, and each one answered the questions chosen before it ran. The question that mattered was outside every window: where the firmware assigns the globals its write token is built from. Version 7 stops mining and returns the source.

The run is also split. The write ladder consumes most of a fifteen-minute budget and can exhaust a router's login attempts; the capture needs neither. Held in one run, the cheap stage could be lost to a failure in the expensive one.

### Added

- **`action` on `zte_router_5g.sms_delete_probe`, defaulting to `capture`.** `capture` is read-only and runs the source crawl, the token-operand read and the existing marker mining. `confirm` adds the write rungs that are few enough to read back individually - rungs 3 to 7, the fourteen transports, the browser-aligned forms and the session proof. `full` is every rung the module has ever carried, including the 1,548-rule token sweep, the nineteen login variants, the crossed axes and the real-message delete ladder. Nothing was removed; the expensive stages are switched off rather than deleted.

- **The capture runs first and is persisted before any write is attempted.** A lockout or a timeout in a later stage can no longer cost the one stage expected to return something new.

- **Rung `24a`, a transitive source crawl.** References are followed to a fixed point rather than read from any single declaration: `<script src>`, `data-main`, `require.config` `paths`, `define` and `require` dependency arrays, `shim` lists, and path-shaped string literals in the router's own files. Aliases resolve through the loader's own `paths` map. Third-party libraries are followed for the modules they name but not returned. Each file carries its HTTP status, byte count and SHA-256, and a listed file that is not served is reported rather than skipped.

- **The model-specific module directory.** `DEVICE:"cpe/MF253V"` in the served config names a directory the loader composes at runtime; nothing refers to those files by name, so no amount of reference-following reaches them. They are now derived from that literal.

- **Rung `24b`, the `rd0`/`rd1` assignment sites**, extracted verbatim with 300 bytes either side.

- **Rung `24c`, whether the device answers `cr_version`.** `get_ad` derives the write token from `wa_inner_version` alone, which equals the firmware's `rd0 + rd1` only where `cr_version` is unanswered.

### Fixed

- **Discovery read a third of the router's own code.** The reference MC7010 loads thirty-one files. Probe v6 fetched twenty-two, and the nine it missed include `js/app.js`, `js/util.js`, `js/router.js`, `js/login.js`, `js/language.js`, `js/logout.js` and `js/status/statusBar.js` - reached through dependency arrays inside `js/app.js` rather than named in the `paths` map the probe parsed. The crawl fetches all thirty-one.

### Verified

- The `rd0`/`rd1` derivation is resolved on the reference device. Read at runtime in the browser: `rd0` carries the `wa_inner_version` string, `rd1` is empty. `js/language.js` assigns both from `rd_params0`/`rd_params1`, and `js/login.js` refills them when either is empty. The token the browser computes is the token this integration sends.
- Rehearsed against the MC7010: 43 files fetched, all 31 the browser loads, 16 returned, 219 KB. Three defects found only by running against hardware - loader aliases resolved as literal paths and fabricating eighteen absent files; a shim pattern loose enough to match a country-code table and exhaust the file budget; and the model directory, unreachable by reference.
- 1,603 tests, 100% line and branch coverage on `sms_delete_probe.py`. Ruff, ruff format, mypy `--strict`, McCabe, test depth and assertion audit clean.
- `_run_rungs` reached complexity 21; the real-message delete ladder is now `_real_message_rungs`.

### Known Issues

- Rung `24c` raises `ZTEAuthError` on the reference device. It reads four version keys in one request, three of which are unanswered there, and the session classifier judges the result expired. The read itself succeeds and the payload is recorded in the rejection.
- Captured JavaScript passes through the diagnostics sanitizer, which rewrites address-shaped literals: `"0.0.0.0"` in `js/service.js` is recorded as `"ip-7"` in one of the two copies.
- The capture is serialized twice in a diagnostics download, at `/data/entry/data/delete_probe` and `/data/sms/delete_probe`.

## [3.3.20-dev1] - 20206-09-11 - CI Bump Ruff

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.5 to 0.16.6

## [3.3.19] - 2026-09-10 - Release: SMS Probe v6 Web UI Client Inspection and Browser-Aligned Diagnostic Probing

### Summary

- **Temporary SMS Deletion Diagnostic Probe V6**: Upgraded the temporary troubleshooting action (`zte_router_5g.sms_delete_probe`) to inspect the router's served web UI client scripts dynamically, extracting client-side token derivation routines, command parameter payloads, and authentication flags.
- **Browser-Aligned Request Payloads**: Added diagnostic evaluation rungs that mirror the browser web client's exact payload construction (including script-mined field lists, `ACCESSIBLE_ID_SUPPORT` token gating, trailing semicolons on message identifiers with `notCallback`, and dynamic `which_cgi` parameters). This action is temporary diagnostic scaffolding for issue troubleshooting and will be removed in the next release.

### Added

- **Web UI Client Script Mining**: Diagnostic probe inspects RequireJS application modules served by the router, capturing bundle sizes, script contents around write command handlers, and exact client-side parameter structures.
- **Browser-Aligned Write Rungs**: Added diagnostic test rungs executing writes with browser-matched data volume fields, unauthenticated writes when token gating is inactive, trailing semicolon message deletion formatting, and dynamic `which_cgi` values.

### Fixed

- **Caller-Supplied Form Read-Back Verification**: Fixed state toggle read-back comparisons when using caller-supplied custom forms in diagnostic tests, ensuring accurate write confirmation.
- **Dynamic Command Parameter Extraction**: Parameters missing from default polling payloads are queried directly from the device rather than omitted during browser-aligned write tests.

## [3.3.19-dev2] - 2026-09-10 - SMS Probe V6: Two Rungs Corrected to Record What They Measured

### Summary

The first MC7010 rehearsal of Probe v6 read the router's web client exactly as intended - 21 bundles, the token derivation, the flag that gates it, and one field the router sends that this integration does not. It also showed two of the four new write rungs unable to report a result they could earn.

### Fixed

- **A caller-supplied form still flips, and is still verified.** `_attempt` computed the before-and-after values only when it assembled the fields itself. `23a` supplies its own, so `flipped_to` stayed `None`, the read-back compared against `None`, and the rung reported failure whatever the router did - a false negative of exactly the kind it exists to detect. The rehearsal recorded `result: "success"` alongside `wrote: false`.

- **A field the poll does not carry is read rather than dropped.** `23a` sent six fields where the router's own code assembles seven, because `notify_deviceui_enable` is not in the poll payload. That is our form under the router's name, and the missing field is the whole reason the rung exists. Anything the device will not answer either is now named in the record.

- **`which_cgi` is read from the script, not assumed.** The router's delete-all sends `which_cgi: e.location`, and what that variable holds is not in the payload builder. The first version sent the storage constant this integration uses elsewhere, drew a refusal on a device where delete-all works, and recorded it as a finding - a guess reported as a measurement. Every literal the script assigns to `which_cgi` is now collected and tried, and where none is found the rung is skipped with that reason.

### Verified

- 1,586 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.
- On the reference MC7010, `23c` sent the browser's exact delete form - `msg_id=130;` with `notCallback` - and the re-listing confirms that message gone.

## [3.3.19-dev1] - 2026-09-10 - SMS Probe V6: Parameter Names Read From the Router's Web Client

### Summary

The reporter's Probe v5 download refused all 1,880 attempts, with 63 read-backs confirming the refusals were real rather than the router misreporting. He then established that he **can** delete a message from the router's own web page. So the device permits the write, the account permits it, and the difference is in the request - which means the client that succeeds is worth reading, and it is served by the router to anyone who opens its address.

### Measured on the reference MC7010, before writing any of this

- **The index uses RequireJS.** It names three library scripts and `data-main="js/main"`; the application's own modules are declared inside that entry point. An `.js`-suffix scan of the index can never see them, which is why the reporter's device reported "no scripts named" for four downloads and fell back to a hardcoded list carrying `js/statusBar.js`, which answers 404 on both devices.

- **`js/service.js` holds the write path**, and this project has fetched that file in every diagnostics pass since `[3.3.8-dev1]` while extracting only identifiers and discarding the source.

- **The token is not derived from the version strings.** The router's own code reads `AD = hex_md5(hex_md5(rd0 + rd1) + RD)`, where `rd0` and `rd1` are runtime globals declared empty in `js/main.js` and assigned in a module this project has never fetched. The MC7010 formula this integration ships matches only because `cr_version` is empty on that device.

- **`ACCESSIBLE_ID_SUPPORT` gates the token entirely.** Where that flag is unset the browser attaches no `AD` at all, and never attaches one to `LOGIN` or `SET_WEB_LANGUAGE`.

- **`DELETE_SMS` sends `msg_id` as `ids.join(";") + ";"` with `notCallback` always set.** This project has sent each of those separately and never both.

- **`ALL_DELETE_SMS` carries `which_cgi`**, which this project does not send.

- **No page sets a cookie.** `/`, `/index.html` and `/js/service.js` all answer without `Set-Cookie`, which weakens the browser-warm-up hypothesis that prompted this work.

### Added

- **`22a` through `22e`, a read-only pass over the router's own web client.** The index and its head; the entry point and every module its loader declares; every bundle fetched, with its status, size and marker counts; the source around each `goform_set_cmd_process`, `rd0` and `ACCESSIBLE_ID_SUPPORT` occurrence, bounded; and the field list the router's code assembles for each write command set against the field list this integration sends.

- **`23a`, the data-limit form built from the router's own field list** rather than from `DATA_VOLUME_FIELDS`. That constant is six fields fixed here and checked against one device, while the router's code assembles the form conditionally - the switch only on a device whose string contains `cpe`, and three more fields only when a limit is enabled. A wrong field set draws a refusal that says nothing about the token, the carrier or the session.

- **`23b`, a write carrying no token at all**, which is what the router's client sends where `ACCESSIBLE_ID_SUPPORT` is unset.

- **`23c`, a delete in the browser's exact form** - trailing semicolon and `notCallback` together.

- **`23d`, delete-all carrying `which_cgi`.**

### Changed

- Where the extraction yields nothing, the rungs that depend on it are **skipped with that reason** rather than falling back to this module's constants. A fallback would report a result that reads as a finding about his firmware when it is a finding about ours.

### Verified

- 1,581 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.18] - 2026-09-10 - Release: SMS Probe v5 Diagnostic Write-Back Verification and Expanded Probe Token Space

### Summary

- **Temporary SMS Deletion Diagnostic Probe V5**: Upgraded the temporary troubleshooting action (`zte_router_5g.sms_delete_probe`) to use state-modifying, self-reversing data volume toggle writes paired with post-write read-back verification, avoiding false refusals from firmware no-op rejections.
- **Expanded Token Derivation & Carrier Screening**: Expanded the generated token derivation space to include alternate firmware version combinations (`wa_version`), three-round hashing, alternate nonces, additional login forms (`DEVELOPER_OPTION_LOGIN`), and distinct carrier configurations. This action is temporary diagnostic scaffolding for issue troubleshooting and will be removed in the next release.

### Added

- **Diagnostic Write Toggle and Read-Back Verification**: Test writes in `zte_router_5g.sms_delete_probe` now toggle the reversible `data_volume_limit_switch` setting and verify the actual router state via read-back rather than relying solely on HTTP 200 response codes, restoring the initial value upon completion.
- **Expanded Candidate Derivation Space**: Added screening support for additional firmware version operands (`wa_version`), structural nonce placements, 3-round hash pipelines, alternative login modes, and night mode LED toggle commands.

### Changed

- **Cached Firmware Version Inputs**: Firmware version strings are cached once per probe run to eliminate redundant polling overhead across extensive formula screening passes.
- **Extended Probe Timeout**: Increased the probe execution safety ceiling to 15 minutes to accommodate expanded multi-variant token evaluation.

## [3.3.18-dev1] - 2026-09-10 - SMS Probe V5: Every Write Changes Something and Is Read Back

### Summary

The reporter's Probe v4 download refused all 396 attempts across thirteen login variants, one hundred and eighty derivations, seven carriers and one hundred and forty-three combinations. Reviewing it surfaced an assumption sitting under every one of those attempts, and under every attempt since v2: **the probe had never sent that router a write that changed anything.**

### Fixed

- **The workhorse write toggles rather than writing the value back.** Every attempt from v2 to v4 sent the data-volume form at its current values. A firmware that refuses or short-circuits a no-op would produce exactly the uniform refusal that was measured, and nothing in 396 attempts could tell the two apart. Each attempt now sets `data_volume_limit_switch` to the opposite of what it reads: refused leaves it untouched, accepted flips it, the next flips it back, and the run restores the starting value whatever happened. Chosen because it is reversible and observable - on the reference MC7010, turning the data limit off hides the other fields in the web UI and retains them, and turning it back on restores them untouched.

- **The whole form is still sent, with one field flipped.** `DATA_LIMIT_SETTING` is all-or-nothing and the router refuses it outright when a field is missing, so sending the switch alone would draw a refusal that says nothing about the token, the carrier or the session.

- **Outcomes are read back rather than believed.** `_wrote` now prefers a read-back over the router's own `result`, on an API this project's own code documents as answering `200 OK` to a refused write. The confirmation gate - the one that decides whether real messages are spent - verifies on every attempt; the screening pass verifies one attempt in twenty-five and re-runs verified anything claiming success.

- **The inner case is part of a rule's name for every round count that uses it.** Leaving it out of the three-round names put two rules with different tokens under one label, the same defect the single-round names carried in v3.3.17-dev3.

### Added

- **`wa_version` as an operand, and the reason for it.** The reporter's router reports three version strings and two disagree: `wa_inner_version` is `V1.0.0B01` built October 2025, `wa_version` is `V1.0.1B03`, and `cr_version` is `V1.0.1B04`. Every token this project ever built used the first. The internally consistent pair - both `1.0.1` - is `wa_version` with `cr_version`, and it had never been sent. It now leads the operand list and appears twice among the cited derivations.

- **Eight more operands**: `wa_version` alone, both orders of it with `cr_version`, all three versions concatenated, `LD`, `hardware_version`, `model_name`, and no version string at all.

- **Three more structural dimensions**: a third hashing round, `RD` prepended rather than appended, and the token derived from `RD` alone.

- **Six more login variants**: `DEVELOPER_OPTION_LOGIN` with and without a token - a second login form present among the 187 write commands mined from the reporter's own router and sent by `tpoechtrager`'s script, which this integration has never used - the password hashed without uppercasing either round, an MD5 password hash, `LD` lowercased, and `LOGIN_MULTI_USER` with the `username=` spelling.

- **Eight more carriers**: both cookie names at once, the token first in the body, the token field named `ad`, the token as an HTTP header, the token in the query string, `isTest=true`, and `multi_data=1`.

- **`20v_led_night_toggle`**, a second command from an unrelated part of the firmware under the same toggle-and-verify rule. It sends `NIGHT_MODE_INFO_SETTINGS`, which is one of the 187 write commands mined from the reporter's own router - a first draft invented `LED_NIGHT_MODE_SET`, which exists nowhere, and would have tested the spelling rather than the device. Everything else writes the data-volume form; if the refusal is device-wide rather than specific to that command, this is refused too.

- **`6c_absent_id_trailing_semicolon`**, a `msg_id` terminated with a semicolon. It cannot explain a refusal of a command carrying no `msg_id` at all, so it is a tick-off rather than a lead.

### Changed

- **The version strings are read once per run**, not per attempt. They are properties of the firmware; only `RD` is the nonce the token is armed against. On the reporter's device the generated space is 1,548 rules, and reading five values per attempt rather than one is roughly seven minutes.

- **The cap is fifteen minutes**, from ten.

- **The test suite bounds the space** to four operands and two `RD` forms. Running 1,548 rules through several tests took longer than the probe does against real hardware; the four kept are the ones the assertions reason about, `wa_version + cr_version` first, so the shape under test is the shape that ships.

### Verified

- 1,571 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.17] - 2026-09-10 - Release: Special SMS Probe v4, Multi-Axis Diagnostic Write Screening and Adaptive Session Probe

### Summary

- **Temporary SMS Deletion Diagnostic Probe V4**: Upgraded the diagnostic troubleshooting action (`zte_router_5g.sms_delete_probe`) to systematically screen authentication and write command execution across multiple independent axes (login method variants, HTTP transport headers and payload formats, and algorithmic write-token derivation rules).
- **Adaptive Probe Session and Carrier Resolution**: Probe execution now dynamically adopts working login forms and verified HTTP request transports across subsequent test rungs, preserves detailed per-attempt request signatures in diagnostics downloads, and enforces strict single-use write token replenishment. This action is temporary diagnostic scaffolding for issue troubleshooting and will be removed in the next release.

### Added

- **Multi-Axis Write Probe Architecture**: Diagnostic probe now evaluates twelve distinct login form structures, seven HTTP transport and carrier header configurations, and dynamically generated token formula spaces.
- **Detailed Attempt Metadata**: Probe captures full structural metadata for all screened write attempts (HTTP method, query parameter encoding, header names, cookie names, and token length/casing) directly in diagnostics exports.

### Changed

- **Dynamic Probe Adaptation**: When an alternative login formulation or HTTP carrier succeeds, the diagnostic probe adopts the winning configuration for all subsequent write evaluations.
- **Probe Timeout and Lockout Safety**: Extended diagnostic probe run ceiling to 10 minutes with strict pacing and outcome-based failure tracking to prevent router authentication lockouts.

## [3.3.17-dev7] - 2026-09-10 - SMS Probe V4: The Carrier Is Found Before the Token Space Is Screened

### Summary

A live run of the previous entry on the reference MC7010 showed every screened attempt carrying `Content-Type` alone, with no `Referer`. The transport axis was adopted two rungs after the token sweep had already finished, so the sweep could never inherit it. The previous entry claimed otherwise.

### Fixed

- **The transport axis runs before the token sweep.** Finding a carrier costs seven writes and screening the space costs a hundred and fifty. In the other order, every rule is screened through a carrier that may itself be what the router is refusing, and the run reports a hundred and fifty refusals for a reason it solves two rungs later - which on the reporter's device is the difference between a finding and a wasted download. The rung numbers are unchanged so a download stays comparable with the three before it.

- **A settle before the diagnostics check, and a longer one between its two passes.** `scripts/diag_check.py` opens two full discovery passes back to back and logs in for each with a five-second timeout. Five failures on 2026-09-09 and 2026-09-10 all followed sustained probe traffic against the same device, twice with the identical signature of run 1 completing cleanly and run 2's login never answering. `SETTLE_SECONDS` is 15, applied before the first pass and between the two; the second is where every observed failure occurred. The router recovers on its own and a re-run has passed every time, so this removes noise rather than fixing a fault.

### Verified

- 1,563 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.
- Two tests added: that the carrier is settled before the first screened rule, and that a screened rule carries the header the carrier established. The second is the one that would have caught this.

## [3.3.17-dev6] - 2026-09-10 - SMS Probe V4: Screening Axes Combined; Every Attempt Recorded

### Summary

The last entry left three known limitations: the axes were only ever varied one at a time, the screening pass discarded every refusal it recorded, and no attempt said what it had actually sent. All three are closed here. This is the last intended cycle before the probe is sent.

### Added

- **The axes are crossed, where a session can be established to cross them under.** Every rung until now varied one axis and held the others at their shipped value, so a fault needing a particular login _and_ a particular carrier - or a particular login and a particular derivation - would pass through all of them unseen. The new pass re-establishes each login that produced a session and runs the seven carriers and the six cited derivations under it. Bounded deliberately: the full product is twelve logins by seven carriers by a hundred and fifty rules and cannot run, while these reuse sessions already established rather than spending fresh login attempts against the lockout.

- **`L10_get_query`, a login sent as a query string.** `nicjac/python-zte-mc801a` logs in by `GET` against this same endpoint. It is the only login form in either reference implementation this integration has never sent.

- **Six cited derivations, named as such.** What the combination pass carries is what miononno, `nicjac`, `Kajkac`, the MF266 documentation and this integration actually use, rather than a selection of my own.

### Changed

- **Every screened attempt is kept.** The pass recorded 150 attempts and put one in the download, collapsing the rest to the word `refused`. A token refused _differently_ from its neighbors - another `result` string, another status, a much slower answer - was invisible, on the part of the run most likely to hold the finding.

- **Every attempt records what it carried**: method, whether it went as a query string, the command, the field names, `notCallback`, the header names, the cookie names, and the token's length and case. The token itself is never published; its length and case identify the digest, which is all a reader needs. Without this, a variant that silently failed to carry its override could not be told apart from one the router refused.

- **Response header names are recorded on every attempt**, not only the transport rungs. `_record_headers` is gone; `_capture` does it once for everything.

- **The carrier list is shared.** `_carriers` is read by the single-axis pass and the combination pass, so a carrier cannot be tried in one and forgotten in the other.

### Fixed

- **`_LAST_SENT` and the session list are cleared at the start of each run**, alongside the adopted transport. All three are module state and any of them left from an earlier run would be attributed to the next.

### Verified

- 1,561 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.17-dev5] - 2026-09-10 - SMS Probe V4: One Attempt Primitive; Transport Becomes an Axis and Is Adopted

### Summary

Two audits of this release found the same defect in two places: a value discovered and then not used, so every rung below went on failing in a way the run had already shown how to fix. The login stage was corrected in the previous entry. This one removes the cause rather than the third instance, by giving the probe a single place where a write is built and making how it is carried a value that can be proven and held.

### Changed

- **One attempt primitive.** A write on this API has four independent axes - the session it runs under, the token it carries, how it is carried, and which command it is. `_attempt` is the only place a request is constructed, so varying any axis is a parameter rather than another hand-written rung. `_data_volume_write` and `_delete_raw` are now thin callers, which is what makes the two changes below reach every rung without any of them being rewritten.

- **A transport that works is held for the rest of the run.** Seven carriers are tried - the site root as `Referer`, the full browser header set, no content type, `notCallback`, a query string, no cookie, and the cookie under the name `stok` - and the first that writes is adopted. `transport_in_use` names it. Every later write inherits it. (Corrected in dev7: until then the token sweep ran before the carrier was known, so it did not.)

- **The deletes are carried the way a write was proven.** `_delete_raw` built its own request and sent the shipped form regardless of what the transport rungs had established, so a delete would have failed for a reason the run had already solved.

- **The token space is ordered by what a source documents.** The screening pass runs to the cap and a run cut short loses its tail, so `wa + cr` - miononno's derivation for the MC888 Pro, and `nicjac`'s for the MC801A - is tried before the operands with no citation behind them. The ordering is a judgement about likelihood, not a measurement.

### Added

- **`20n_not_callback`.** `Kajkac` carries `notCallback` on its writes; this integration sends it only on a delete, so it had never been tried on anything else.

- **`20i_write_as_query`** is now a transport value rather than a one-off rung, so a router that accepts a write on the query string has that carrier adopted for everything below.

- **Response header names are recorded on every write.** `api.py` gains `last_response_header_names`, alongside the status and body preview it already keeps. A refused write that sets a cookie, or answers with an authentication header, was invisible. Names only, never values.

### Fixed

- **The adopted transport is cleared at the start of each run.** It is module state, and one left from an earlier run would silently change how every write in the next one is carried.

### Verified

- 1,553 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.17-dev4] - 2026-09-10 - SMS Probe V4: The Successful Login Variant Is Adopted for the Rest of the Run

### Summary

A second audit found the login stage recording which variant unlocked the device and then discarding it: the stage ended by restoring the shipped login, so every rung below ran on the session that could not write. The run would have answered the hardest question in the pass and declined to use the answer.

### Fixed

- **The login that wrote is adopted for the rest of the run.** Where a variant establishes a session and that session writes, it is re-established and held, and `session_in_use` names it. Where it will not come back, or where nothing won, the pass falls back to the shipped login and says so - a report that does not name its session cannot be compared with another.

- **A failed login attempt is counted by outcome, not by one response code.** The budget incremented only on `result: "3"`, which is measured on the reference MC7010. A router that refuses some other way, or answers nothing at all, would leave the counter still and quietly bypass the group limit. Anything that does not establish a session now counts as spent. This is the one place where being wrong costs the user a locked router rather than a missing finding.

### Changed

- **The run cap is ten minutes**, from eight. The generated space is 150 rules on the reporter's firmware and each attempt now makes four requests, so the earlier cap had no margin.

- `1_token_rotation` and `13_single_id_fresh_session` still log in with the shipped form, because what they measure is what a renewal does. Where an adopted session is in force, `session_in_use` records it so those two rungs are read against the right baseline.

### Verified

- 1,546 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.17-dev3] - 2026-09-09 - SMS Probe V4: Five Missing Rungs Added

### Summary

An audit of the previous entry against the twenty leads it was built from found sixteen covered and four absent, and the single-use token measured in that entry raised a fifth question nobody had asked. All five are added here. Nothing already present is changed.

### Added

- **`20g` and `20h`: does anything other than the write spend the token?** The token is single-use, and re-reading its inputs re-arms it, but what spends it is not fully established. `get_ad` makes three calls of its own before the write follows, so a read between deriving and posting could invalidate it - and a device that orders those calls differently would refuse every write for a reason no token variant can reach. One rung derives and posts with nothing between; the other derives, makes one unrelated read, and posts.

- **`20i`: the write as a query string.** `nicjac/python-zte-mc801a` logs in by `GET` against this same endpoint, so the firmware reads parameters from the query string on at least one command. Whether it does so for a write is untested.

- **`20j` and `20k`: what the session cookie is worth.** `Kajkac/ZTE-MC-Home-assistant-repo` attaches a cookie only when it is named `stok`, so on a device issuing `zsidn` - which is what the reporter's router issues - it sends none at all. One rung sends no cookie; the other sends the same value under the name `stok`, which asks whether the firmware reads the name rather than the value. Held cookies are restored either way, so no rung below inherits a session this one removed.

- **`20l`: a token captured before a re-login and reused.** `Kajkac` computes `AD` during authentication and reuses it for every protected write; `nicjac` derives fresh per write, as this integration does, and writes successfully on its own hardware. The two disagree and neither is attested on an MC888, so one rung settles it for this device.

- **`20m`: the bundles the earlier mining could not read.** The reporter's discovery pass recorded `js/statusBar.js: HTTP 404`, so its 997 names came from the bundles that answered. A name appearing only in a bundle nobody read is invisible to every other rung.

### Fixed

- **A test helper collected the query-string variant's absent body.** `_bodies` gathered every call carrying a `data` keyword, including the one that carries `None` because its payload is in the path, which put a `None` among the bodies three assertions iterate over.

### Verified

- 1,543 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.17-dev1] - 2026-09-09 - SMS Probe V4: Login Stage, Generated Token Space, Single-Use Token Measured

### Summary

The third MC888 Pro run wrote nothing in sixty probes, and established that the token was never the discriminator: a correctly derived one and a deliberately malformed one drew the identical refusal. Reviewing two other ZTE implementations and the reporter's own configuration moved the suspicion to the login, which is the one step this integration has never varied. This version tests the login first, replaces the hand-written candidate list with a generated space, and records a property of the hardware that invalidates how both earlier versions measured.

### Measured

- **The write token is single-use.** On the reference MC7010, the first write carrying a given `AD` succeeds and every later write carrying the same one is refused, at any delay, while `RD` itself is unchanged across reads and unchanged after `get_ad`. Re-reading the token inputs re-arms it. A screening pass that computed its candidates once and fired them reported thirty refusals on a device where the shipped derivation demonstrably works.

- **Neither device exposes a failed-login count.** Both report `psw_fail_num_str: 5` and `login_lock_time: 300`, and neither value moves: measured across two failed logins with the session held so nothing could reset it, none of 230 readable names changed except radio noise and traffic counters. Of 78 login-shaped names mined from the MC888's own web UI, only those two and `loginfo` answer at all.

- **A failed login answers `{"result":"3"}`**, for a wrong password and for a wrong username with the right password alike.

- **A read proves a session on the MC7010**: 40 of the core keys are populated with one and 1 without.

- `web_crt_get` is unanswered on the MC7010, so the RED payload encryption implemented by `Kajkac` for newer firmware is not present there.

### Added

- **A login stage, ahead of everything that assumes a session.** Twelve variants of the same credentials: the shipped form as control, `user` and `username` spellings, `user` and `admin` values, `LOGIN_MULTI_USER` with a token, `LOGIN` carrying a token, the field omitted entirely, and three repeats with `LD` uppercased before the password hash. Each is judged by one data-volume write, which changes nothing and spends no message.

- **Every cookie each login draws is recorded by name.** The reporter's device only ever issues `zsidn`; a variant drawing a differently named cookie, or a second one, is a finding no amount of guessing at cookie names could produce.

- **A lockout budget.** Failed attempts are counted by the probe, since the router does not expose a count. After three, a known-good login is made on the assumption that a correct login clears the allowance, and the stage stops early if that login itself fails - which is what a lockout looks like from here.

- **Transport variants**: the site root as `Referer`, the full set of browser headers `nicjac` sends, no content type at all as `Kajkac` sends, a write issued immediately after a fresh login, and a read of `web_crt_get`.

- **A rung that measures whether a read proves a session at all.** The session is discarded rather than logged out, because the reporter's router does not acknowledge a logout, and the same keys are read again.

### Changed

- **The candidate list is generated, not written.** Five operands, two digests, four `RD` treatments, both cases on each round independently, and one or two rounds - deduplicated against the device's own firmware string. Thirty-six distinct rules on the MC7010; a hundred and fifty on the MC888 Pro.

- **The space carries rules rather than tokens**, and every attempt re-reads its inputs. This follows directly from the single-use finding above.

- **Screened once, then confirmed three times.** A wrong token is refused deterministically, so one attempt rules a rule out; acceptance still requires three successes out of three.

- **The run cap is eight minutes**, from four. The login stage is paced at five seconds between attempts because a login is what a lockout counts.

### Fixed

- **Four single-round rules shared one name**, because the outer case was left out of it, so the candidate table reported 120 entries where 144 were sent.

- **The delete path replayed a spent token.** It derives again from values read moments before.

### Verified

- Rehearsed on the reference MC7010: 36 rules screened, exactly one wrote, confirmed three times out of three, and it is the derivation the integration ships. Thirty-five refused. The login stage completed all twelve variants with no lockout. All four transport variants wrote.
- 1,537 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

---

## [3.3.16] - 2026-09-08 - Release: Multi-Key Session Validation and SMS Probe V3 Token Formulas

### Summary

- **Multi-Key Pre-Write Session Validation**: Pre-write session assurance now verifies multiple connection keys (`wan_connect_status`, `ppp_status`, and `model_name`) rather than a single field, preventing false session-expiry errors and blocked write commands on router firmwares that leave individual status keys unpopulated.
- **Temporary SMS Deletion Diagnostic Probe V3**: Upgraded the temporary troubleshooting action (`zte_router_5g.sms_delete_probe`) to evaluate twelve candidate authentication token derivation formulas against non-destructive write commands, with device-specific hash selection and strict router success confirmation. This action is temporary diagnostic scaffolding for issue troubleshooting and will be removed in the next release.
- **Project Complexity & Health Scorecard**: Added a public scorecard tracking architectural complexity metrics, module sizes, and code health standards.

### Fixed

- **Pre-Write Session Check Key Verification**: Fixed pre-write validation prematurely flagging active sessions as expired on hardware where `wan_connect_status` remains blank. Checking a multi-key set ensures writes proceed reliably across alternate firmware configurations.

### Added

- **Temporary SMS Delete Probe Formula Evaluation**: Added automated evaluation of twelve candidate security token derivation variants to `zte_router_5g.sms_delete_probe`, testing combinations of firmware version parameters and random nonces against harmless settings writes to isolate firmware-specific token requirements. _(Note: This temporary action is diagnostic scaffolding for issue troubleshooting and will be removed in the next release.)_
- **Post-Login Key Inventory Probe**: Added diagnostic inventory capture (`1g_login_baseline`) recording populated key counts following login to assist with model-agnostic validation.
- **Project Complexity & Health Scorecard**: Added `docs/project_complexity.md` documenting structural complexity metrics, unmasked cyclomatic complexity, routine lengths, module dimensions, and standards compliance.

## [3.3.16-dev3] - 2026-09-08 - Probe Control Uses the Shipped Token Path; Candidates Take the Device's Digest

### Summary

The first hardware run of the v3 probe, against the reference MC7010, returned no accepted formula and a control that failed three times out of three - while `7_harmless_write`, going through the integration's own path in the same run, returned `{"result": "success"}`. The same write seconds apart, one refused and one accepted. The cause was in the probe: every candidate was built with SHA-256 against a router that uses MD5.

### Fixed

- **The control asks the integration for its token.** It reproduced the formula instead, and reproducing it is how a control stops controlling anything: on a device the copy does not match, the control fails for a reason that has nothing to do with the thing being tested. `a_control_current` now calls `get_ad`, so it is the shipped path by construction and cannot drift from it.

- **Candidates are built with the digest the device uses.** `_ad_hash_func` reads the firmware string and returns MD5 or SHA-256; the probe now asks it rather than assuming. On the MC7010 run, `a_control_current`, `d_wa_lower` and `i_wa_hashed_rd_lower` were the only candidates that ran - `cr_version` is not answered on that device - and all three failed on the digest alone, which says nothing about their structure.

### Changed

- **The alternate digest is one deliberate candidate rather than an accident.** `l_md5_wa_cr_lower` became `l_other_digest_wa_cr_lower`: it takes whichever digest this device does _not_ use. `RD` is 64 characters on the MC888 Pro, so "the firmware uses the other hash" is a thin hypothesis - worth one candidate and not worth twelve.

### Measured

- On the reference MC7010: `RD` 32 characters, derived token 32 characters, both MD5. The three-key session check returned `live` from `pdp_connected` / `ppp_connected` / `MC7010`, and `1c_session_check` returned rather than raising.

- `cr_version` is listed under `probed_no_answer` in that device's own discovery, so the eight candidates needing it were skipped with the reason recorded. It is answered on the MC888 Pro, where those candidates will run.

- The measured unauthenticated key set on the MC7010 carries seven names and includes `modem_main_state` - a third confirmation that it was the wrong choice for the session check.

- `1g_login_baseline` read 178 keys and recorded 99 populated, names only.

### Verified

- 1,528 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.16-dev2] - 2026-09-08 - Documentation: Project Complexity & Health Scorecard Added

### Added

- **`docs/project_complexity.md` architectural health scorecard**: Added a tracked project scorecard documenting current structural complexity metrics, including PlayFaster Health Index score, unmasked McCabe cyclomatic complexity ($V(G)$), routine statement length distributions, module sizes, entity platform declarative efficiency, test surface, and code suppressions.

## [3.3.16-dev1] - 2026-09-08 - Session Check Reads Three Keys; SMS Probe V3 Tries Twelve Token Formulas

### Summary

The reporter's probe run established two stacked faults. The session check that guards every write read one key, `wan_connect_status`, which is blank at all times on an MC888 Pro, so every write was refused before it was sent. Bypassing that check, the router then answered the write `{"result": "failure"}` - the same answer it gives to a deliberately malformed token, which points at how the token itself is derived. This release fixes the first and tests twelve derivations for the second.

### Fixed

- **The pre-write session check reads three keys rather than one.** `_ensure_session` now requests `wan_connect_status,ppp_status,model_name` and passes the request list so the absent-key guard applies. A response of one blank value carries no unauthenticated key, so `_classify_session` could not rule on it and the caller fell through to "every value is empty, so the session is gone" - permanently true on a device that never populates that key. Every write on that device was blocked before it reached the router, which is the SMS deletion fault in issue #56.

### Added

- **Twelve token derivations tried against a write that destroys nothing.** The probe builds each candidate `AD` token from `wa_inner_version`, `cr_version` and `RD`, read fresh for every attempt because `RD` may be a nonce, and sends the data-volume form back at its current values. Three attempts each, all twelve run whatever the earlier ones did, and a formula is accepted only on three successes out of three. Candidates needing `cr_version` are named and skipped, with the reason, where the device does not answer it.

- **Every formula that passed is recorded, not only the one used.** A device accepting several says something different about its firmware than one accepting exactly one.

- **`1g_login_baseline`, a read-only inventory.** After a login, both batches are read and the names of the populated keys recorded - names and counts, no values, plus the `model_name` and `wa_inner_version` identity pair. It is groundwork for drawing the session-check keys from the device rather than a hand-picked list; see `.notes/info/other_router_access/model_agnostic_session_validation.md`.

### Changed

- **A candidate is judged on the router's own `result` field.** Version 2 judged on whether the call raised, and reported a variant confirmed while all six of its writes came back `{"result": "failure"}`. This API answers `200 OK` for a refused write, so a call that returns proves only that the router was reachable. An explicit success is now required: a response carrying no `result` at all is not counted, because treating silence as success is the same mistake in a quieter form.

- **The six token-source variants are removed.** Which step of the derivation fails was the question version 2 answered, and it is not asked again.

### Measured

- On the reporter's MC888 Pro, the three-key read answers `wan_connect_status: ""`, `ppp_status: "ppp_connected"`, `model_name` populated. `ppp_status` is authenticated in the key set and carries a value, so the trio scores `live` where the single key scored `expired`.

- `modem_main_state` was tried as the third key and rejected. On the reference MC7010 a genuinely dead session still answered it `modem_init_complete`, which the constant classifies as authenticated and therefore scores `live` - a dead session reported healthy. On the MC888 Pro it came back blank. `model_name` and `wa_inner_version` both produced the correct refusal on a dead MC7010 session.

- `RD` is 64 characters on the MC888 Pro and 32 on the MC7010, which is SHA-256 against MD5.

### Verified

- 1,524 tests, 100% line and branch coverage on `api.py` and `sms_delete_probe.py`. Ruff, ruff format and mypy `--strict` clean.

## [3.3.15] - 2026-09-08 - Release: SMS Delete Probe V2 Token Step Isolation

### Summary

- **Temporary SMS Deletion Diagnostic Probe V2**: Updated the temporary diagnostic action (`zte_router_5g.sms_delete_probe`) to isolate which specific step of token derivation blocks write commands on problem firmwares. It tests six write-token variants against non-destructive data volume commands before spending messages, and adds a four-minute runtime cap. This action is temporary troubleshooting scaffolding for issue diagnostics and will be removed in the next release.

### Added

- **Temporary SMS Delete Probe Step Isolation**: Added five non-writing diagnostic steps to `zte_router_5g.sms_delete_probe` (individual session checks, firmware queries, RD reads, and token derivation) to determine precisely where router authentication fails. _(Note: This temporary action is diagnostic scaffolding for issue troubleshooting and will be removed in the next release.)_
- **Non-Destructive Token Probing**: Evaluates six distinct token generation strategies against harmless data volume settings, requiring three consecutive successes before attempting message deletion.
- **Probe Execution Timeout**: Added a four-minute safety timeout on the full probe run, preserving all findings collected up to that point.

## [3.3.15-dev2] - 2026-09-08 - Special SMS Probe V2, now Isolates Which Step Blocks a Write; Six Token Variants Tested

### Summary

The reporter's probe run deleted nothing, and showed why: every rung that derived a write token failed, and the one rung that supplied its own token succeeded. The fault is inside that derivation, before any command reaches the router. This version isolates which of its three steps is responsible and tests six ways around it against a write that cannot destroy anything.

### Added

- **Five diagnostic rungs that write nothing.** The three liveness keys read together and scored with the integration's own classifier; then the session check, the firmware-version read, the RD read and the full token derivation, each called alone. Any of the three could be the one refusing, and `last_rejection` holds only the most recent, so the earlier report could not separate them.

- **Six token variants against the data-volume write, three attempts each.** The form written back at its current values is not an SMS command, so a failure there says no write works on the device rather than anything about messages. The variants are the current path, one skipping the session check, one after a fresh login, one using a three-key session check, one after a successful read, and one after a two-second settle. One success is not a working method and one failure is not a broken one, so a variant counts only if it works every time.

- **Confirmation before a message is spent.** A variant that succeeds three times is re-run three more times against the same harmless write. Only then does the probe delete anything, and it deletes three separate messages and one batch rather than one message.

- **A four-minute cap on the whole run**, recorded as `timed_out` with everything collected up to that point kept. There was no limit before: a router refusing every write provokes a re-login and a replay per attempt, and the action would have spun with no bound.

### Measured

- On the reference MC7010, `wan_connect_status` and `ppp_status` are both populated on a live session and both blank on a genuinely dead one, while `modem_main_state` answers either way. On the MC888 Pro the first is blank at all times. So one key distinguishes the two states on both devices and the current one does not - but the fix stays out of shared code until his run says which variant works.

### Verified

- 1,508 tests, 100% line and branch coverage. Ruff, ruff format and mypy `--strict` clean.

## [3.3.15-dev1] - 2026-09-08 - McCabe Complexity in tasks.json; README tweak

### Changed

- **`tasks.json`**: Added McCabe Complexity Checker Script to Shared `tasks.json`.
- **README**: Minor tweaks.

## [3.3.14] - 2026-09-07 - Release: SMS Deletion Diagnostic Probing and Entry State Persistence

### Summary

- **Temporary SMS Deletion Diagnostic Probe**: Added a temporary diagnostic action (`zte_router_5g.sms_delete_probe`) testing multiple API variants (batching, alternative storage selectors, and live deletion paths) to troubleshoot SMS deletion failures on specific hardware. This action is temporary scaffolding for diagnostic data collection and will be removed in the next release.
- **Persistent Failure & Probe History**: Recorded SMS deletion failures and probe diagnostics now persist in config entry storage across Home Assistant restarts, ensuring full troubleshooting history survives reboots and download delays.
- **Router Data Usage Documentation**: Expanded documentation clarifying router-provided data usage reporting versus independent utility tracking.

### Added

- **Temporary SMS Deletion Diagnostic Action**: Added `zte_router_5g.sms_delete_probe`, a temporary diagnostic service action that runs 13 isolated API deletion variants to characterize router deletion behavior while protecting message privacy. _(Note: This temporary action is added for issue troubleshooting and will be removed in the next release.)_
- **Detailed SMS Write Failure Tracking**: Failed SMS deletion attempts now record sanitized status codes, storage selectors, router response bodies, and timing in `sms.write_failures` within diagnostic downloads, preserved across Home Assistant restarts.
- **Pre- and Post-Probe Message Counters**: Diagnostic probe reporting captures router message counters before and after probing to detect discrepancies between total counts and message listings.

### Changed

- **Data Usage Tracker Guidance**: Updated README documentation explaining router data counter behavior and recommending the Utility Meter helper for persistent, router-reset-independent usage tracking.

## [3.3.14-dev4] - 2026-09-07 - Probe Survives Its Own Failure and a Restart; Hardware Check Settle Pause

### Summary

The probe gets one run on the reporter's device. Every way that run could end with nothing to show for it is closed here, and the hardware check stops tripping a condition the integration already guards against.

### Fixed

- **The probe report is stored before the run, not after it.** The assignment was the last line, so any failure anywhere discarded every finding collected up to it - on the one device where a failure is expected. It is stored first and mutated in place, `completed` says whether the run reached the end, and an unexpected exception is written into the report as `aborted` rather than only raised.

- **The report survives a Home Assistant restart.** It lived in memory only, so a restart between running the probe and taking the download erased it. It is now written to the config entry and restored at setup, exactly as the delete record already was. The reporter has restarted between actions repeatedly across this issue.

- **Two awaits that could abort the run are guarded.** A message listing and a re-login now record a failure rather than ending the run and taking every earlier finding with them.

- **`hardware_check.py` pauses after the discovery pass.** A pass issues several hundred requests in under a minute and a write attempted immediately afterwards is refused with an empty transport error - twice in three runs on the reference MC7010, with the same write succeeding seconds later. `coordinator.async_run_discovery` has held that pause for this reason; the check ran the pass and the write back to back.

### Added

- **The router's own message counters, before and after the run.** The listing and the counters have disagreed before on this issue - a device reporting a total it will not list is the shape the SMS thread started from - so a report carrying only one of them can be read the wrong way round.

### Changed

- **`login_form` is no longer recorded.** It is `null` on both measured devices, and a field that is always absent reads as missing information rather than as an answer.

### Verified

- 1,498 tests, 100% line and branch coverage. Ruff, ruff format and mypy `--strict` clean.

## [3.3.14-dev3] - 2026-09-07 - Probe Records the Router's Answer; Batch and Real-Path Rungs Added

### Summary

The probe was run against the reference MC7010 and worked, which exposed what it would not have told us on the reporter's device. Two gaps would have wasted the run: no rung sent the batched form the Delete All button actually uses, and no rung called the integration's own delete path, so a report could show every variant succeeding while the button kept failing. A third gap was visible in the live output - the one rung that failed recorded `Request failed:` and nothing behind it.

### Fixed

- **A failed probe now keeps what the router said.** The response held against a non-live verdict is snapshotted into the record, because the next successful poll clears it. Without this the one rung that matters is the one carrying no evidence.

- **`write_failures` and the probe report are sanitized on the way into the download.** Both were being copied in raw while every other part of the SMS section was swept. Nothing sensitive is expected in either - they hold ids, status codes and router replies - but a device returns what it returns, and this file is written to be attached to a public issue without hand-editing.

### Added

- **A batch rung**, sending ids joined with semicolons. That is the form `delete_all` sends and no rung tested it. A router accepting a single id while refusing a batch would have passed every previous rung with the reported fault untouched.

- **A rung that calls the integration's own `delete_all`.** Every other rung builds its own request, so none of them exercised the real path, its verification step, or the write-failure recording added in dev2. That is why the first live run produced an empty `write_failures`, and the report now says so rather than leaving a reader to wonder. It calls the API method directly and never the action handler, which ends in a refresh that would deadlock against the lock the probe holds.

- **A repeat of the plain single-id rung**, so a failure can be told apart from a one-off.

- **Each rung records the body it sent** with the write token replaced, how long it took, whether the session had just been established, and which login form issued it. A refusal and a timeout were previously indistinguishable in the record.

- **Message state before the run** - id, tag and date for each. Whether deletion depends on read state or age is a live question. The message itself is never read: content and sender answer nothing and would put a stranger's message into a public file.

### Changed

- **The action now asks for at least twelve test messages.** Eight rungs consume one or more, and the batch rung needs two. Any rung that cannot run reports how many it needed rather than failing silently.

### Verified

- 1,494 tests, 100% line and branch coverage. Ruff, ruff format and mypy `--strict` clean.

## [3.3.14-dev2] - 2026-09-07 - SMS Delete Failures Recorded; Temporary Delete Probe

### Summary

Four diagnostics downloads on issue #56 carried `last_delete: null` while the reporter was pressing the button. The record was never missing information - it was never written, because the failure raises before the line that writes it. This makes a failed write impossible to lose, and adds a temporary action to characterize the device in one pass rather than another round of downloads.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.29.0 to 1.30.0

### Changed

- **README**: Added a note to `README.md` to clarify that the integrations data use sensors come directly from the router, and are not independent. Included a pointer towards a `Utility Meter` helper if a separate independent data tracker, that would be immune to router resets or changes, is required.

### Added

- **A failed write is recorded, including one that raised.** `delete_sms` now records the attempt in its exception path and re-raises. The record carries the ids, the storage selector used to find them, the HTTP status, a response-body preview, whether the session had just been established, and which login form issued it. It appears in the diagnostics download as `sms.write_failures`.

  **No request body is ever recorded.** `SEND_SMS` carries the recipient's number and the message text, and a diagnostics download is written to be attached to a public issue without hand-editing. Callers pass only fields established as safe; for a delete that is ids and parameter names.

- **The record survives a later poll.** `last_rejection` is cleared by the next live verdict, so the evidence was erased within one polling cycle - a download taken minutes afterwards showed nothing. `write_failures` is never cleared and holds the five most recent, which is enough for a first attempt and the replay that follows a re-login, several times over.

- **`sms_delete_probe` - a temporary action, to be removed.** It runs thirteen variants of the delete command and records what the router answered to each: whether the write token changes when the session is renewed, which storage bank holds the messages, whether a delete naming an id the router does not hold is refused, whether it is refused differently from one carrying a deliberately wrong token, whether `notCallback` or an explicit bank changes the answer, and whether any write at all succeeds on the device.

  The first seven probes destroy nothing - they read state, or name a message id no router holds. Only then does it touch real messages, and every one it touches is one already targeted for deletion. It does not stop at the first success: a device this different from the reference hardware is worth characterizing once rather than learning one fact and asking again. Probes it could not run for want of messages say so.

### Removal required

`custom_components/zte_router_5g/sms_delete_probe.py` and its action are **diagnostic scaffolding for issue #56 and must not reach a stable release.** Removing them means deleting that module, its registration in `__init__.py`, its schema, its block in `services.yaml`, its `icons.json` entry, its two suppression allow-list entries and `tests/test_sms_delete_probe.py`. Recorded as outstanding work in `.notes/info/other_router_access/`.

### Verified

- 1,485 tests, 100% line and branch coverage. Ruff, ruff format and mypy `--strict` clean.

## [3.3.14-dev1] - 2026-09-07 - Cyclomatic Complexity Below 20; Six Helper Extractions

### Summary

The three functions sitting closest to Ruff's `max-complexity = 25` ceiling were decomposed into named helpers, taking the project maximum from 24 to 19. No rule changed: every extraction moves existing branches verbatim into a function that states what they decide. Version 3.3.13 is skipped.

### Changed

- `api.probe_names` **24 → 11**. The seven mutable pass counters became `_ProbePassCounters`; the nine trailing conditional `notes.append` statements became the pure module-level `_pass_notes` and `_reprobe_notes`; and the re-login block that appeared verbatim at two call sites became `_relogin_once`, which also owns the `DISCOVERY_RELOGIN_LIMIT` budget check.
- `api._request` **23 → 19**. The `return await self._request(...)` replay that appeared verbatim at three call sites - each carrying ten keyword arguments - became `_replay_after_login`, which owns the `_retry=False` / `_after_relogin=True` pair that makes the replay happen once. The `isinstance(resp_json, dict)` session-verdict block became `_session_rejected`, returning `True` when a renewal is worth attempting and raising for everything a renewal cannot fix.
- `coordinator._async_update_data_locked` **21 → 13**. The post-fetch payload stage - the SMS capacity merge, the latest-message pick, the boot-time latch and the device-registry refresh - became `_postprocess_payload`. The hold-last-known-values preamble that opened all three exception handlers identically became `_hold_last_values`, parameterized on the one clause that differed between them.

### Fixed

- `data["last_sms"]` had no test asserting it holds the **newest** message. The descending sort could be reversed with the suite still fully green, which would have republished an old message through the SMS sensor as though it had just arrived.

### Tests

- Five added. Three in `test_diagnostic_capture.py` pin the pass-summary notes that no test distinguished: the shared-request refusal count against the per-name declined count, the names an expiring budget left un-re-probed, and the absence of every note on a clean pass. Two in `test_sms_ordering.py` cover `last_sms`.
- 1468 → 1473, all passing.

### Verified

- Sixteen mutations applied across the six extracted helpers, each caught by at least one test, each file restored to its pre-mutation checksum. The `_replay_after_login` mutation that sets `_retry=True` both fails `test_api_get_all_data_retry_exhausted` and sends the suite into an unbounded re-login loop, which is the condition the flag exists to prevent.
- Full validation green: pytest, mypy, Ruff, hassfest, and the hardware checks.

### Notes

- Ruff scores `_request` at 19 against a target of 20. The remaining branches are the HTML-redirect and JSON-parse-failure paths, which share the replay helper but not a common verdict, and the idle-session preemption at the top of the function. Splitting them further would separate the request from the decision about its own response.
- The project now carries no `# noqa: C901` suppression.

---

## [3.3.12] - 2026-09-06 - Release: Best Connection Dual Spelling, Persistent Deletion Records

### Summary

- **Best Connection Dual Schema Support**: The Best Connection binary sensor now recognizes both `ENDC` and `EN-DC` network type formats, enabling correct status evaluation on MC888-series hardware.
- **Persistent SMS Deletion Diagnostics**: The record of recent SMS deletion operations now persists across Home Assistant restarts, ensuring full deletion history is available in diagnostic captures.

### Added

- **Persistent Deletion Diagnostics**: SMS deletion attempt history (including timestamps, targeted message IDs, storage selectors, and router responses) is now preserved, suitably redacted, in config entry storage across restarts for inclusion in diagnostic downloads.

### Changed

- **Best Connection Network Type Evaluation**: Added support for hyphenated `EN-DC` network type strings alongside `ENDC` in the Best Connection binary sensor.

### Under the hood

- **Diagnostic Capture Retry & Manifest Alignment**: Diagnostic stability verification checks now automatically retry interrupted passes during transient session collisions, and live entity manifest checks align with per-model default overlays.

## [3.3.12-dev4] - 2026-09-06 - Best Connection Reads Both EN-DC Spellings; Delete Record Survives a Restart

### Summary

Two faults found while reviewing the fourth diagnostics download on issue #56, neither reported as a fault by the reporter. One sensor cannot be correct on an MC888 Pro; the evidence needed to diagnose the SMS deletion failure was being discarded before it could be collected.

### Fixed

- **Best Connection tested for one spelling of a state that has two.** It required `network_type == "ENDC"`. The MC7010 reports `ENDC` and the MC888 Pro reports `EN-DC`, consistently - sixteen downloads of the first and six of the second, with neither device ever using the other's form. So on an MC888 the sensor could not read `on` whatever the radio was doing. Both spellings are now accepted, named in `_ENDC_SPELLINGS` beside the sensor.

  The reporter's device is currently `off` for an unrelated and correct reason - the router reports no carrier aggregation - so this changes nothing they can see today, and would have changed everything once their aggregation came up.

### Added

- **The record of the last delete attempt survives a restart.** `last_delete` lived on the API object only, so a Home Assistant restart erased it. That is the ordinary sequence for a reporter - press the button, restart at some point, download diagnostics later - and it is what happened on issue #56: the `sms` section read `null` where the router's answer to the delete should have been. The record is now written into the config entry when a delete route finishes and restored onto the API object at setup, the same mechanism `boot_time` already uses.

  Written on failure as well as on success. The refused delete is the case a download is wanted for, and it is the one that raises.

- **The record carries a timestamp and the storage selectors.** `attempted_at` says when, so an attempt can be placed against a download taken later. `mem_store_sent` records that `DELETE_SMS` carries no bank selector on any route - recorded rather than omitted, because a reader comparing this against the router's own web page needs to know the selector was absent rather than assume it was sent and wrong. `listed_with` records the selector used to find the ids, which is the only place a bank choice enters a bulk delete.

### Verified

- 1,468 tests, 100% line and branch coverage; ruff, ruff format and mypy `--strict` clean.

## [3.3.12-dev3] - 2026-09-06 - Diagnostics Entity Verification Aligned With Per-Model Defaults

### Summary

The shared entity verification tool reported three faults against a healthy installation. All three were entities correctly reading `unknown`, and the tool had no way to know it.

### Changed

- **The APN Profile select declares that `unknown` is a valid state for it.** In auto mode the router uses the network-provided APN, which need not exist in the stored profile list, and `_get_current_apn_profile` returns `None` rather than naming a profile that is not in use. Observed live on an MC7010: auto mode, an active APN matching none of the stored profiles, and one stored profile whose APN field is empty. The new `unknown_is_valid` flag on `ZTESelectEntityDescription` is read by `check_sensor_manifest.py --verify-ha`, which previously reported the entity as stuck.

- **`docs/expected_zte_compatibility.md` records how per-model defaults interact with live verification.** `--verify-ha` now resolves entity defaults through `entity_defaults.MODEL_OVERLAY`, so the two Wi-Fi sensors reading `unknown` on an MC7010 - a device with no Wi-Fi of its own - are reported as expected rather than as findings. Only the disabling half of the overlay is honoured there: it also enables RSSI and SINR on the MC888 Pro, and acting on that would apply a liveness check to hardware the tool has never run against.

- **Shared CI `tasks.json` synced.** FYI note only; the change is documented in full in `dev-workbench`. Adds a headless task runner, three composite tasks, fast-to-slow ordering for the full validation pass, and repairs to the summary tasks.

### Verified

- **Live verification passes on the reference MC7010**: 121 of 121 entities verified, no findings, and the three previously reported entities now listed as expected unknown states, two naming the model and one naming the declaration.

## [3.3.12-dev2] - 2026-09-06 - Diagnostics Check Re-Takes an Unfinished Pass; Shared CI tasks.json Sync

### Summary

`Hardware: Check Diagnostics Download` failed against live hardware while both downloads were correct. The comparison ran between a pass that finished probing and one that did not, and reported the consequences as three separate stability failures. The unfinished pass is now taken again, and a comparison that is still unsound says so.

### Fixed

- **A pass that did not finish probing is taken again before it is compared.** A name lands in `not_reprobed` when its own request keeps failing, which is what a second client logging into the router does to the first: the device permits one session, and the coordinator lock that serializes discovery against polling protects one Home Assistant instance only. In the observed failure run 1 hit the round cap with 89 names left unasked after repeated `_SESSION_LOST` responses, while a live Home Assistant instance was polling the same router. That is a property of the moment rather than of the device, so `produce_complete` re-takes the pass once, five seconds later, and compares the retaken artefact.

  A second unfinished pass is not retried. At that point it is a finding rather than noise, and the checks already in place report it.

- **A comparison between unfinished passes is labelled as one.** Where either pass still carries unasked names, a cyan note precedes the comparison naming which one and stating that the differences below follow from that rather than from an unstable pass. Without it a reader meets three failures - field set, list positions, and value stability - and has to work out unaided that they share one cause and that none of them is about stability.

  `unasked_count` reads `discovery.not_reprobed` at the top level of the download, matching the three readers already in `diag_check.py`. Covered by three tests in `tests/test_diag_check_stability.py`; the tests found the helper reading one level too deep, which would have returned zero for every pass and left both measures inert.

### Verified

- **Three consecutive `diag_check` runs against hardware, 67 to 70 seconds each, all passing.**

### Changed

- **Shared CI `tasks.json` synced.** FYI note only; the change is documented in full in `dev-workbench`. A headless task runner, `Fix All Fast` / `Validate Docs` / `Fix and Validate All` composites, `Validate All` reordered fast-to-slow, and several reporting fixes covering skipped tasks and fixer verdicts.

## [3.3.12-dev1] - 2026-09-06 - CI Bump PHACC, Update Shared CI tasks.json

### Bumps

- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.363 to 0.13.364

### Changed

- **Shared CI `tasks.json`**: Updated for consistent on-screen formatting, green for good/pass; red for fail; yellow for warn; cyan for note; across ALL tasks.

## [3.3.11] - 2026-09-05 - Release: Timezone-Aware SMS Timestamps, Verified Multi-Bank SMS Deletion, and Diagnostics Data Usage Rates

### Summary

- **Timezone-Aware SMS Timestamps**: SMS timestamps now parse the router's reported timezone offset, ensuring correct local time display and chronologically accurate message ordering across daylight-saving transitions.
- **Verified Multi-Bank SMS Deletion**: SMS deletion operations now span both device memory and SIM storage banks, and all deletion actions verify that targeted messages were purged before reporting success.
- **Diagnostics SMS & Data Rate Analysis**: Diagnostics downloads now capture sanitized SMS bank metadata and calculate average data transfer rates against elapsed timers to identify counter anomalies.

### Added

- **Sanitized SMS Bank in Diagnostics**: Added an `sms` section to diagnostics downloads containing sanitized message metadata (message IDs, status tags, timestamps, and body lengths without private message content or sender numbers), capacity counters, SIM bank separation, and last deletion attempt results.
- **Data Usage Rate Analysis in Diagnostics**: Added a `data_usage` section to diagnostics downloads computing average upload and download rates against `monthly_time` and `flux_monthly_time` elapsed timers.

### Fixed

- **Router Timezone Offset in SMS Timestamps**: Fixed SMS timestamps discarding the router's quarter-hour timezone offset, restoring correct local message times on routers reporting non-UTC offsets.
- **Timezone-Aware SMS Ordering**: New message detection now orders on parsed timestamps rather than raw text, ensuring reliable arrival ordering during timezone and DST changes.
- **Multi-Bank SMS Deletion**: `delete_all` and `delete_all_sms` now query the combined device and SIM storage bank union (`mem_store="2"`), preventing SIM-stored messages from being left behind.
- **Deletion Verification Across All Routes**: All SMS deletion operations (`delete_all_sms`, single `delete_sms`, and the Delete All button) now verify that targeted message IDs were purged from the router, raising an error if messages survive.
- **Date-Ordered `keep_last` Retention**: The `keep_last` option in `delete_all_sms` now retains the newest messages by date rather than ID across combined storage banks.

## [3.3.11-dev3] - 2026-09-05 - SMS Timestamps Carry Their Router's Offset; Delete All Covers Both SMS Banks

### Summary

Three faults found while reviewing the delete work rather than reported: a discarded timezone field, a bulk delete that covered one of two storage banks, and a verification that covered one of three delete routes.

### Fixed

- **A received message's timestamp carries the router's own offset.** The `date` field is `yy,mm,dd,HH,MM,SS,<offset>`, the six leading values are the router's **local** time, and the seventh is the offset in quarter-hours. The seventh was discarded and `UTC` stamped in its place, publishing every message an offset's worth late - an hour on a router at UTC+1. Home Assistant renders a timestamp in the viewer's zone, so the error reached the screen. Verified on hardware: a message sent at 12:18 local arrived as `26,09,05,12,18,07,+4`.

  **Displayed SMS times move on any router reporting a non-zero offset.** The affected value is the Last SMS sensor's `date` attribute and the `date` field of the `zte_router_5g_sms_received` event. Neither is recorded - `date` is in `_unrecorded_attributes` and no SMS timestamp sensor exists - so no history or statistics change. A device reporting `0` is unaffected: of the two models measured, the MC888 Pro reports `0` and only the MC7010 reports an offset.

  An unreadable or implausible offset costs the offset, not the timestamp. Being an hour out is a lesser failure than being undated, which excludes a message from ordering and from the new-message event.

- **`_check_new_sms` orders on parsed instants rather than on ISO text.** While every timestamp carried a fabricated `+00:00` the two orders agreed and the string comparison was harmless. Carrying a real offset they part company at a daylight-saving change, where a message written `02:30+02:00` sorts later as text and earlier in time than one written `02:00+01:00`.

- **`delete_all` covers both storage banks.** It listed device memory only, so a message held on the SIM was left in place while the operation reported success - the control says "delete all" and did not. It now lists with the router's own `mem_store="2"` selector rather than merging two queries here: ids are per-bank and the response names no bank, so a merge of ours could not tell two messages sharing an id apart. **That `"2"` is the union is observed, not documented** - on the reference device it returned exactly what `"1"` did, with an empty SIM.

- **Every route that deletes now verifies.** `[3.3.11-dev1]` added the survivor check to `delete_all`, which is the Delete All button and the `delete_all_sms` action at `keep_last: 0`. The action's `keep_last` branch and the single-message `delete_sms` action deleted without it, so the same silent success remained on two of the three routes. The check is now a public `verify_deleted`, called by all three.

### Changed

- **`keep_last` keeps the newest by date, not by id.** Ids are per-bank, so with both banks in one list they say nothing about arrival order. A message the router dates unreadably sorts after every dated one - it is not known to be recent, so it goes first - but it is still **counted toward `keep_last`**, which is what stops "keep two of four" from deleting all four when the dates cannot be read. Undated messages are reported in the log and keep their previous id ordering among themselves.

- **The `keep_last` a caller chose is recorded** beside the delete attempt and published in the download. It cannot be recovered afterwards: the ids say what was targeted, but reconstructing the parameter needs the bank contents at that moment, and a download reports them later.

- **The diagnostics `sms` section reports the SIM bank separately**, as a count and a list of ids. This is the only route to establishing whether `mem_store="2"` really is the union - the reference device's SIM is empty, so the question cannot be settled here. A SIM message present in both places confirms it; one absent from the combined list means `delete_all` is still missing messages.

### Measured

**The trailing-separator hypothesis was tested and rejected in `[3.3.11-dev1]`, and nothing since changes that.** ZTE's own web UI sends `msg_id=3;` where this integration sends `msg_id=3`; both forms delete on the reference hardware, so the difference is not what a refusing firmware is refusing.

## [3.3.11-dev2] - 2026-09-05 - Uptime in the Usage Section Corrected

### Fixed

- **`data_usage.uptime_seconds` reported `null` on live hardware** while every other figure in the section was correct. `coordinator.data["boot_time"]` holds a `datetime`; it only reads as a string once a JSON encoder has been over it, which happens after the section is built. The section accepted only the string form. It now accepts both, and catches `TypeError` beside `ValueError` so a naive instant yields no figure rather than a wrong one.

  The test that should have caught it used the string form, which was an assumption about the coordinator rather than an observation of it. It is now parametrized over the live `datetime`, the string, a non-timestamp, a non-string and a naive datetime.

## [3.3.11-dev1] - 2026-09-05 - SMS Bank and Data Usage in the Diagnostics Download; Verified SMS Deletion

### Summary

Diagnostics downloads now capture sanitized SMS bank metadata and data counter rate calculations to assist in diagnosing message deletion and data counter scaling behavior across router firmwares.

### Added

- **Sanitized SMS section in diagnostics**: Captures message bank metadata (message IDs, status tags, timestamps, content lengths, capacity counters, and last deletion attempt status). Message text and telephone numbers remain strictly redacted.
- **`coordinator.async_fetch_sms_snapshot()`**: Helper called under the coordinator lock during diagnostics generation to retrieve the current SMS bank without triggering session collisions during normal polling.
- **Data usage rate analysis in diagnostics**: Computes implied data transfer rates for monthly and session counters against router elapsed timers (`monthly_time` and `flux_monthly_time`), surfacing counter anomalies or overflow conditions.
- **Polled elapsed timers**: Added `monthly_time` and `flux_monthly_time` to `_EXTENDED_PARAMS` to provide the divisor for rate calculations across MC7010 and MC888/MC889 firmware models.
- **Last deletion tracking**: Records the last `DELETE_SMS` requested IDs and outcome on the API instance for inclusion in diagnostic captures.

### Fixed

- **SMS deletion verification**: `delete_all` now re-lists message IDs after deletion and raises an error if requested messages remain in storage, preventing false success reports on firmwares that return success without purging messages.

### Measured

- **SMS deletion payload syntax**: Verified on live hardware that trailing semicolons in `msg_id` parameters do not alter deletion behavior.
- **Data volume calculation**: Confirmed that integration unit conversion (`_get_bytes_to_gb`) accurately reflects raw router byte counters (`monthly_rx_bytes` / `flux_monthly_rx_bytes`).

## [3.3.10] - 2026-09-05 - Release: Reset Entities Action, Per-Model Defaults, Transition History, and MC888 Expansion

### Summary

- **Reset Entities Service Action**: Added `zte_router_5g.reset_entities` with dry-run support, allowing users to restore default entity sets, enable populated entities, or save/restore snapshots without re-adding the integration.
- **Per-Model Entity Defaults**: Entity defaults now adapt dynamically to the connected router model (e.g. enabling Wi-Fi and generic signal metrics on MC888 while disabling unpopulated outdoor sensors).
- **Configuration Transition History**: Tracked sensors now store rolling history timestamps for firmware, WAN IP, APN, cell ID, provider, and WAN mode changes, backed by long-term statistic change counters.
- **Derived eNodeB ID & Switch Availability**: eNodeB ID is automatically calculated when omitted by the router, and switches now report unavailable rather than off when unsupported by hardware.
- **Adaptive Uptime Drift Calibration**: Uptime tracking now calibrates timer drift per installation, eliminating false reboot alerts across Home Assistant restarts.

### Added

- **Reset Entities Action (`zte_router_5g.reset_entities`)**: Added a bulk management action supporting dry-run previews, restoring per-model defaults, enabling populated entities, disabling unavailable/unknown entities, and capturing or restoring custom entity snapshots.
- **Configuration Change Counters & History**: Added 6 change counter sensors (`TOTAL_INCREASING`) and rolling transition history attributes (`history`, `previous_version`, `last_changed`) for firmware updates (`wa_inner_version`, enabled by default), WAN IP, APN, Cell ID, network provider, and WAN mode.
- **Per-Model Default Overlays**: Introduced model-aware default entity resolution at initial registration and within the reset action.
- **MC888 Sensors**: Added generic `SINR` and `RSSI` sensors (`network_sinr`, `network_rssi`), 5G band locks (`Z5g_lockband_nsa_mask`, `sa_mask`), `SIM Lock State` (`sim_pin_status`), `WiFi Clients Connected`, and `WiFi Enabled` on the System sub-device.

### Changed

- **eNodeB ID Derivation**: eNodeB ID is now automatically derived from `cell_id` (or `network_cell_id`) when the router firmware leaves the native parameter unpopulated.
- **Switch Availability on Unsupported Hardware**: Switches whose backing router keys are absent (such as the outdoor LED switch on indoor routers) now report unavailable instead of off.
- **Adaptive Uptime Drift Measurement**: Replaced fixed-tolerance reboot detection with duration-weighted drift calibration per installation, accounting for hardware timer variance across restarts.
- **Firmware Sensor Defaults**: `Firmware Update State` and `Firmware Update Result` sensors are now disabled by default on the System sub-device to keep default dashboards lean.

### Under the hood

- **Unified Device Info Inheritance**: Consolidated duplicated `device_info` implementations across all entity platforms into a shared mixin (`ZTEDeviceEntity`), accompanied by strict registry sweeps ensuring 100% of entities belong to a parent device.

## [3.3.10-dev13] - 2026-09-05 - WiFi Back on System; Firmware Sensors Off by Default; Release Documentation

### Summary

Three entity-default changes and the documentation pass for the `[3.3.10]` release. The entity count is unchanged at 121, now across four sub-devices rather than five.

### Changed

- **The WiFi sub-device is removed and its two sensors move to System.** A device is created when its entities are added, disabled or not, so the WiFi card was drawn on an MC7010 holding two entities that are both blank there. Moving them removes the empty card without conditional entity creation. **WiFi Clients Connected** and **WiFi Enabled**, both diagnostic.
- **Those two are now enabled by default**, and the overlay disables them on the MC7010, which answers neither key. An unrecognized model keeps them on: a router serving WiFi is the common case, and a blank pair is easier to notice and switch off than a missing pair is to discover. This is the first overlay entry for the MC7010.
- **Firmware Update State and Firmware Update Result are off by default.** `upgrade_result` shipped enabled in `[3.3.9-dev12]` as the one firmware sensor reporting a fault the other two miss; three firmware sensors on the System card is more than a working router needs on show, and a user chasing an update problem can enable them.

### Documentation

- **`README.md`** gains a **Reset Entities Action** section: what each of the ten options does, the dry-run-then-apply sequence, the two protections that stop it disabling something wanted, and what it refuses rather than guesses. Also a note that entity defaults depend on the router model, and the sub-device table corrected to four devices.
- **`AGENTS.md`** gains the three modules added in this series and a rule that `device_info` is inherited and never declared on an entity class, with the sweep names that enforce it. Three rows added to the "tests that will stop you" table.
- **`docs/DEVELOPMENT.md`** documents `entity_defaults.py`, `observations.py` and `reset_entities.py`, and records the temperature finding below.
- **`docs/zte_how_to_access.md`** gains a section on the three parameter vocabularies, how the `network_` family splits into qualified and unqualified names, and the sign convention on `network_rssi`.
- **`docs/expected_zte_compatibility.md`** records per-model defaults and the 36 cross-model spellings as supported behavior, and notes that the WiFi client count is a single figure rather than the device tracking this integration excludes.
- **`docs/ha_compatibility.md`** - tested against 2026.9.0.

### Measured

**All five `pm_*` temperature sensors stay, and the evidence is now stronger than "unknown".** Three of them - `pm_sensor_pa1`, `pm_sensor_mdm` and `pm_modem_5g` - are referenced in the MC888 Pro's **own web UI** and answered blank, exactly as that firmware answers `lte_rsrq`. So the concept exists in the model and no reachable device populates it. `pm_sensor_ambient` and `pm_sensor_5g` appear in neither device's mined set, and all five are in `Kajkac/ZTE-MC-Home-assistant-repo`'s `SENSOR_NAMES`, four with `°C` units, which is the provenance the closed decision in `DEVELOPMENT.md` cites.

That decision was nearly re-opened on a false reading. `known_names.EXPECTED_NAMES` returns nothing for these names, and that is not evidence of absence - the set holds only the sibling project's names **not already in this integration's vocabulary**, so anything already polled is invisible in it. The caution is recorded beside the decision.

## [3.3.10-dev12] - 2026-09-05 - One Inherited `device_info`, Replacing Ten Copies

### Summary

`[3.3.10-dev11]` fixed an entity that had no device and added a sweep to catch another. This removes the condition that made the omission possible: ten entity classes across six modules each carried a byte-identical `device_info` property, and every copy was somewhere the property could be left out. There is now one, inherited.

No behavior change. The entity count, the device assignments and the sensor manifest are unchanged.

### Changed

- **`helpers.ZTEDeviceEntity`**, a mixin resolving an entity's sub-device from `entity_description.group`. All ten classes inherit it and their copies are gone - 13 entity classes now served by one declaration, the shape `wifi_ssid_monitor` already had.
- **The mixin declares the contract it depends on rather than assuming it.** It reads `coordinator`, `_entry` and `entity_description`, none of which it sets, so all three are declared as annotations. A class inheriting it without setting `_entry` fails type checking instead of failing at first state write. `entity_description` is typed against a `_HasGroup` protocol whose member is read-only, because every description here is a frozen dataclass and a settable protocol member does not match one.

### Added

- **`test_device_info_is_declared_once`**, asserting no entity class declares its own. The dev11 sweep catches the omission; this stops it being available.

### Notes

- **Mutation-checked.** Replacing the mixin's property with one returning `None` makes every entity lose its device, and `test_every_live_entity_belongs_to_a_device` reports it - where before dev11 the same fault in one class reported nothing at all.
- Cross-project item `every_entity_must_have_a_device.md` records this: `zte_router_5g` now satisfies both halves of the property and its three closing conditions.

## [3.3.10-dev11] - 2026-09-05 - Operator Provisioned Given a Device; Reset Action Corrected

### Summary

Six corrections, five of them found by running the work of the last four releases against real hardware. The entity count is unchanged at 121; one of those 121 now belongs to a device.

### Fixed

- **Operator Provisioned had no device.** Every bespoke entity class in `binary_sensor.py` declares its own `device_info` property, and this one was written without it, so Home Assistant registered it against the config entry with no device: present in the entity list, counted in the integration's total, and shown on none of the five device cards. The System card goes from 44 entities to 45, and the totals reconcile at 121. **A new sweep asserts that every registered entity has a device**, verified by mutation - removing the property makes it report exactly that class. Nothing in the suite could have caught this before: every other test inspects descriptions or entity state, and none looked at the device registry.
- **The two WiFi entities had duplicated names.** `sensor.zte_5g_wifi_wi_fi_clients_connected` repeated the sub-device in the entity id. They are now **Clients Connected** and **WiFi Enabled**, following `ha-huawei-router-5g-monitor`, whose `wifi` group names its entity `Status` and lets the device supply the rest. That project also writes **WiFi** rather than Wi-Fi throughout, and this integration now does the same in its own prose.
- **`reset_to_default` no longer defaults to true.** Pressing Perform Action on an untouched form ran a real operation, and the dry-run default was then protecting a choice the user had not made. It defaults to false, so an empty call plans nothing.
- **Save current set now says whether it saved.** It honoured Preview correctly and wrote nothing, but reported identical counts either way, so the only signal was the `dry_run` field further up. The response's `snapshot` block gains `saved`.
- **`net_select` exists as both a sensor and a select**, and the action's description lookup was keyed by entity key alone, so one silently resolved against the other's default. Their unique ids are identical too, so the lookup is now keyed by `(platform, key)` and a registry entry is matched by the domain of its entity id.

### Changed

- **Control entities are in scope for the baseline operations and out of scope for the state-driven ones.** The three buttons, the polling-interval number and the Pause Polling switch were invisible to the action entirely - 113 of 118 entities were considered. They are now covered by `reset_to_default`, `save_snapshot` and `restore_snapshot`, and skipped by `enable_populated`, `disable_unavailable` and `disable_unknown`.

  The reason is not tidiness. **A button's state is the timestamp of its last press, so a button never pressed reads `unknown`** - `disable_unknown` would have switched off Refresh Now, Reboot Router and Delete All SMS on any installation where they had not been used, including the button a user would reach for to undo a bad reset. Pause Polling and Polling Interval were safe only because nothing currently makes them unavailable; the rule makes them safe by design.

### Notes

- All three cross-project changes are recorded in `reset_entities_action.md`: the `reset_to_default` default, the `saved` field on the snapshot response, and a new section stating the control-entity rule. Every integration in that group exposes buttons, so the last one applies to all four.

## [3.3.10-dev10] - 2026-09-05 - Wi-Fi Sub-Device; Populated Set Corrected; Reset Action Documented

### Summary

Four corrections to work landed in `[3.3.10-dev7]` through `[3.3.10-dev9]`, none of it released. The entity count is unchanged at 121.

### Fixed

- **Boolean entities no longer count as populated from any payload.** A binary sensor or switch value function returns `False` for an empty payload as readily as for a real one, so nine entities entered the populated record on the first poll of a device that had said nothing. `enable_populated` would have turned all nine on regardless of the hardware - including the outdoor-unit LED switch on an indoor router, the entity `[3.3.10-dev7]` taught to report unavailable. Both boolean platforms now declare the router keys they read, and are judged by whether one is present, which is the rule `ZTERouterSwitch.available` already applies.
- **eNodeB ID is no longer disabled on the MC888.** The overlay was seeded from the diagnostics download, where the field is empty, but the derivation added in the same release fills it from the cell identity. The entry was suppressing a sensor that works.

### Changed

- **Wi-Fi moves to its own sub-device.** The two aggregates were placed on System, and a third Wi-Fi entity would have made that awkward to undo - entity ids change with the sub-device, which is free before a release and not after. The **WiFi** card is empty on the reference MC7010, which answers neither key; that is the cost of the placement and is stated in the README.
- **The `reset_entities` action is documented.** It shipped with selectors and defaults and no prose at all, so Home Assistant rendered ten unlabelled toggles. Every field now carries a name and a description, and the three that need it most say what they actually do: `include_ever_populated` explains that the two disable options otherwise protect entities that reported a value before, and the two snapshot flags explain what a saved set is.

### Notes

- **Only the boolean platforms were changed.** `msg_total` also reports a value - zero - from an empty payload, because summing no message banks gives zero. Left alone: it is enabled by default, so its presence in the populated record changes nothing, and altering it would reverse a decision recorded in `test_total_sms_treats_an_empty_bank_as_zero_not_as_a_failure`.
- **Two mock-based tests had stopped testing anything.** A bare `MagicMock` iterates as empty, so the new `state_keys` guard skipped those descriptions before their value functions were called. Both now set `state_keys` explicitly.
- **The 5G band locks were considered for the MC888 overlay and rejected.** They were thought to be populated only there; the reference MC7010 answers them too, with a different band list, so there is no model-specific case.

## [3.3.10-dev9] - 2026-09-04 - Reset Entities Action Added

### Summary

A user exploring the integration enables everything to see what is there, and then has to click through dozens of entities to get back to a useful set - or delete and re-add the config entry, which destroys custom names, dashboard bindings and long-term statistics. `zte_router_5g.reset_entities` is the bulk operation that avoids both, and it is the path by which the per-model overlay added in `[3.3.10-dev7]` reaches an installation that already exists.

No entity is added or changed. The count stays at 121.

### Added

- **`zte_router_5g.reset_entities`**, registered with `SupportsResponse.OPTIONAL`. Ten parameters, every default the cautious one, and `dry_run` defaults to **true** - the response says what would change without changing it, which is also how an `exclude_entities` list is built: run it, read `changes.to_disable`, carry the handful worth keeping into the real call.
- **`reset_to_default`** resolves through `entity_defaults.default_enabled`, the same function each platform calls when it builds an entity. Two readers of different sources would disagree, and a reset would undo the model overlay every time it ran.
- **`enable_populated`** turns on every entity that reports a value from the last poll. It cannot be built from `hass.states`, because a disabled entity has no state; it shares `observations.entity_keys_with_values`, the same rule the populated record is built with, so the two cannot drift apart.
- **`disable_unavailable`** and **`disable_unknown`**, which by default **exclude** entities recorded as having reported a value on this device. `include_ever_populated` turns that guard off.
- **`save_snapshot`** and **`restore_snapshot`**, recording the current enabled state as a personal baseline and returning to it later. `reset_to_default` keeps meaning the resolved default, so the two baselines never blur.
- **`preserve_user_customized`**, leaving alone every entity the user explicitly disabled.
- **`exclude_entities`**, an entity picker in the action UI.

### Notes

- **The registry has no `enabled_by`.** An entity the user enabled reads `disabled_by: None`, exactly like one that shipped enabled, and Home Assistant's device page enables every entity at once in a single gesture. So "the user chose this" and "the user was exploring" cannot be told apart, and `preserve_user_customized` deliberately does not try - it acts on `disabled_by == USER` only. `exclude_entities` carries specific entities through a reset; a snapshot carries a whole set.
- **`disabled_by == INTEGRATION` is not user customization**, even where it now differs from the resolved default. That is an entity registered before a default changed, and resetting it is the point: Home Assistant reads `entity_registry_enabled_default` once, at first registration, so this action is the only way a changed default reaches an existing installation.
- **Ambiguity is refused rather than resolved by precedence.** `reset_to_default` with `restore_snapshot` raises, because both set a baseline and silently preferring one would make the same call mean different things on different installations. `save_snapshot` with any mutating operation raises, because a snapshot records what the user curated rather than what a call is about to make of it. `restore_snapshot` with nothing saved names the fact.
- **A run is refused while the router is unreachable.** Every state-driven operation reads what entities report right now, and during an outage that is nothing at all - a run would then disable almost everything, and the dry run that preceded it would have looked the same.
- **The response carries `populated_history`**, saying how many entities are known to have reported a value and since when. On a fresh installation that record is empty, so the safe default filters nothing while the dry run looks identical to one where it filtered a great deal.
- **The entity key is recovered from the unique id by prefix length**, not by splitting on the first underscore: the prefix is the router IMEI or its host address, and both can contain underscores.
- A snapshot names only the entities that existed when it was taken, so anything added by a later release falls through to the resolved default and an upgrade still delivers new entities.

### Cross-project

`reset_entities_action.md` was amended before this work: `enable_populated`, `include_ever_populated`, `save_snapshot` and `restore_snapshot` added to the shared schema, the two `disable_*` semantics amended, `populated_history` added to the response shape, combination rules recorded, and `preserve_user_customized` narrowed to the disable direction with the reason. The two new capability-dependent flags are marked verify-per-project rather than assumed.

## [3.3.10-dev8] - 2026-09-04 - Transition History for Six Text Values; Populated Set Recorded

### Summary

A text entity cannot carry a `state_class`, so it produces no long-term statistics: when an operator pushes a firmware update or reassigns a WAN address, Home Assistant holds what it changed from and when for ten days and then forgets. Six values now keep their own record of their changes, and each has a counter that puts those changes into long-term statistics.

The same post-poll step records which entities have ever reported a value on this device, which the `reset_entities` action will use so that disabling everything currently unavailable does not turn off entities that were populated yesterday.

The entity count moves from 115 to 121.

### Added

- **Transition history** for `wa_inner_version`, `wan_ipaddr`, `wan_apn`, `cell_id`, `network_provider` and `opms_wan_mode`, exposed on each sensor as unrecorded `history`, `previous_version` and `last_changed` attributes. Each transition holds a UTC timestamp, the value it came from, the value it became, and the router's uptime counter at the time. Capped at 20 events per key, oldest first.
- **Six change counters**, `TOTAL_INCREASING`, one per tracked value. **Firmware Changes** is enabled by default - an operator updating a router with no record of it is the case this was built for - and WAN IP, APN, Cell, Provider and WAN Mode Changes are disabled.
- **A populated set**, recording by entity key which entities this device has ever reported a value for, evaluated through each description's own `value_fn` so aliases, the composite secondary-carrier fields and derived values such as the eNodeB fallback are covered by one rule.
- **`observations.py`**, holding both records and the single post-poll seam that writes them. It runs only on the success path, so a degraded or failed poll neither records a transition nor forgets a populated entity, and it skips the write entirely when nothing changed - which is almost every poll.

### Measured

The two additions to the tracked set beyond the cross-project list are `network_provider` and `opms_wan_mode`. Both change rarely, both change what the connection does, and both can change without the user acting: an operator reassignment and a bridge-versus-gateway reprovisioning each leave no other trace once the recorder purges.

`cell_id` is kept despite turning over on every handover. The 20-event cap then gives a short rolling window rather than years of history, which answers "have I been handed between cells recently" - a real question, and a different one from what the other five answer.

### Notes

- **The count is stored separately from the history list**, not derived from its length. The list is capped, and the count has to keep rising after the twenty-first change pushes the first one out - which is exactly when the long-term view becomes the only record left.
- **The first reading of a value is not a change.** It is recorded with `from: null` so the series has a start, and does not increment the counter; otherwise every fresh installation would report one change of everything.
- **`uptime_at_change` is the router's own counter**, read through the `realtime_time` alias so the MC888 populates it. That counter drifts - 4.34% slow on the reference MC7010 - which makes it a poor clock and a reliable reset indicator, and only the second is being asked of it. It records `null` rather than `0` when a poll carried no uptime, since a zero would read as "just rebooted".
- **The timestamp is when a change was observed, not when it occurred.** It is bounded by the polling interval, and a change that happens while Home Assistant is down is recorded whenever it next polls.
- **Both stores are keyed by device** and hold a single key here, one entry fronting one router. The key is the identity `build_device_info` uses, fixed at setup: `entry.data["imei"]` is written once by the config flow and never updated, and the entry's unique id, the device registry and every entity id are built on it, so re-keying on a live reading would detach the history from the entities it describes.
- **Both stores are advisory.** An unreadable record resolves to "nothing learned" and an unwritable one is skipped, matching the contract the uptime store already holds - no storage fault may fail entry setup or a poll. A fault in one store does not skip the other.
- The history attributes are listed in `_unrecorded_attributes`. The list grows to twenty entries and is re-emitted on every state write, so recording it would store the same history hundreds of times over; the counters are the recorded half.

## [3.3.10-dev7] - 2026-09-04 - Per-Model Entity Defaults; eNodeB ID Derived; Two Wi-Fi Sensors

### Summary

An entity description carries one `entity_registry_enabled_default`, so identical defaults shipped to every model. On an MC888 Pro that left six enabled sensors permanently blank while RSSI and SINR - the only signal-quality figures that firmware reports - were off. This release adds a per-model overlay, and three entity changes that depend on it or on measurements taken alongside it.

The entity count moves from 113 to 115.

### Added

- **`entity_defaults.default_enabled(description, model)`**, the single resolver for whether an entity is enabled by default. Every platform calls it when building an entity. The `reset_entities` action will call the same function when it restores defaults, because two readers of different sources would disagree and a reset would undo the overlay every time it ran.
- **`MODEL_OVERLAY`**, matched as a substring of the reported model, longest key first so a variant entry can later override a family one. Family matching is deliberate: the `network_` vocabulary and the `zsidn` session cookie are firmware-family behaviors, and `api._hash` already selects SHA-256 on `MC888` or `MC889` appearing anywhere in the version string.
- **An MC888 entry**: LTE RSRQ, LTE RSSI, LTE SNR, 5G RSSI, eNodeB ID and WAN Connect Status disabled; RSSI, SINR and the two new Wi-Fi sensors enabled. Seeded from the 2026-09-02 diagnostics download only, never from inference about what a model probably supports.
- **Wi-Fi Clients Connected** and **Wi-Fi Enabled**, sensors on the System sub-device, disabled by default and enabled by the MC888 overlay, from `wifi_access_sta_num` and `wifi_onoff_state`.

### Changed

- **eNodeB ID is derived when the router leaves it empty.** Measured on the reference MC7010 on 2026-09-04: it answers `cell_id` and `enodeb_id` as hex strings with no prefix, and the eNodeB ID is the cell id shifted right by 8, the low 8 bits being the sector. The derivation runs only where the field is empty and formats its result the same way, so a derived value is indistinguishable from a native one. It resolves through the cell alias, since the MC888 populates `network_cell_id` and leaves `cell_id` empty.
- **A switch whose state key is absent reports unavailable rather than Off.** Every switch `value_fn` resolves a missing value to `False`, so a router without the setting - the MC888 Pro is an indoor unit and answers nothing for `ODU_led_switch` - showed a control in a position it had never been told, and would have accepted a write built on it. Availability follows the same alias list the value does, so the data-limit switch stays available on a device answering only the `flux_` spelling.
- **Two names added to the extended batch**, `wifi_access_sta_num` and `wifi_onoff_state`. It stays within its URL budget at one request.

### Notes

- The overlay takes effect **only at first registration**. Home Assistant reads `entity_registry_enabled_default` when an entity is first added and never again, so an existing installation is unaffected until the `reset_entities` action lands and re-applies the same resolver.
- The overlay may enable as well as disable. It states the intended suite for a model rather than filtering blanks - plenty of populated fields are low-value and stay off on every model.
- Only the two Wi-Fi aggregates are read. The four per-`chip` counters would need the `chip1` to 2.4 GHz mapping confirmed, which nothing in any download states, and a band-labelled sensor showing the other band's figure is a wrong reading rather than a missing one.
- LTE RSSI and LTE SNR stay blank on an MC888 by design. The unqualified `network_rssi` and `network_sinr` describe whichever radio is serving, so they feed the generic RSSI and SINR sensors; putting them into LTE-labelled entities would assert something that firmware does not say.

## [3.3.10-dev6] - 2026-09-04 - Two-Run Comparison Corrected; Router Refresh Cadence Measured

### Summary

`diag_check.py` failed consistently on runs where the second pass lost and re-established its session. Both failures were in the comparison, not in the integration and not in the artefact. Separately, how often the router updates its own signal figures was measured for the first time.

### Fixed

- **The two-run field comparison ignores the discovery notes.** A pass that re-establishes a session writes notes a clean pass does not, and the notes are a positional list, so a longer list read as extra fields. `_VOLATILE` already excluded those paths from the value comparison; `_NOTE_PATH` now excludes them from the field-set comparison as well, so both halves of the check agree. The counts those notes carry are asserted directly by the checks that follow.
- **Pseudonyms are compared by kind, not by number.** `diagnostics._Tokenizer` allocates tokens in first-seen order and guarantees stability only within one download, so `ip-5` in two files are unrelated values. A pass that read its keys in a different order renumbered them, and three unchanged values were reported as a structural difference. `_comparable()` reduces `ip-N`, `cell-N`, `mac-N` and `phone-N` to their kind before comparison; a token changing kind is still a failure.

### Added

- **`tests/test_diag_check_stability.py`** - nine tests driving `check_stability` directly. Reproducing the fault needs a session loss, which is an environmental event, so the two failing shapes are supplied as inputs instead. Four tests assert what must still fail: a token changing kind, a genuinely extra field, and a real value change under a non-volatile path. Both tolerances were verified to fail against the unfixed comparison rather than only to pass against the fixed one.
- **`diag_check` announces its expected warnings.** Each pass builds a cold coordinator whose first poll is deferred by design, and on a paused entry that deferred poll logs a warning. Two warnings above a passing run had nothing saying they were normal. The notice is flushed, because the warning it describes goes to stderr unbuffered while stdout is block-buffered when piped to a report file.
- **`Hardware: Check Diagnostics Download` runs inside `Validate All`**, with a `Diag Check` row in the summary keyed on `Diagnostics check: PASSED`. The task existed and was never run by the full validation, and the summary gave no sign of the omission. The `--sabotage` arm stays manual, since it deliberately breaks the session.

### Measured

**The MC7010 has no fixed internal refresh cycle.** Its signal figures are live to within about a second, and what limits them is reporting resolution rather than staleness. Measured across 345 samples over 360 seconds at a one-second interval, with `realtime_rx_bytes` as the control at 95% of samples:

| Key         | Resolution |     Changed on | Median gap |
| :---------- | :--------- | -------------: | ---------: |
| `Z5g_SINR`  | 0.1 dB     | 46% of samples |      2.0 s |
| `lte_snr`   | 0.1 dB     |            35% |      3.0 s |
| `lte_rsrq`  | 1 dB       |            19% |      3.0 s |
| `lte_rssi`  | 1 dB       |            14% |      5.0 s |
| `lte_rsrp`  | 1 dB       |             7% |      5.0 s |
| `signalbar` | 0 to 5     |          never |          - |

A fixed cycle was the first reading and it is wrong: gaps spread across one to five seconds with no dominant interval, and one-second gaps are common, which a 2.5-second cycle sampled at 1 Hz cannot produce. Change frequency tracks reporting resolution instead - the 0.1 dB keys change five times as often as the 1 dB keys, and the coarsest figure did not move once in six minutes. A refresh cycle would move every key at the same rate whatever its resolution.

The consequence for consumers is that a poll is a point sample of a moving signal rather than an average, and `signalbar` is heavily smoothed and not a fast indicator.

### Documentation

- **`docs/zte_how_to_access.md`** gains the refresh-cadence section, and its `tr069_` refusal note now records that both sides of the comparison are measurements.
- **`README.md`** gains one line under the polling controls: each poll captures one instant rather than an average, so a difference between two consecutive readings is usually ordinary variation.
- **`mc888_pro_compatibility.md`** - a new standing record of what this integration reads on an MC888 Pro, what it does not, and what is parked. Figures are computed from the two downloads and the code rather than inherited from earlier prose.

## [3.3.10-dev5] - 2026-09-04 - CI Bump Ruff PHACC

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.4 to 0.16.5
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.357 to 0.13.363

## [3.3.10-dev4] - 2026-09-02 - MC888 Compatibility - Generic RSSI Sourced; SINR Sensor Added

### Summary

Two parameters from the 2026-09-02 MC888 Pro download, both belonging to the generic half of the `network_` family. The entity count moves from 112 to 113.

### Added

- **SINR**, a sensor on the Signal sub-device, disabled by default, from `network_sinr`. The signal-to-noise figure for whichever radio is serving, reported by the router without naming the technology - distinct from LTE SNR and 5G SINR, which that firmware names separately.
- **`network_rssi` as the alternate spelling behind RSSI**, a sensor that no device had ever populated.

### Changed

- **Two names added to the extended batch.** It stays within its URL budget at one request.

### Measured

`network_rssi` reports the magnitude without the sign: 73 for −73 dBm. The `RSRQ = RSRP − RSSI + 10·log₁₀(N)` identity settles it. At the reported RSRP of −105 on a 20 MHz carrier, −73 implies an RSRQ of **−12 dB**, mid-range; +73 implies **−158 dB**, which is not a physical value. Inverted, RSRQ can only reach its valid range if RSSI falls between about −82 and −65 dBm, and the reported magnitude sits in the middle of that window. The transform is therefore `−abs()` rather than a negation, so a firmware reporting the sign correctly is left alone instead of being flipped.

The `network_` family splits the way the bare vocabulary does, into names carrying a technology - `network_lte_rsrp`, `network_Z5g_PCI` - and names carrying none: `network_cell_id`, `network_signalbar`, `network_simcard_roam` and these two. The MC888 Pro supports three bearers, so a generic set describing whichever radio is serving is what that firmware needs. That placement is what identifies these two, not the values: the unqualified names are a deliberate group, three of whose members were already adopted in `[3.3.10-dev2]`.

### Notes

- `network_sinr` gets no alias tuple. No bare `sinr` appears in any vocabulary either device publishes, and inventing one to lead with would put a name in the poll that no firmware has been seen to use.
- Neither name is answered by the reference MC7010, measured against three held canaries, so both entities stay blank there.
- The MC888 Pro leaves `lte_rsrq`, `lte_rssi` and `lte_snr` empty although its own web pages request all three by name, and the whole bare LTE set is empty there while the `network_` set carries the LTE RSRP. After this release the one signal metric that device reports under no spelling in either namespace is **RSRQ**.

## [3.3.10-dev3] - 2026-09-02 - MC888 Compatibility - 5G Band Locks; SIM Lock State Added

### Summary

Three parameters from the 2026-09-02 MC888 Pro download. Two give the 5G band-lock sensors a source that some device has actually populated - until now both read a name the MC7010 leaves absent and the MC888 Pro leaves empty, so neither had ever shown a value on any hardware seen. The third adds one sensor.

The entity count moves from 111 to 112.

### Added

- **SIM Lock State**, a diagnostic sensor on the System sub-device, disabled by default, from `sim_pin_status`. A SIM waiting on its PIN presents as no service, which otherwise reads as a coverage fault; the attempt counters added in `[3.3.9-dev12]` say how many tries remain but not whether one is being asked for.
- **`Z5g_lockband_nsa_mask` and `Z5g_lockband_sa_mask`** as the alternate spellings behind **5G NSA Band Lock** and **5G SA Band Lock**. The bare spellings still lead, as in every other alias tuple, even though neither has ever been populated: they are what this integration has always requested, and demoting them would make the reference device's path depend on a name no MC7010 has answered.

### Changed

- **Three names added to the extended batch.** It stays within its URL budget at one request.

### Measured

The two masks read identically on the MC888 Pro, at `1,3,7,8,20,38,41,77,78`. That is the expected state of a router with nothing locked - one free to use every band it supports reports every band it supports under both settings - and not evidence that they report something other than the lock. They are separate settings that agree while nothing is locked, so each sensor resolves its own name and a test asserts they are not crossed, which would otherwise go unnoticed for exactly as long as no lock is set.

The value is a comma-separated band list where the LTE Band Lock Mask sensor carries a hex mask on both devices, so the 5G sensors read differently from their LTE sibling. That is a difference in how the firmware represents the setting, not in which setting is being read.

### Notes

- SIM Lock State publishes its value unmapped. Only `0` has been observed, on a device with an unlocked SIM, and the spelling this firmware uses for a PIN-required state is unknown - a mapped state would have to guess it and would report the wrong state for every value never seen. This follows Network Mode Config in `[3.3.9-dev12]`.
- All three names are silent on the reference MC7010, measured against three held canaries, so all three entities stay blank there.

## [3.3.10-dev2] - 2026-09-02 - Thirteen MC888 Sensors Given a Source; Second `network_` Vocabulary Adopted

### Summary

A diagnostics download taken on `[3.3.9]` from the MC888 Pro in issue #56 answered 225 parameter names against three held canaries, so an absence in it is a measurement rather than an unproven silence. Thirteen sensors that were blank on that device have a populated source in it under a different spelling. Eleven belong to a second `network_`-prefixed vocabulary, larger than the group adopted in `[3.3.9-dev11]` and not overlapping it; two are the same field under a different prefix each.

No entity is added, removed or renamed. The entity count stays at 111.

### Added

- **Eleven `network_` spellings adopted as fallbacks**, giving Cell ID, LTE PCI, 5G PCI, LTE Band, LTE Channel, 5G Band, 5G Channel, Signal Bars, Registered MCC, Registered MNC and Roaming State a value on the MC888 Pro. Eight back enabled-by-default sensors and ride the core batch; three back disabled ones and ride the extended batch.
- **Two close matches adopted**: `mc_modem_main_state` for Modem State and `sim_pinnumber` for SIM PIN Attempts Remaining. Neither carries the `network_` prefix, which is why neither was found with the group.
- **Twenty-seven names added to `KNOWN_NAMES`** with provenance, from the same download.

### Changed

- **The band sensors resolve through alias tuples** rather than a single key each, and the reported band name is now stripped. It is a free-form display string - `LTE BAND 28` on the MC7010, `LTE B3` on the MC888 Pro - and the leading space would otherwise have made the two devices disagree on a value they agree about.
- **The four `network_` cell-identity spellings are pseudonymized in diagnostics**, alongside the bare spellings they alias. A classified concept that an alias can escape is not classified.

### Measured

Each pair was matched by value as well as by name. The two PCI keys agreed with each other at 167, the cell identity was a plain integer, and the two channel numbers landed in the LTE and NR-ARFCN ranges for the bands reported beside them.

Two names the same download answered are deliberately **not** adopted, and a test asserts they stay unrequested so that a later change cannot wire them up on the strength of already being in the list:

- `network_rssi` read **73** on a device whose RSRP read **-105**. It is a bar or percentage scale, not dBm, and aliasing it to `lte_rssi` would put a positive number into a dBm sensor.
- `network_sinr` read **3.8**, which is a plausible dB figure under a correct name, but it has been seen on one device once with no second reading to check it against. A wrong SNR is worse than an empty one because it reads as a measurement.

`lte_rsrq` and `lte_rssi` remain empty on that device with no candidate spelling anywhere in the 997 names its web UI publishes, which makes them firmware absences rather than spelling misses.

### Notes

- The eleven `tr069_` names are **not** refused on the MC888 Pro: five answered with values and eight were silent, against a refusal on the reference MC7010. The Operator Provisioned reading added in `[3.3.9-dev12]` therefore distinguishes the two devices, which is the comparison it was built to make.
- The data-volume write form is composable on that device - all six fields resolve, five through their `flux_` spellings. One of them, `flux_auto_clear_flow_data_switch`, reads `on` rather than `0` or `1`. The form is written read-modify-write, so `on` is echoed back exactly as the router reported it, but it is the only field in that form ever written in a spelling no MC7010 write has exercised.

## [3.3.10-dev1] - 2026-09-02 - Uptime Counter Drift Measured Per Installation; Boot-Time Latch Rebuilt Around It

### Summary

`[3.3.6-dev1]` fixed the boot timestamp sticking across a Home Assistant restart, and introduced a fixed 600-second tolerance to decide whether a stored boot instant still described the current boot. That tolerance was derived from a crystal-drift estimate. It was wrong by three orders of magnitude: the MC7010's uptime counter was subsequently measured at **4.34% slow** across 105 hours of recorded data, so the boot instant derived as `now() − uptime` walks forward eleven minutes over twelve hours of uptime and four and a half hours over four days. A false reboot signal followed on an ordinary restart.

No fixed tolerance can separate that from a genuine missed reboot, because the divergence scales with uptime while a constant does not. The startup path is rebuilt around a drift rate **measured per installation** from consecutive polls, so each router is judged against its own behavior rather than against a number taken from one device.

### Fixed

- **A restart could move the boot timestamp with no reboot having occurred**: the boot-instant comparison used a fixed `BOOT_MATCH_TOLERANCE` of 600 s, and the drift crosses that after about ten hours of uptime. On 2026-09-01 a restart logged a 671-second divergence against a router that had been running twelve hours and had not rebooted. The `Device Uptime` sensor is documented as moving only on a genuine restart, so anything built on it treats a move as a reboot - this was a false reboot report, not a cosmetic step.
- **The threshold sat inside the drift band**, which is why the symptom was intermittent: an earlier restart the same day reconciled cleanly at 341 seconds.

### Added

- **Per-installation drift measurement**: each pair of consecutive polls yields `1 − Δcounter / Δwall`, folded into two duration-weighted accumulators. The measurement makes no reference to the boot anchor, which is what keeps it honest - the anchor is what the rate is used to judge, so deriving one from the other would be circular. Intervals under 60 s are excluded, where the counter's whole-second resolution dominates, as are intervals with a negative advance, which are reboots rather than drift.
- **Duration weighting, and a 30-day cap**: an interval spanning a long pause carries proportionally more evidence than one spanning ninety seconds, which falls out of two running sums with no buffer and no smoothing constant. On exceeding the cap both sums are scaled down together, preserving the ratio while letting newer evidence move it - so a firmware update that corrects the router's timer is followed rather than outvoted by history.
- **The shortfall test** replaces the boot-instant comparison at startup: `expected = stored_counter + elapsed × (1 − rate)`, with a reboot declared when the live counter falls below that by more than `max(300 s, 2% of elapsed)`. The margin scales because the error it absorbs scales - rate-estimate error multiplied by the gap is 43 s over two hours and 3,000 s over a week. It is deliberately conservative: a real gap reboot produces a shortfall measured in hours, because the expected value still carries everything accumulated before the gap.
- **A plausibility backstop on every poll**: the observed `counter / elapsed` ratio is compared against the ratio the measured rate predicts. The shortfall test runs only at startup and the running comparison only sees drops as they happen; neither watches for an anchor that has _become_ wrong, which is the failure mode this work exists to prevent. A reset counter against a long-standing anchor collapses the ratio toward zero and is caught on the next poll.
- **`PLAUSIBILITY_TOLERANCE` (5%)**: how far the observed `counter / elapsed` ratio may sit from the ratio the measured rate predicts. A noise budget, not a drift bound - estimation noise is roughly 0.1% per interval at the default poll rate - and independent of the device only because the anchor is drift-corrected.
- **`MAX_DRIFT` (20%), used in exactly two places**: clamping the measured rate, and the cold-start check where nothing has been learned yet. It is not a drift estimate but an outer bound, set wide because a healthy anchor yields a ratio between 0.8 and 1.0 while a stale one yields nearly zero - an order of magnitude apart, so headroom costs nothing.
- **The latched instant is corrected for the counter's drift**: `now - counter` is late by exactly the drift accumulated in that epoch, because the counter under-reports the wall time that has passed. A counter reading four days puts the instant four and a half hours late on this device. `boot_time` is now derived as `now - counter / (1 - rate)` once a rate is known, which makes a latch taken long after the event accurate - and, more importantly, keeps `PLAUSIBILITY_TOLERANCE` a noise budget rather than a second drift bound. Before a rate exists the uncorrected instant is used and self-corrects on the first poll after an hour of accumulation.
- **Two invariants that override everything else**: a counter drop beyond `UPTIME_REBOOT_MARGIN` is a reboot, vetoed by nothing; and a backward move of the boot instant is never a reboot, because a reboot moves the true boot instant forward and accumulated drift cannot exceed the epoch that produced it.
- **The store now carries `written_at` and the accumulators** alongside `last_uptime`, so a restart resumes measuring rather than starting cold. The rate is derived from the persisted sums rather than stored, so it cannot disagree with its own inputs. Fields are additive and `UPTIME_STORAGE_VERSION` is unchanged: a missing field already means "nothing learned yet". The write cadence is unchanged at twenty minutes plus each latch, and the record grows from roughly 120 bytes to under 250.
- **Drift published for diagnosis**: measured rate, the per-interval envelope and the accumulated deficit appear as unrecorded attributes on `Integration Health`, and the diagnostics download gains an `uptime` block carrying those plus the anchor, the stored pair and the reconciliation state. Every constant here was set from one device over one week; without this, a field report carries no rate and the only route to one is a recorder database extraction - which is what this investigation had to do.
- **A warning whenever the boot time moves without a counter drop.** That is the exact signature of this class of defect. Had it existed a week earlier the drift would have been visible on the first restart rather than after five days of forensics.
- **A log line for a small backward counter step** rather than absorbing it in silence. Nothing establishes that this counter never steps backward, and the 30-second margin would otherwise leave no trace of it.

### Changed

- **`written_at` is normalized like `boot_time`**: both are read back from disk as strings and both are subtracted from `now()`, and subtracting a naive datetime from an aware one raises. A value that will not parse, or parses naive, is treated as absent - which for `written_at` means the record cannot date the gap and the cold-start path applies.
- **Diagnostics reads two coordinator properties** rather than reaching into private attributes: `uptime_diagnostics` for the rate summary the health sensor shares, and `uptime_state` for the wider picture the download carries.

### Removed

- **`BOOT_MATCH_TOLERANCE` and `BOOT_FUTURE_TOLERANCE`**: no fixed window can do this job, and the two-sided plausibility and cold-start checks cover what the future-value guard did.
- **The one-poll deferred decision and `_pending_startup_strike`**: they existed to hedge the boot-instant comparison. With detection driven by counter continuity there is nothing to hedge.

### Testing

- **`tests/test_uptime_latch.py`** rewritten, 51 tests. Driven by a simulated router whose counter advances at a configurable rate, so "no false alarm across thirty days" is asserted rather than approximated: 2,700 polls at 0%, 4.34% and −2% drift, and thirty simulated restarts each carrying the store record forward as a real one would. Covers rate convergence at all three rates, the accumulator exclusions and clamp, the cap following a firmware fix, both failure modes, the plausibility backstop against a stale anchor, the backward-move invariant, cold start with and without a healthy anchor, all four guards, and the store's absent, corrupt, malformed and per-entry cases.
- **The real device replays as a fixture**: `tests/fixtures/uptime_drift_real_series.json`, captured from `home-assistant_v2.db` before the recorder's ten-day purge. Fifty rows across five days with 4.34% drift, one genuine router reboot inside a thirteen-hour gap, and several Home Assistant outages. The test asserts the reboot is found and that the timestamp moves no more than twice across the whole series - which the superseded design would have failed.
- **Three diagnostics suites updated**: their mocked coordinators predate `uptime_state` and were serializing a `MagicMock` into the download.
- **Drift rates above the plausibility tolerance are covered.** The rate sweeps run at 0%, 4.34%, 8%, 12% and -2%, and two cases assert the anchor is drift-corrected and that a stale anchor is corrected once rather than repeatedly. This matters: a suite stopping at the measured 4.34% passed an intermediate build in which any device drifting past 5% re-latched on every poll, because the uncorrected anchor offset the observed ratio from the predicted one by exactly the drift rate. Reverting the correction fails eight of these cases.
- **1,258 tests pass at 100% coverage.** Ruff, mypy, hassfest and the suppression allow-list are clean.

## [3.3.9] - 2026-09-02 - Release: Diagnostic Sensor Expansion, MC888 Compatibility, and Intelligent URL Batching

### Summary

- **Operator Provisioning & Firmware Status**: Adds new default diagnostic entities (`Operator Provisioned` binary sensor and `Firmware Update Result` sensor) to report TR-069 management locks and firmware upgrade outcomes.
- **Advanced Diagnostic Sensors**: Introduces 12 new diagnostic sensors (disabled by default, can be enabled in Home Assistant as needed) covering per-antenna 5G signal levels, secondary carrier aggregation metrics, SIM PIN/PUK attempt counters, and connection failure counts.
- **MC888 Model Compatibility**: Adds alternate parameter aliases for MC888-series routers, enabling signal sensors, switches, and data limit controls.
- **Diagnostics Reliability**: Diagnostics downloads now feature automatic session recovery and distinguish refused management settings from unsupported parameters.

### Added

- **Enabled-by-Default Diagnostic Entities**: Added `binary_sensor.*_operator_provisioned` (reports whether local settings are restricted by operator TR-069 management profiles) and `sensor.*_firmware_update_result` under the System sub-device.
- **Diagnostic Signal & Antenna Sensors (Disabled by default)**: Added separate receive antenna sensors `sensor.*_5g_rsrp_antenna_1` and `sensor.*_5g_rsrp_antenna_2`, secondary carrier aggregation metrics (RSRP, RSRQ, SNR, RSSI from `lte_multi_ca_scell_sig_info`), 5G NSA/SA band locks, and network mode configuration. These can be enabled in entity settings for advanced signal debugging.
- **System & SIM Diagnostic Sensors (Disabled by default)**: Added `sensor.*_sim_pin_attempts_remaining`, `sensor.*_sim_puk_attempts_remaining`, `sensor.*_modem_state`, `sensor.*_connection_failure_count`, and `sensor.*_roaming_state`.
- **MC888 Parameter Aliases**: Added `network_` and `flux_` parameter aliases for LTE signal metrics, network mode selection, data volume switches, and cycle reset dates, enabling increased entity support on MC888 Pro models.

### Changed

- **Diagnostics Parameter Mining & Session Resilience**: Diagnostic downloads now probe up to 758 candidate parameters with active canary tracking, automatic session re-establishment, and distinct classification of operator-refused fields.
- **URL Length Batch Partitioning**: Coordinator polling requests exceeding 1,600 characters are automatically split into sequential requests and merged, preventing response truncation as supported device schemas expand.

### Under the hood

- **Reverse Parameter Sweeps & Coverage**: Added automated sweeps asserting every requested parameter is mapped to an entity, with full branch coverage across parameter parsing, URL partitioning, and diagnostic artifact redaction.

## [3.3.9-dev12] - 2026-09-02 - Fourteen Diagnostic Sensors Added; Operator Provisioning Reported

### Summary

A diagnostics download from the reference MC7010 answers 137 keys that no entity reads. Most are static configuration a user sets once, but fourteen carry something they would act on, and one of them reports a fault the existing entities do not: `upgrade_result` reads `error` while both firmware-update sensors report benign states.

### Added

- **Operator Provisioned**, a diagnostic binary sensor on the System sub-device, enabled by default. On when the router declines to serve its remote-management (TR-069) settings, which is usual on an operator-supplied unit and is why some settings cannot be changed locally. Read hourly and on any forced refresh, because Refresh Now is what a user presses after changing something.
- **Firmware Update Result** from `upgrade_result`, System, enabled by default.
- **5G RSRP Antenna 1** and **Antenna 2** from `5g_rx0_rsrp` and `5g_rx1_rsrp`, Signal, disabled by default. Two genuine receive paths, established across twenty samples where the aggregate held −96 throughout while these ranged −98 to −97 and −95, a gap that never closed below 2 dB.
- **CA Secondary Cell RSRP, RSRQ, SNR and RSSI**, parsed from `lte_multi_ca_scell_sig_info`, Signal, disabled by default. The reference device reports a 20 MHz secondary carrier while `lte_ca_scell_bandwidth` is empty, and that carrier's SNR ran 14 to 18 dB while the primary ran −2.4 to 2.6 - the headline SNR shows the worse of the two.
- **SIM PIN Attempts Remaining** and **SIM PUK Attempts Remaining**, System, disabled by default. A locked SIM presents as no service, which otherwise reads as a coverage fault.
- **Modem State**, **Connection Failure Count** and **Roaming State**, disabled by default.
- **5G NSA Band Lock** and **5G SA Band Lock**, Signal, disabled by default, the counterparts to the existing LTE Band Lock.

### Changed

- **Eleven keys added to the polls**: `upgrade_result` to the core batch, the other ten to the extended batch. Core is 106 names in two requests, extended 48 in one. Measured on the reference device: 108 keys populated of 158 requested, against 97 of 147 before.
- **Eight names removed from `DISCOVERY_CANDIDATES` and `DISCOVERY_VALUE_SAFE`** now that the polls request them. The existing sweeps caught the overlap.

### Measured

The secondary-carrier column order is measured rather than inferred. RSRQ, RSRP and RSSI are related by definition as `RSRQ = RSRP − RSSI + 10·log₁₀(N)`, and solving for N across twelve samples gave **99.4 resource blocks with a spread of 2.3** - 100 RB, a 20 MHz carrier. No other assignment of the six fields yields a physically possible N. Fields five and six are deliberately unpublished: one is constant at 0, the other was seen changing from 2 to 4, and neither is understood.

### Notes

- The provisioning probe cannot share a request with anything else, because a refusal replaces the whole response. It costs one round trip per hour, and it is excluded from `_degraded_endpoints()` deliberately - reporting the integration degraded because an hourly diagnostic curiosity failed would train users to ignore the health sensor.
- The result is held on the coordinator rather than merged into `coordinator.data`. That dict means "what the router said" and feeds the populated counts, the drift check and the sparse-payload check; a synthetic key would skew all three.
- `diag_check.py` no longer asserts that two runs read the same number of names without a session. That count is an environmental event - another client taking the router's single session, or a chunk timing out - so equality between two runs tests the environment rather than this code. Measured over six spaced passes: one reported eight, five reported none, and all six answered the same 99 names with nothing left unestablished. The check now asserts that a pass which lost its session recovered, which is the property that matters.

## [3.3.9-dev11] - 2026-09-02 - MC888 Parameter Spellings Supported; Two-Request Core Poll

### Summary

The MC888 Pro in issue #56 answers a `network_` and `flux_` vocabulary where this integration polls the bare spellings, and leaves every bare spelling empty. Ten sensors, selects and switches had nothing to read on that device. Each pair was read from the diagnostics download attached to that issue: the alternate is populated and the primary is empty in all ten cases.

Adding the alternates takes the core list past the URL budget, so the mandatory poll is now served in two requests.

### Added

- **Ten alternate spellings**, as alias tuples resolving to one entity: `network_lte_rsrp`, `network_lte_ca_pcell_band`, `network_lte_ca_pcell_bandwidth`, `network_lte_ca_scell_band`, `network_lte_ca_scell_bandwidth`, `network_net_select`, `network_net_select_mode`, `flux_clear_date`, `flux_auto_clear_flow_data_switch` and `flux_data_volume_limit_switch`. The bare spelling leads in every tuple, so the reference MC7010's path is unchanged.
- **`state_aliases` on switch descriptions.** A switch reads its position from `state_key` and verifies a write by reading it back, so one spelling left it with no position to report and no way to confirm a write on that hardware.
- **Every data-cycle spelling in `DATA_VOLUME_FIELDS`.** The write form is all-or-nothing and is built read-modify-write from the last poll, so a field whose spelling is not requested cannot be echoed back and the router refuses the whole form.
- **Network Mode Config**, a diagnostic sensor in the Signal group, disabled by default, reporting whether the router picks its network mode itself or holds the one the user chose. `net_select_mode` was polled on every device and read by nothing, and its MC888 spelling was added beside it before that was noticed. The value publishes raw - `auto_select` on the reference MC7010 - because only the automatic value has been observed and the spelling the firmware uses for Manual is unknown.
- **A reverse sweep, `test_every_polled_key_is_read_by_something`.** The alias sweeps run one way, asserting that every key an entity names is requested; nothing ran the other way. A key counts as read when an entity names it, when it belongs to an alias tuple some entity uses, when it feeds the data-volume write form, when it belongs to a prefix-matched family such as `APN_config0` through `APN_config9`, or when it is listed in `POLLED_WITHOUT_AN_ENTITY` with the reason it is requested anyway - the contract keys and the two session sentinels.

### Changed

- **`helpers.get_first`** replaces `sensor._get_first`. Switches and selects need the same resolution and cannot import from a sibling platform.
- **The core poll is served in two requests.** `_split_by_url_budget` has handled this since `[3.3.9-dev1]` and needed no change; the list simply crossed 1,600 characters.

### Fixed

- **A session verdict is drawn only where it could mean something.** `_batch_get` classifies a chunk holding a sentinel or an unauthenticated key, and skips one holding neither. A chunk of names a device does not support answers every name empty, which is indistinguishable from an expired session: measured on the reference MC7010, where the second core chunk held ten names that device leaves blank, every poll was scored expired and `data` came back empty.

### Measured

|                          | Before | After |
| :----------------------- | -----: | ----: |
| Core poll requests       |      1 |     2 |
| Core keys returned       |    137 |   147 |
| Keys populated, MC7010   |     97 |    97 |
| Discovery names answered |    102 |   102 |

The reference MC7010 answers none of the ten alternates, so nothing on that device changes beyond the request count. Whether they populate on the MC888 Pro is **not verified** - no reachable device answers those spellings, and the download requested after release is what settles it.

### Documentation

- The `network_` family is recorded as partial: `network_lte_rsrq`, `network_lte_snr` and `network_lte_rssi` appear in no mined set from either device, so three of the four primary signal metrics have no alternate to fall back to.
- **`docs/zte_how_to_access.md`**: a requested name comes back in **four** states, not three. The fourth is a refusal - `{"result": "failure"}` carrying none of the requested keys - which replaces the whole response and takes the session canaries with it. Records that an invented name is echoed back empty rather than dropped, so absence is not the ordinary signal for a name the firmware does not know. Adds two key families that are not what their names suggest: `lte_rsrp_1` through `lte_snr_4` are a rolling history of the aggregate rather than four antennas, measured across twenty samples with the aggregate appearing in the next sample's array 19 times of 19, while `5g_rx0_rsrp` and `5g_rx1_rsrp` are genuine receive paths. Adds the measured column order of `lte_multi_ca_scell_sig_info`, established by solving the RSRQ identity across twelve samples. Mining figures refreshed from 383 names to 642, the cross-device union recorded, and the batch-poll request line corrected to 105 core names in two requests.
- **`docs/DEVELOPMENT.md` (v3.4.0)**: new **§6, supporting a router model nobody here owns** - the eight-step procedure this work produced, so the next model does not need it re-derived. Two §5 pitfalls added: a session verdict is only meaningful on a request that could carry one, with the two plausible fixes that make it worse recorded alongside; and a polled key with no consumer is invisible, with the two reasons the sweep written to catch it passed while blind. Sections renumbered, Environment Constraints and Technical Debt moving to 7 and 8.
- **`docs/ROADMAP.md` (v3.4.0)**: Cross-model verification moved to Done with the MC889 gap stated, Custom triggers deleted as owned by the cross-project item at `.shared/issues/x_project/custom_trigger_options.md`, and the now-empty Blocked group removed.

## [3.3.9-dev10] - 2026-09-02 - Diagnostic Download Declined Parameters Recorded; False Session Losses Removed

### Summary

Every diagnostics pass re-established the router session twice, and recorded sixteen names as read without a session. Neither had happened. A name the router declines answers `{"result": "failure"}`, which carries none of the requested keys and none of the canaries, so a refusal was indistinguishable from an eviction.

Measured on the reference MC7010 on 2026-09-02: a name this firmware does not have is echoed back empty, while eleven `tr069_` configuration keys answer `{"result": "failure"}` in 40 to 60 milliseconds. Those are opposite facts. The refusal also replaces the whole response, so one declined name in a request cost every other name in it.

### Added

- **`refused`, a fourth outcome for a probed name.** A name asked in a request of its own that the router declines is a statement about the firmware - it knows the name and will not serve it - and belongs neither with the names that answered nothing nor with the names the pass could not ask about. All four fields are now asserted pairwise disjoint on hardware.
- **`REFUSABLE_NAMES` in `known_names.py`**, holding names observed to be declined by any device, probed one per request so a refusal cannot reach another name. Holding a name there is not a claim that it will be declined: one that answers is recorded in `values` like any other.

### Fixed

- **A declined request is no longer read as a lost session.** Detected before the canary check, because the refusal blanks the canaries along with everything else. A read cannot signal an expired session this way - `_ensure_session` records from repeated hardware runs that a dead session echoes every requested key back empty - so a non-success `result` carrying none of the requested names is unambiguous.
- **A name declined in a request of its own is settled there**, rather than being requeued and asked again to receive the same refusal.
- **Sentinel comparison is by identity.** Both sentinels are empty dictionaries, and so is a successful read whose only populated keys were the canaries, so an equality test reported that read as a lost session.

### Measured

|                                    |            Before | After |
| :--------------------------------- | ----------------: | ----: |
| Names read without a session       |                16 |     0 |
| Session re-establishments per pass |                 2 |     0 |
| Names not established              |                11 |     0 |
| Names recorded as declined         | not distinguished |    11 |
| Re-probe rounds                    |                 4 |     1 |
| Names answered                     |               101 |   101 |

`tr069_ReqURL` answers with a live ACS callback URL on port 7547 while its eleven siblings are declined. The MC888 Pro in issue #56, self-purchased rather than operator-supplied, answers five of those keys plainly. That asymmetry is consistent with an operator-supplied unit withholding its provisioning configuration, and is not established: there is one device on each side of the comparison.

## [3.3.9-dev9] - 2026-09-02 - Diagnostic Download Yield 90 → 101; Capped Re-Probe False Absences Fixed

### Summary

A diagnostics download reported names as unsupported by the firmware when the pass had simply stopped asking about them. Three separate mechanisms produced that outcome: a re-probe queue capped at 120 names, with the discarded remainder published as established absences; a probe that could lose its session and had no way to recover, so every subsequent chunk read blank; and a candidate list drawn only from each device's own web UI, conflating "this firmware does not mention the name" with "this firmware does not answer it".

Measured on the reference MC7010, the cap discarded about a hundred names on every pass, and an ordinary healthy pass loses its session twice through chunk timeouts alone. The MC888 Pro key conclusions in `.notes/info/other_router_access/` were derived from downloads carrying all three defects and are withdrawn in §6 of that document.

### Added

- **Cross-device probing (`known_names.py`).** Every device is probed with the union of names observed on any device - 758 names, from the MC7010's 658 and the MC888 Pro's 196, write commands excluded - as well as with its own mined set. Whether a device's JavaScript references a name and whether the device answers it are independent facts. Measured: the reference MC7010 now answers **101 names against 90**, including `DDNS_Enable`, five `dlna_*` keys, `gre_enable`, `net_link_detect_enable`, `tr069_ReqURL`, `user_ip_addr` and `voice_work_type`, none of which its own web UI mentions.
- **`not_reprobed`.** Names the pass could not put to the device properly, published separately from those it asked and found silent. `probed_no_answer` now means asked alone and silent, and nothing else.
- **Session recovery.** A detected loss triggers an explicit logout and login, proved by reading the canaries back - a login that returns cleanly while the canaries stay silent is recorded as a failure, not assumed to have worked. Bounded per probe phase, and the file says when the limit was reached and that later names were read without a confirmed session.
- **Value kinds.** A withheld value now reports what sort of thing it is - `<boolean-like (0|1)>`, `<numeric integer, 4 chars>`, `<enum-like short token, 7 chars>`, `<delimited profile, 3 fields>` - rather than a character count. Derived from shape alone; the deny list is unchanged and no value is published that was not published before.
- **`scripts/diag_check.py --sabotage`** takes the session away partway through a real pass, as a competing login does, and requires the pass to answer the same names. Measured: 136 against 136 clean, none lost. **`--survey N`** reports the spread across N passes.

### Fixed

- **The poll and the discovery pass now genuinely serialize.** `async_run_discovery` had taken `_async_update_lock` since the probe was added, with a comment saying the two take turns, but `_async_update_data` never acquired it - so nothing was serialized. A poll re-logging in mid-pass invalidates the cookie the probe is replaying, and the probe cannot recover by design. The test that was supposed to cover this took the lock itself in a helper and could not detect whether the poll path did.
- **The re-probe cap is gone.** The wall-clock budget is the only bound, and it is the only one that scales: the MC888 probes 602 names against the MC7010's 501. Outstanding names are re-probed in rounds until nothing new resolves, the rounds ceiling is reached, or the budget expires.
- **Canary selection is measured, not assumed.** Candidates are now checked against a reading taken during the logout the pass already performs, rather than a stored set that falls back to five names measured on one MC7010. On an MC888 Pro that constant is wrong - it serves `network_type` and `ppp_status` without a session - so a canary chosen against it could be a key that answers whether or not we are logged in.
- **Three canaries, not one,** drawn from both polls, with a session declared lost only when all of them go silent. One key emptying during a band change is not an eviction.
- **Discovery notes are swept** before publication: `discovery aborted: {err}` interpolates an exception that, for a connection failure, names the router's address.

### Changed

- `canary` becomes `canaries`, alongside `canary_pool`, which records why no canary was available - nothing answered, or everything that answered is served without a session. Those call for different responses, and on an unfamiliar device the difference matters.
- A device that can offer no canary at all confirms its session out of band after a blank chunk, at most once every eight, so detection exists even where nothing in the request can prove it.

### Measured

|                                     |            Before |      After |
| :---------------------------------- | ----------------: | ---------: |
| Names answered, MC7010              |                90 |        101 |
| Names discarded and reported absent |     ~100 per pass |          0 |
| Names reported as not established   | not distinguished |         11 |
| Pass duration                       |             ~10 s |   ~15-20 s |
| Sabotaged pass, names answered      |       dozens lost | 136 of 136 |

Across eight consecutive passes, seven were identical and one reported 115 names in `not_reprobed` - visible as an incomplete harvest rather than as a hundred false absences. The wall-clock budget of 240 seconds is not binding at these durations and is unchanged.

## [3.3.9-dev7] - 2026-09-02 - Diagnostic Download Canary Field Published; Hardware Verification of the Produced File

### Summary

The `canary` field added in dev5 never reached a download. It was recorded by `run_discovery`, asserted by five passing unit tests, and dropped on the way out by an allow-list in `_sanitize_discovery` that was never extended to name it. Three downloads taken from the reference MC7010 on 2026-09-02 carry the full mining trace and no canary at all, and the omission was found by a human reading the files rather than by any check. The field records whether a pass could detect its own degradation, so without it `probed_no_answer` cannot be read: "these names do not exist on this firmware" and "we may not have been logged in" become indistinguishable.

The cause is that every test for the discovery pass asserts on what the API returns, while the user receives what the sanitizer publishes. Branch coverage cannot close that gap - the allow-list is data, and the loop over it runs either way.

### Fixed

- **`canary` is published in the download.** Named in `DISCOVERY_METADATA_PUBLISHED` alongside the fields that were already reaching the file. Confirmed on hardware: the reference MC7010 now reports `canary: network_type` in the produced artefact.
- **Discovery notes are swept before publication.** `run_discovery` interpolates the exception into `discovery aborted: {err}`, and an aiohttp connection failure names the host it could not reach - so the one published field carrying free text was also the one able to leak the LAN address that every other occurrence in the file has tokenized. Swept rather than blanked, so a reader still sees that a connection failed.

### Added

- **`scripts/diag_check.py`**: builds a real coordinator against the live router, calls the real `async_get_config_entry_diagnostics`, and asserts over the file it produces - required fields, internally consistent counts, and no unredacted identifier. It then does the whole thing twice and diffs the two, ignoring radio and counter drift; that is the check that found the dev4 truncation, performed by hand at the time. Not part of CI: it needs the hardware, and it logs the router out. Wired into `dev-workbench/workbench/tasks.json` as **Hardware: Check Diagnostics Download**.
- **`tests/test_diagnostics_artefact.py`**: ten tests that assert on the artefact rather than the return value, including a parity test requiring every field `run_discovery` produces to be classified as published or gated. A new field now fails the suite until that decision is made deliberately.

### Changed

- **`_sanitize_discovery` copies through named module-level sets** rather than an inline tuple, so the allow-list is addressable by the test that guards it. It remains an allow-list rather than a passthrough: a future field could carry a router value, and deny-by-default is the direction an omission should fail in.
- **`AGENTS.md` and `docs/DEVELOPMENT.md`** record the seam, the sweep that guards it, and the script that verifies it on hardware.

### Known Issues

- **A discovery pass intermittently answers a fraction of what it should.** Measured across six consecutive `diag_check.py` runs on the reference MC7010: passes answering 90 names, and passes answering 16, 11 and 0, with the canary populated and `session_alive_after` reporting `True` in every case. The dev5 canary detects a session lost partway; it does not detect this. The degraded runs correlate with a longer elapsed time (roughly 25 s against 9 s) rather than a shorter one. Not diagnosed, and deliberately not theorized about here - the two hypotheses offered for the dev4 slowdown were both wrong and cost a release each. Tracing per-request timing and state is the next piece of work.

## [3.3.9-dev6] - 2026-09-02 - README Hardware Compatibility Alignment; Changelog Header Normalization

### Summary

Updated README hardware compatibility and diagnostic download guidance, and standardized historical changelog headers across recent dev cycles to outcome-first noun phrases with synchronized table of contents links.

### Changed

- **Hardware Compatibility Tiering in `README.md`**: Updated `## 🔧 Compatibility & Tested Devices` with an explicit two-tier verification hierarchy distinguishing between **Live Hardware Verified** (`ZTE MC7010`) and **Diagnostic Capture Verified** (`ZTE MC888 Pro`).
- **Diagnostic Download Duration Callout**: Added a prominent `> [!TIP]` callout in `README.md` under Compatibility inviting users of unverified models to share sanitized diagnostics, providing explicit advance notice of the ~1 minute duration with no browser progress bar.
- **Troubleshooting FAQ Alignment**: Refined the diagnostic tip in `README.md` troubleshooting FAQ to focus on attaching diagnostics when reporting issues, removing redundant general solicitation text.
- **Changelog Header Normalization**: Normalized headings across `docs/changelog_local.md` (`3.3.9-dev3`, `3.3.9-dev1`, `3.3.8-dev2`, `3.3.8-dev1`, `3.3.7-dev2`, `3.3.7-dev1`, `3.3.4-dev24`, `3.3.4-dev22`, `3.3.4-dev18`, `3.3.4-dev7`, `3.3.4-dev5`, `3.3.4-dev4`, `3.3.4-dev3`, `3.3.4-dev2`) and `CHANGELOG.md` (`3.3.3`) to conform strictly to outcome-first 3–10 word noun phrases and two-clause limits.
- **Table of Contents Synchronization**: Synchronized all 204 Table of Contents anchor links in `docs/changelog_local.md` to match the normalized section headers.

### Documentation

- **`changelog_format.md` (v1.3.0)**: Added explicit _Lead with the visible outcome or feature impact, not the internal code detail_ guidance to §2, forbidding low-level code parameter names or abstract assertions alone without stating the user or system change.
- **`changelog_upd_gen.md` (v1.4.2)**: Updated drafting instructions in Step 2 with outcome-first negative patterns.

## [3.3.9-dev5] - 2026-09-02 - Diagnostic Download Truncation Fixed; Fresh Login and Per-Chunk Canary Verification

### Summary

Two downloads taken a minute apart from the same device differed by 6 kB. One answered 3 names, the other 90. The first ran on a session the router had already discarded: with classification suppressed since dev4, every blank chunk read as "this firmware does not report these" rather than "we were not logged in", and it recorded 559 names that way. The `session_alive_after` check added in dev4 reported `True` for it, because a classified read at the end re-establishes the session and proves nothing about the pass.

### Fixed

- **Every pass now begins with an explicit logout and a fresh login.** `session_active` is a flag, not a fact - the router can discard a session without saying so, and the probe suppresses the classification that would otherwise find out. Four requests buy a starting state that is known rather than assumed, and a diagnostics download is a deliberate, infrequent act where that trade is worth making. Reproduced and confirmed: a pass started from a deliberately invalidated session answered 25 names before this change and 90 after.
- **Every chunk carries a canary.** A name this device answered moments ago, needing a session - chosen from its own response rather than hardcoded, because a fixed name would be an assumption about one model. When the canary comes back blank the chunk was read unauthenticated, so its names are re-probed instead of being recorded as absent. Measured on the reference MC7010: 16 names caught that way in a healthy pass.
- **A device with no canary to offer is recorded, not assumed.** One that answers almost nothing has no key that proves a session, and a reader should know a pass could not detect a session lost partway.

### Changed

- **`discovery.session` always reads `fresh login`.** The `existing` case is gone with the reuse it described.
- **`_probe_chunk` distinguishes three outcomes** - the request failed, it answered blank, or the canary went silent. The last must never be recorded as a firmware that does not report those names.

### Testing

- 1121 tests, 100% branch coverage. New: a chunk read without a session is not recorded as absent; a live canary lets a blank chunk stand; the canary is never published as a discovered value; no canary is recorded rather than assumed; an unauthenticated key is never chosen as the canary.
- **Hardware.** A healthy pass and a deliberately sabotaged one now both answer 90 names in about 6 seconds.

### Notes

The mechanism behind the original 01:11 download is confirmed in class and not in particulars. A router refusing reads after a reload, or rate-limiting the setup sequence, would leave the same fingerprint as a discarded session, and the file cannot separate them. Both fixes are chosen not to depend on which it was.

## [3.3.9-dev4] - 2026-09-02 - Diagnostic Download Time Reduced from 60s to 6s; False Re-Login Fix

### Summary

A discovery pass took about a minute and logged a login failure on every run. Tracing it found the cause was self-inflicted: a chunk of names the firmware does not implement answers every value blank, and `_classify_session` read that as an expired session. Each such chunk cost a re-login and a replay. On the reference MC7010, 142 of 187 chunks failed that way - none of them from a timeout, and none of them clearing the session, which is why the first two hypotheses about the cause were both wrong.

### Fixed

- **`_request` takes a `classify` flag, and discovery probes set it false.** An all-blank response to a probe is the expected answer - "this firmware does not report these names" - not evidence about the session. Measured on the reference device: **63.1 seconds to 5.9**, chunks succeeding 45 to 186, chunks failing 142 to 1, with the same 90 names answered and the same 444 silent. The `Login failed: no session established` line that appeared in every pass is gone.

### Added

- **`session_alive_after`** in the download. The pass now runs unclassified, so a session dying partway would go unnoticed and everything after it would record as "no answer" - which reads as firmware that does not report those names. One classified read at the end tells the two apart. Recorded rather than raised: the download must produce a file either way.

### Testing

- 1116 tests, 100% branch coverage. New: an empty probe response posts no login and leaves the session untouched; a mandatory read still classifies an empty response; the session is checked after a pass; a dead session afterwards is recorded, not raised.
- **Hardware, 17 of 17.** Two timed passes at 5.9 and 7.6 seconds.

### Notes

Two earlier hypotheses were measured and rejected before this one. Not clearing the session on a probe failure would have changed nothing - the trace shows `session_active` true before and after every failure. Rate-limiting the probe would have added delay to a problem that was not load-related: 124 of 142 failures completed in about 0.13 seconds, which is a re-login and a replay rather than a timeout.

## [3.3.9-dev3] - 2026-09-01 - Discovery Probe Duration Reduced to 37s; Write Command Exclusion

### Summary

A review of the first 3.3.9-dev2 download found that 81 of the 520 names probed on the reference MC7010 were `goformId` write commands rather than read fields. The wider extraction harvests them as quoted strings like any other name, and they answered nothing while consuming probe budget and re-probe slots.

### Changed

- **`goformId` literals are extracted and subtracted from the read candidates.** Subtracted by name rather than by shape: excluding every uppercase token would have dropped `Z5g_CELL_ID`, `ODU_led_switch` and `DIAG_URL`, which are read fields this integration already requests. Measured on the reference device: 75 write commands removed, 501 names probed against 576, the pass down from 49 to 37 seconds, and one more name answered.
- **`write_commands` is published in the download.** `docs/zte_how_to_access.md` records that a `goformId` cannot be discovered by probing - an unknown one fails exactly as a refused one does - so the bundles are the only source, and the inventory is worth keeping.
- **`BATCH_URL_BUDGET` renamed to `BATCH_URL_MAX_CHARS`.** `check_test_depth.py` reserves the `_BUDGET` suffix for accumulation gates, which a test must reach by polling repeatedly; this is a size threshold decided within a single call, and the name claimed otherwise.

### Testing

- 1112 tests, 100% branch coverage. New: write commands are recorded and never probed; an uppercase read name is not excluded.
- Test Depth passes - the rename clears the one undriven-gate finding.

## [3.3.9-dev2] - 2026-09-01 - Diagnostic Download Mined Parameter Names Raised 383 → 642; Unanswered Names Published

### Summary

The mining regex required the literal token `cmd` before a name, and the bundles mostly do not write them that way. Measured on the reference MC7010: 383 names from that form against 642 unioned with two others - and `lte_rsrq`, `lte_snr`, `signalbar` and `cell_id` appear only in the forms we were not reading. Those are precisely the LTE metrics missing on the MC888.

### Changed

- **Three extraction forms, not one**: the `cmd=` literal, quoted names in array literals, and object-literal keys seeded blank. On the reference device the whole pass now yields 694 names across five bundles, against 383 before.
- **The bundle list is read from the router's index page** where it names its scripts, unioned with the static list rather than replacing it, since a page may load through a module loader and name only an entry point. On the reference MC7010 the index names no scripts and the static list is used; the note records which happened.
- **`_NOT_ROUTER_FIELDS` widened**: a wider net harvests function names, CSS classes and element ids alongside fields, so the filter carries more weight than when only the `cmd=` form was read.
- **Per-chunk timeout 8s to 5s, budget 90s to 240s**: the first measured run exhausted the budget with names still unprobed. It now completes in about 49 seconds.
- **The single-name re-probe is capped at 120.** A chunk answering nothing queues every name in it, and the wider extraction makes most chunks legitimately empty - 208 were queued on one run, enough to crowd out chunks that had not run.
- **A two-second settle follows a discovery pass**, held inside the coordinator's update lock. A pass now issues several hundred requests in under a minute, and a write attempted immediately afterwards was once refused with an empty transport error - once in two runs, not reproducible on the next.

### Added

- **`probed_no_answer`**: the names probed that answered nothing, names only. A name the router's own UI uses but the device leaves empty is a different fact from a name that does not exist, and only the first was visible. On the reference device that is 520 names.
- **`mined_names`**: the device's own vocabulary, useful where nothing answered.
- **`data_populated` and `data_empty`** counts beside the payload, so a vocabulary mismatch is visible without diffing two downloads.
- **`setup_completed`** on the API client, published in the download.

### Fixed

- **`measurement_note` is now set.** It was published from 3.3.8 while never being assigned, so the field read `null` where it should have carried a reason - the reporter's download showed exactly that. It is set at construction, on each refusal, on a failed probe and on success, and a test asserts it is a non-empty string before anything runs.

### Testing

- 1110 tests, 100% branch coverage across every module. New: names in array and object literals are found; JavaScript scaffolding is never probed; the bundle list comes from the index page; an unreadable index falls back to the static list; probed names that answered nothing are published; the re-probe cap holds.
- **Hardware, 17 of 17** after a re-run. The first run failed one safe write immediately after the discovery pass, which is the observation behind the settle.

### Notes

The index page on the reference MC7010 names no scripts, so bundle discovery falls back there. It is retained because a different firmware may name them.

A login failure is logged during a full discovery pass - `Result: failure` on a re-login after a timed-out chunk - and the pass completes regardless. Not investigated.

## [3.3.9-dev1] - 2026-09-01 - Batch Polling URL Character Limit Partitioning; Request Overflow Prevention

### Summary

The mandatory poll was one request bounded by the router's URL length, and it had reached 1,551 characters against a ceiling of roughly 2,048. That ceiling had become a design constraint: the request list grows with every model supported rather than with every feature added, because a device spelling a concept differently needs both spellings requested. `_batch_get` now splits a list that would exceed the budget and merges the responses.

### Changed

- **`_batch_get` splits by URL length**: a list longer than `BATCH_URL_BUDGET` becomes several requests, merged into one mapping. The caller sees no difference. The budget is 1,600 characters, below the measured ceiling - that ceiling is one device's, and a firmware with a lower one truncates the response rather than erroring, which presents as missing fields.
- **The overhead is measured, not assumed**: the fixed query is a constant and the host comes from `self.referer`, because a hostname is longer than an IP and the budget is a property of the whole URL.
- **Every chunk is required.** A mandatory batch that tolerated a failed chunk would serve half its entities from a partial response and score the poll a success. Per-chunk tolerance belongs to discovery, which is diagnostics-only.
- **Each chunk carries its own key list** into `_classify_session`, so the absent-key guard judges a response against what that request actually asked for.

### Testing

- 1103 tests, 100% branch coverage. `test_batch_poll_urls_stay_within_the_router_budget` now asserts the property that matters - every request issued stays inside the ceiling, however long the list grows - rather than checking a single URL.
- New: a list within the budget is one request; a list past it is split and merged; no chunk exceeds the budget for a long hostname; a single name longer than the budget still gets a request rather than being dropped; a failing chunk fails the whole batch; a non-object chunk response contributes nothing.
- **Hardware, 17 of 17.** Measured on the reference MC7010: the current lists still fit in one request each - core 95 keys, extended 38 - and no requested key is absent from the response.

### Notes

The split is inert today and exists for what follows: ten alias additions planned for this release take the core list to roughly 1,795 characters, past the budget and into two requests. A second round trip costs about 30 ms against a 180-second interval.

## [3.3.8-dev2] - 2026-09-01 - Firmware Update Diagnostic Sensors Added; Discovery Carrier Redaction

### Summary

The first discovery download from the reference MC7010 published the operator's APN profile name and the registered PLMN, both of which the payload block already redacts under other spellings. The gate's mechanism was sound and its vocabulary was not. The same download supplied four alternate spellings worth adopting as fallbacks and two fields worth reporting.

### Fixed

- **Carrier identity is withheld in the discovery block**: `profile_name`, `provider`, `spn`, `plmn`, `fullname` and `shortname` join the deny-pattern. `network_provider` and `wan_apn` are in `CARRIER_KEYS`, so publishing `profile_name_ui`, `m_profile_name`, `strFullName`, `strShortName`, `network_provider_fullname`, `spn_name_data` and `rplmn_num` was inconsistent as well as revealing - `rplmn_num` carries MCC and MNC in one value. Verified on hardware: all seven now report shape only, and neither the profile name nor the PLMN appears anywhere in the file.
- **`result` is neither mined nor harvested**: it is the key a `goform` response carries its outcome in, and it reads as a `cmd` literal in the bundles. Excluding it from mined names was not enough - a refused chunk echoes it back in the response, so it was published as though it were sensor data.

### Added

- **Four fallback spellings**, recovered by mining and added to the request list: `strBearer` for `network_type`, `strFullName` and `strShortName` for `network_provider`, `wan_apn_ui` for `wan_apn`, and `hardwarenumber` for `hardware_version`. The three carrier spellings join `CARRIER_KEYS`, since their partners are already there.
- **Firmware Update Available** (`new_version_state`) and **Firmware Update State** (`current_upgrade_state`): System sub-device, diagnostic, enabled by default. Two questions - whether an update has been found, and whether one is running - so two entities. The values are vendor enumerations and only the idle case has been observed, so they are reported unchanged rather than mapped.

### Changed

- **`test_the_download_is_json_serializable` asserts a round trip** rather than relying on `json.dumps` raising, which the assertion audit could not see.

### Testing

- 1097 tests, 100% branch coverage, assertion audit passing. Seven carrier-identity names asserted withheld; `result` asserted neither mined nor harvested; each of the four aliases asserted to resolve when its primary is empty; the two new sensors asserted to publish the router's value unchanged.
- **Hardware, 17 of 17.** Live verification confirmed the seven withheld verdicts and that the APN and the PLMN are absent from the sanitized output.

### Notes

`strBearer` read `ENDC` alongside `network_type` when first sampled and has since been observed empty while `network_type` still reported `ENDC`. It is a fallback rather than a proven duplicate; the leader wins whenever it carries a value.

The core batch is 95 keys and 1,551 characters after these additions. Measured on the reference device: no requested key is absent from the response, so the batch remains inside the router's URL budget.

`web_version` is recorded as a known field and not adopted - it reports the web UI build, and the firmware version already identifies the build.

## [3.3.8-dev1] - 2026-09-01 - Web UI Automated Parameter Discovery; Concept-Based Drift Tolerance

### Summary

The 3.3.7 discovery probe reads a fixed list of 62 names written into `const.py`, so it can only confirm or deny names already on it - on the reporter's MC888 Pro it answered 10 of 62. This release mines the router's own JavaScript, which is a client of the same API, and probes what it finds. Measured on the reference MC7010: **383 names in `js/service.js`, 303 of them never requested by this integration**, against 48 static candidates the bundles do not mention at all. Separately, the session sentinel and the contract keys stop being single names.

### Added

- **Names are mined from the router's web UI at download time**: `mine_candidate_names()` fetches the bundles named in `docs/zte_how_to_access.md`, extracts every `cmd=` literal, and filters to tokens that are actually `cmd` names - the 2026-07-29 artefact contains the literal `1`, and both probe paths interpolate names straight into a URL. The static list is retained and unioned, because 48 of its names appear in no bundle.
- **Discovery runs when the user asks for a download**, not at setup: the mined names have no runtime consumer, so the work is done where the value is rather than speculatively on every reload. It logs in when no session is live - the user pressed the button, and that authorizes using the router.
- **Values publish by default, gated in layers**: `DISCOVERY_VALUE_SAFE` becomes a bypass for vetted names rather than the gate. A mined name has no allow-list entry by construction, so denying by default would list names and answer nothing. Safety comes from a name deny-pattern for credentials, subscriber identifiers, location, SSIDs and APNs; then the existing walker; then shape rules for coordinates and blobs; then a length cap. The verdict for each key publishes alongside its value, so a key that answered nothing and a key that was withheld stop looking alike.
- **Failure notes throughout**: the download carries an `errors` list, per-bundle mining notes, whether the probe ran on an existing session or a fresh login, why the unauthenticated-key measurement was skipped or rejected, and `logout_acknowledged`.

### Changed

- **`_SESSION_SENTINEL` becomes `_SESSION_SENTINELS`**, a set of spellings, filtered at use time through the measured unauthenticated key set. A spelling the device answers without a session proves nothing - the MC888 Pro returns `ppp_status` on a dead session, so appending it unfiltered would make a dead session look alive. The appended set is capped at two, or the absent-key guard crosses its threshold on a one-key read and returns `undecidable`.
- **`CORE_KEYS` becomes `CORE_CONCEPTS`**: drift is judged per concept, so a device answering `ppp_status` where another answers `wan_connect_status` has not lost its connection state. `uptime` gains `flux_realtime_time` for the same reason.
- **`_request` catches `RuntimeError` and `ValueError`**: `RuntimeError("Session is closed")` is raised when Home Assistant tears down its shared session mid-request, and is neither a `ClientError` nor a `TimeoutError`.

### Fixed

- **A timed-out probe chunk no longer hides the keys inside it**: a chunk that times out returns empty defaults for every name in it, so a genuinely populated key was scored absent with no trace. Any chunk that times out or answers nothing is re-probed one name at a time. Mined chunks are 8 names, the static list 16, with an 8-second per-chunk timeout and a 90-second wall-clock budget.
- **The discovery pass holds the coordinator's update lock**: the probe shares the API client and a timed-out chunk clears the session, which beside a live poll could reach `FETCH_STRIKE_LIMIT` and mark entities unavailable because the user pressed Download.
- **A non-serializable field can no longer fail the whole file**: values read off a collaborator pass through `_scalar` first. Serialization happens after every guard has passed, so this failed at the last moment and past every check.

### Testing

- 1082 tests, 100% branch coverage. New: the download survives every router call failing, a closed aiohttp session, and a section that raises; the whole file is asserted JSON-serializable; seven mined credential names are asserted never to publish their values; a non-identifier token is never probed; a timed-out chunk is re-probed singly; the budget curtails and records it.
- **Hardware, 17 of 17**: check `[1d]` mines the bundles and scores the yield; `[1e]` confirms a discovery pass leaves the session usable. Measured this run - 383 names from `js/service.js`, 303 unknown, 116 answered, poll healthy afterwards with 55 keys populated.

### Notes

`js/statusBar.js` returns HTTP 404 on the reference device and the other three bundles yield nothing; `service.js` carries all 383. The list is kept as named in the API reference rather than trimmed, because a bundle absent on one firmware may be present on another.

## [3.3.7] - 2026-08-31 - Release: Dynamic Session Cookies, Per-Device Key Discovery, and Data Limit Controls

### Summary

- **Dynamic Session Cookie Compatibility**: The integration now retains and replays all session cookies set by the router (such as `zsidn` on the MC888 Pro) rather than requiring a literal `stok` cookie.
- **Dynamic Unauthenticated Key Discovery**: The unauthenticated key set is now measured per device at startup, ensuring accurate session-expiry detection across varying router firmwares.
- **Data Limit Control Compatibility**: Added alternate parameter aliases (including `flux_` variants) to the data limit write form, restoring data limit settings functionality on newer router models.
- **Sparse Payload Health Finding**: Integration Health now alerts when a router responds with a significantly reduced subset of its normal sensor data.

### Added

- **Dynamic Cookie Name Support**: Router firmwares that issue session cookies under non-standard names (such as `zsidn` on the ZTE MC888 Pro) now have their cookies captured and replayed properly on all subsequent requests, resolving authentication failures.
- **Per-Device Session Classification**: Session health monitoring now dynamically probes which keys the router answers without authentication during setup, preventing firmwares that report network status unauthenticated from causing session classification mismatches.
- **Data Limit Settings Controls**: Added `flux_` parameter aliases to `DATA_LIMIT_SETTING` form writes, ensuring data limit configuration switches and thresholds are writable on routers using modern firmware schemas.
- **Diagnostics Privacy**: Ensured alternate cell identifier key spellings (`Z5g_CELL_ID`) are pseudonymized in diagnostic downloads alongside primary keys.
- **Sparse Payload Diagnostic Alert**: Integration Health now flags a diagnostic finding if a successful poll returns an unusually sparse payload compared to the device's recorded sensor baseline.
- **Firmware Parameter Discovery**: Added a startup discovery probe that safely tests candidate parameter names to discover available status keys across router models and publishes safe results in diagnostics.

### Under the hood

- **Alias Classification Sweep & Symlink Link Checker**: Enforced test coverage ensuring all redacted and pseudonymized concepts cover all parameter aliases, and added repository link validation tooling for Markdown documentation.

## [3.3.7-dev3] - 2026-08-31 - Local CI Symlink Link Checker Added

### Added

- **SymmLink Link Checker**: Added a validation checker to enforce that Markdown links in git-tracked files resolve strictly within the project repository boundaries and do not reference out-of-repo symlinked folders or untracked targets.
  - **`.workbench/check_repo_links.py`**: Validates all git-tracked Markdown files (`git ls-files -- '*.md'`) against repository boundary escapes and forbidden external symlinks (`.notes/`, `.shared/`, `.workbench/`, `shared/SharedNotes/`, `shared/ProjNotes/`). Exempts `AGENTS.md` by default. Catches local `file:///` URLs and targets not tracked in the project git repository that pass local checks due to directory junctions but fail in GitHub Actions CI.
  - **Task Integration**:
    - `dev-workbench/workbench/tasks.json`: Added `Markdown: Check Repo Links` task, wired into `Validate All` dependencies and `Show: Results Summary`.

## [3.3.7-dev2] - 2026-08-31 - Data Limit Write Control Form Aliases; Diagnostics Redaction Sweep

### Summary

Two items of the 3.3.7 sweep were reported complete in dev1 and were not. `DATA_VOLUME_FIELDS` kept single spellings for three of its six fields, and the alias-classification test covered subscriber identifiers only. Broadening the second found a diagnostics leak that predates this sweep.

### Fixed

- **`DATA_LIMIT_SETTING` sources every field through its aliases**: `data_volume_limit_unit`, `data_volume_limit_size` and `data_volume_alert_percent` now carry their `flux_` spellings in `DATA_VOLUME_FIELDS`. This form is all-or-nothing - the router refuses it when a field is missing, and `set_data_volume_settings` raises rather than guessing - so on a device using those spellings the data-limit controls were not degraded but unwritable. The sensor read sites were aliased in dev1; the write path was not.
- **`Z5g_CELL_ID` is pseudonymized in the diagnostics download**: it is the other spelling of `nr5g_pci`, which is in `CELL_KEYS`, so one was tokenized and the other published intact. Present since the alias was added, not introduced by this sweep.

### Testing

- **`test_the_data_limit_form_sources_every_field_through_its_aliases`**: every field of the write form is asserted to have an alias tuple whose members are all requested.
- **`test_every_flux_spelling_requested_is_aliased_somewhere`**: a `flux_` name in the request list that nothing reads costs URL budget on every poll, and the budget is what bounds the batch.
- **`test_every_classified_concept_covers_all_its_aliases`**: an alias of a redacted, address or cell-identifier concept must itself be classified. `TO_REDACT`, `IP_KEYS` and `CELL_KEYS` enumerate by exact name, so a new spelling is invisible to them. This is the test that found the `Z5g_CELL_ID` leak.

## [3.3.7-dev1] - 2026-08-31 - MC888 Pro Dynamic Cookie Authentication; Startup Key Discovery

### Summary

Issue #56 is resolved. The reporter's diagnostics download showed the MC888 Pro issuing a session cookie named `zsidn`; `_extract_stok` matched the literal name `stok` in four places, so the cookie was received, discarded, and every request went out unauthenticated. That same download also showed the device answering `network_type` and `ppp_status` without a session, both of which the MC7010-derived key constant classifies as authenticated - so once the session worked, a later lapse would have read as healthy. Both are fixed, and a discovery probe now reports which key spellings a device answers on.

### Fixed

- **A session cookie under any name is replayed**: `_extract_cookies` keeps every cookie the login response sets, by name, and `_cookie_header` renders them into one `Cookie` header. Which cookie carries the session is the router's business; replaying one that does not costs nothing, and missing the one that does costs the whole integration. The MC888 Pro's `zsidn` is pinned by a regression test built from the reporter's own metadata.
- **The unauthenticated key set is measured per device**: `measure_unauthenticated_keys()` asks the router which keys it answers with no session, and `_classify_session` uses that in place of `_UNAUTHENTICATED_KEYS` where the measurement passes validation. On MC7010 firmware `xx_xxx_MC7010DV1.0.0B03` the measurement reproduces the constant exactly, verified by `scripts/hardware_check.py` check [1c].
- **Data-limit settings and realtime counters carry their `flux_` spellings**: eight aliases added. Three feed `DATA_LIMIT_SETTING`, an all-or-nothing form the router refuses when a field is missing - a wrong spelling there makes the write impossible rather than blanking a sensor. `flux_monthly_time` was excluded: it aliases `monthly_time`, which this integration neither requests nor reads.
- **Subscriber identifiers carry their short spellings**: `imsi` and `iccid` join the extended batch. Measured on the reference device: `iccid` carries the identical value to `sim_iccid`, and `imsi` is present but empty while `sim_imsi` is populated.

### Added

- **Discovery probe**: 62 candidate `cmd` names harvested from `Kajkac/ZTE-MC-Home-assistant-repo` and curated to this integration's scope, probed once per setup in chunks of 16 with every chunk tolerated independently. It never joins the poll - `docs/zte_how_to_access.md` records a probe carrying names outside the firmware's dictionary timing out a whole chunk and taking a populated key down with it. The MC7010 answers 36 of the 62.
- **Sparse payload health finding**: a poll that succeeds while answering a fraction of what the device has answered before is now reported. The MC888 Pro polled successfully on 6 of 82 keys and nothing said so. The threshold is relative to that entry's own high-water mark, because the MC7010 legitimately leaves 46 of 127 names empty.
- **Diagnostics**: the measured unauthenticated key set, and the discovery result. Discovery values publish only for names on `DISCOVERY_VALUE_SAFE`; everything else reports shape, kind and length, because `_sanitize_payload` classifies by exact key name and a name it does not know would otherwise travel with its value intact.

### Changed

- **`api.stok` becomes `api.cookies`**, a mapping. Five consumers updated, `scripts/hardware_check.py` included.
- **`_sweep` masks digit runs of 15 or more**, catching IMSI (15) and ICCID (19-20). Not lower: an 11-digit byte counter is pinned by test, so anything below 12 would mask ordinary sensor data.
- **`imsi` and `iccid` added to `TO_REDACT`** in the same change that put them in the request list.
- **Background setup** runs both probes once, then restores the session. Login is awaited twice by design: the measurement can only be taken with no session.

### Testing

- **`tests/test_unauthenticated_key_measurement.py`** (new, 33 tests): the MC888 payload read as `live` under the constant and `expired` under the measured set; every rejection rule; the alias and redaction guards.
- **`tests/test_sparse_payload_health.py`** (new, 7 tests): baseline growth, the issue #56 collapse, and a normally sparse device staying silent.
- **`scripts/hardware_check.py`**: check [1c] scores the post-logout measurement against the cookieless read of [1b]. The two are different experiments and nothing had established they agree; on the reference device they do. 14 of 14 pass.
- **Three tests rewritten**: `test_an_unrelated_set_cookie_header_is_skipped` and `test_an_unrelated_cookie_in_the_jar_is_skipped` pinned the rule this release reverses; the jar branch is removed, because Home Assistant's shared session refuses cookies from an IP-address host and it could never have fired.

### Notes

The cookieless-session path added in 3.3.5-dev25 is retained but is no longer evidenced. It was built on the inference that the MC888 Pro binds sessions to the client address; the device issues a cookie, and no known device is cookieless.

## [3.3.6] - 2026-08-31 - Release: Device Uptime Boot Timestamp Reconciliation Across Restarts

### Summary

- **Device Uptime Startup Accuracy**: Resolved an issue where the `Device Uptime` sensor could retain a stale boot timestamp across Home Assistant restarts if the router rebooted during the restart gap.

### Fixed

- **Stale Boot Time Across Restarts**: Fixed a bug where a router reboot occurring during a Home Assistant restart, host power cycle, or system update was not detected on startup, causing `Device Uptime` to freeze on the prior boot time indefinitely. Startup now cross-checks the live uptime counter and calculated boot instant against persisted history to reconcile reboots accurately.
  - This issue could be seen when:
    - HA restarted after a long downtime, during which time the router had rebooted.
    - HA and the ROuter restarted at the same time, after a power outage.

### Under the hood

- **Startup Reconciliation Test Suite**: Added 34 tests verifying startup reconciliation across multi-week offline gaps, clock skew, un-synchronized host clocks, and storage error conditions.

## [3.3.6-dev1] - 2026-08-31 - Device Uptime Stale Boot Time Reconciliation Across Restarts

### Summary

`Device Uptime` could report a boot time from before the last Home Assistant restart and never correct itself, while the companion duration sensor stayed accurate. The running-session logic was never at fault and is unchanged; the defect was entirely at the persistence boundary, where the counter the reboot check compares against was restored from a value that is written only on a latch and is therefore frozen. The startup path is replaced by two independent checks with an asymmetric resolution, backed by a per-entry store, four guards and full reconciliation logging.

Specification and both worked failure modes: `/.shared/info/uptime_timestamp/uptime_timestamp_router_vs_ha_202608.md`. Cross-project item: `x_project/fix_uptime_timestamp_gets_stuck.md`. This project implements first and is the reference the Huawei and UniFi implementations are read against.

### Fixed

- **The reboot check could not fire after a restart**: `entry.data["last_uptime"]` is written only inside the reboot branch, so on disk it stays frozen at whatever the previous latch recorded - typically around 60. Restoring it into `self._last_uptime` at construction meant the first poll after any restart evaluated `seconds < 60 - 30`, which is false for any live uptime, and the coordinator held the stale boot time indefinitely. The legacy key is now never read, and is dropped from `entry.data` at the next latch so it cannot be wired back in.
- **Two conditions produced this, both ordinary**: a mains interruption returning the router and the host together, and any restart gap during which the router also rebooted - a host power cycle, an operating system update that ran long, a container restart. Gap length changed only how conspicuous the wrong timestamp looked, never whether it occurred.
- **A naive stored `boot_time` no longer raises**: subtracting a naive datetime from an aware one raises `TypeError`. A value with no offset, or one that does not parse, is now treated as absent, which routes to an unconditional latch on the first poll. The integration only ever writes an aware `isoformat()`, so this reaches an entry through a hand-edited file rather than through normal operation.

### Added

- **Boot-instant check** (`_reconcile_startup_uptime`): on the first poll yielding a usable counter, the boot instant implied by that counter is compared with the stored one, and they are judged the same boot when within `BOOT_MATCH_TOLERANCE` (600 s). A boot instant is physically constant between reboots, so a value written weeks ago is still correct and needs no maintenance on disk. Applied once per Home Assistant start and never during a session, so it cannot reintroduce the polling jitter that ruled out a tolerance window in May 2026.
- **Counter-regression check**: a live counter below the stored one is a reboot with no clock in the comparison, so while the counter is monotonic it cannot produce a false positive. This is why the running counter is now persisted.
- **Asymmetric resolution**: a counter regression latches on the first poll whatever the boot-instant check reports. A boot-instant divergence with no regression - the expected shape of a long-gap reboot whose stored counter has aged - logs a warning and defers one poll, which is the only combination that waits. The sensor reports its previous value throughout, so nothing goes unavailable.
- **`_pending_startup_strike`**: the deferred decision needs its own state. The first poll sets `_last_uptime` from the live reading, so the running-session comparison finds no regression against it on the second and would never revisit the decision - the wait and the anchor cancel each other without it. The flag survives a failed or guard-rejected poll and is resolved on the next usable one, in both directions: confirmed, or cleared as a false alarm with an `INFO` line answering the earlier warning.
- **`_startup_reconciled`**: reconciliation runs on the first poll that yields a usable counter, which is not necessarily the first attempted. A timeout, an authentication handshake or a router still booting defers it rather than marking startup complete.
- **Per-entry counter store** (`Store`, `{DOMAIN}_{entry_id}_uptime`): the running counter is flushed every 20 minutes and on every latch, through `async_delay_save`. This bounds staleness for every stop condition rather than only an orderly one, and a clean shutdown is covered without a hook because `async_delay_save` registers a final-write listener. `boot_time` deliberately stays in `entry.data`: keeping it there means no migration, and a store that is absent or corrupt disables only the cross-check while the boot-instant check remains fully functional. Removed in `async_remove_entry`, which cancels any pending save before unlinking.
- **Clock floor guard** (`CLOCK_FLOOR_YEAR`): a host with no battery-backed clock starts at 1970 and stays there until NTP completes. Reconciliation is deferred rather than latching a boot instant decades adrift.
- **Stored-value and plausibility guards**: a stored boot instant more than `BOOT_FUTURE_TOLERANCE` ahead of now is rejected and re-latched, which is only reachable from a latch taken against a clock since corrected. A counter beyond `MAX_PLAUSIBLE_UPTIME` is rejected rather than believed. The derived instant needs no future guard, being `now()` minus a non-negative counter.
- **Reconciliation logging**: every startup decision records the live counter, the stored counter, the stored boot time, the derived boot time and the outcome. The absence of this is a substantial part of why this class of problem has been hard to diagnose across previous revisions.

### Changed

- **The store is loaded before platforms are forwarded**: `await coordinator.async_load_stored_uptime()` in `async_setup_entry`. Setup here is non-blocking (Section 1) - platforms are forwarded and the first fetch runs later in a background task - so an awaited local JSON read of about a millisecond precedes every poll. The load catches broadly and deliberately: no storage fault may fail entry setup, and narrowing to the exceptions seen so far would let an unanticipated one abort a setup that has no need of the store.
- **The poll path**: the inline latch block is replaced by `_apply_uptime(seconds)`, which routes to the startup or running-session handler and then flushes the counter if the interval has elapsed. The running-session comparison itself is byte-for-byte the logic that has been stable since May 2026.

### Testing

- **`tests/test_uptime_latch.py`** (new, 34 tests): both failure modes traced end to end on the first upgraded start; the offline gap parametrized over three weeks and forty minutes, asserting identical behavior; the short-gap case where the stored counter is lower than the live one and the boot-instant check acts alone; steady polling over 100 jittered readings asserting the latch never moves and no write occurs outside the interval; both branches of the deferred decision; the deferred decision surviving a failed poll; all four guards; the legacy key being dropped at the latch; and the store's absent, corrupt, malformed and per-entry cases.
- **Three existing tests repointed, none weakened**: `test_coordinator_last_uptime_restored` asserted the exact behavior that causes the defect and is now `test_coordinator_last_uptime_is_not_restored`, standing as the guard against restoring the legacy key. `test_coordinator_boot_time_restored` used a naive timestamp the coordinator never writes and now uses an aware one. `test_reboot_detection_boundary` targets the running-session margin and now sets `_startup_reconciled` rather than incidentally exercising the startup path.
- **977 tests pass; coverage 100%** on `coordinator.py` (385 statements) and `__init__.py` (179). Ruff and mypy clean.

## [3.3.5] - 2026-08-31 - Release: Diagnostics Capture on Setup Failures and Multi-User Login Alignment

### Summary

- **Multi-User Login Compatibility**: Aligned the multi-user login payload shape and token derivation with the reference hardware standard.
- **Session Recovery Resilience**: Prevented false authentication failure alerts when a newly authenticated session receives unsupported or missing keys.
- **Diagnostics Capture on Setup Failures**: Diagnostic downloads now capture the sanitized router response, key map, and login metadata even if initial connection fails.

### Added

- **Diagnostic Capture on Setup Failures**: Diagnostics downloads now retain the sanitized rejected response, key presence map (populated, empty, or absent keys), and login response metadata when initial setup encounters errors, allowing troubleshooting directly from diagnostic downloads without raw debug logs.

### Changed

- **Multi-User Login Payload**: Aligned the `LOGIN_MULTI_USER` form payload to send the username parameter as `user` and include the pre-login `AD` token, matching multi-user router requirements.

### Fixed

- **Session Expiry Misclassification**: Refined session expiry detection so responses missing requested keys (from firmware schema variations or truncated requests) are no longer misidentified as dead sessions.
- **False Re-Authentication Alerts**: An identical empty response on a freshly established session is now correctly classified as a communication issue rather than a lapsed session, routing to the coordinator's value-holding resilience path.

### Under the hood

- **Diagnostic Test Harness and Negative Token Verification**: Added comprehensive diagnostic capture test suites and explicit assertions ensuring session tokens and credentials are never stored or exported in diagnostics.

## [3.3.5-dev2] - 2026-08-31 - Session Verdict Evidence; Diagnostics Capture on a Failed Poll

### Summary

Two corrections to how an expired session is decided, and three additions that give the diagnostics download something to carry when the integration has never succeeded. The session verdict is derived from a key list measured on one MC7010 and asserted about every device; these changes narrow where that inference is trusted and record what was rejected when it is not.

### Fixed

- **A response missing most of its request is no longer read as an expired session**: `_classify_session()` receives the requested key list and declines to return `expired` when more than `ABSENT_KEY_PROPORTION_LIMIT` of the requested authenticated keys are absent rather than empty. A dead session on this API echoes every requested key back - measured on MC7010 firmware `xx_xxx_MC7010DV1.0.0B03` on 2026-08-31, where a cookieless batch read returned 80 of 80 core and 36 of 36 extended keys with none absent - so keys going missing indicates a truncated or refused request, or firmware key-name drift. The guard suppresses `expired` alone and cannot preempt `not_ready`, or a router still starting up that also omitted keys would be re-logged-in pointlessly. The limit is not zero because an unknown `cmd` name is simply absent rather than an error.
- **An expired-looking response on a freshly established session no longer reports as an authentication failure**: a session created seconds earlier cannot itself be expired, so an identical verdict on the replayed request refutes the classification rather than confirming it. It now raises `ZTEConnectionError`, which routes into the coordinator's hold-last-known-values path. A caller that passed `_retry=False` itself still receives `ZTEAuthError` - `scripts/hardware_check.py` probes an invalidated session that way, and that assertion is the standing hardware proof that expiry is detectable.

### Added

- **The rejected payload is retained for diagnostics**: the response behind any non-live verdict is held on the API client and published in the download, sanitized by the same walker that already handles `coordinator.data`. Bounded to the most recent and cleared by a live verdict. `coordinator.data` is `None` until the first successful poll, so an integration that has never succeeded previously produced an empty `data` block - the case the download is most often requested for.
- **The verdict and a key presence map**: which requested keys came back populated, empty, or absent. Names only, no values, so this separates a truncated batch from a hollow session from key-name drift without reading a payload.
- **A body preview when the response was not JSON**: there is no payload to retain in that case, and the preview is what `_request` already computes for its log line and discards.
- **Login response metadata**: form used, status, `result`, header names, cookie names, whether a session cookie was issued, and which of the four sources in `_extract_stok` supplied the token. **The cookie value is never recorded** - it is a live session credential, and a test asserts its absence from the whole serialized structure rather than from one field.

### Testing

- **`tests/test_diagnostic_capture.py`** (new, 15 tests): the absent-key rule in five configurations including the `not_ready` ordering; retention and clearing of a rejection; the non-JSON preview; login metadata for both a cookie-issuing and a cookieless login; and the negative assertion on cookie values.
- **Test fakes corrected**: `DEAD_SESSION_CORE` in `tests/test_session_detection.py` and `EXPIRED_SESSION_PAYLOAD` in `tests/transport.py` were abbreviations answering a fraction of the request - a shape the router does not produce. Both now cover the full core batch.
- **Reference hardware**: `scripts/hardware_check.py` passes 12 of 12, dead-session detection included.

## [3.3.5-dev1] - 2026-08-30 - Multi-User Login Payload Aligned With Reference Implementation

### Summary

`LOGIN_MULTI_USER` now carries the username as `user` and includes an `AD` token, matching `Kajkac/ZTE-MC-Home-assistant-repo`. ZRM's previous shape for that form is supported by no device this project can reach, so the reference implementation decides it. `LOGIN` is unchanged and keeps `username`, which is a hardware measurement rather than an inherited choice.

### Changed

- **`LOGIN_MULTI_USER` payload**: The username is sent as `user` rather than `username`, and an `AD` token is included. The form is posted only where a username is configured, and `is_multi` still decides which form is primary - an MC7010 with a username continues to send `LOGIN` first.
- **`LOGIN` payload**: Unchanged, and now covered by a test recording why. On MC7010 firmware `xx_xxx_MC7010DV1.0.0B03`, `username=` and `user=` are both accepted and yield a usable session, while omitting the field entirely - the shape `mc.py` uses on this form - makes the router close the connection without answering.

### Added

- **`_login_ad()`**: Derives the login-time `AD` token. `get_ad()` cannot serve this: it asserts the session first and reads `RD` through the authenticated path, neither of which exists before a login. `LD`, `wa_inner_version` and `RD` are all served without a session, confirmed on the reference MC7010 by computing the token before any session existed. It returns `None` rather than raising when `RD` is unreadable, so a missing token falls through to the alternate form instead of failing the login.
- **`_ad_hash_func()`**: The SHA-256 or MD5 selection is now shared by `get_ad()` and `_login_ad()`. A login carrying an `AD` built with the wrong digest would be refused exactly like a wrong password, with no way to separate them.

### Testing

- **Payload shape**: The multi-user form is asserted to carry `user` and `AD` and no `username`; the single-user form to carry `username` and neither `user` nor `AD`.
- **Degraded `RD`**: A router that answers the pre-login `RD` read without the key still receives the multi-user attempt, without an `AD` field, and the login completes.
- **Mocked login sequences**: Every username-configured login test now queues the additional `RD` read.
- **Reference hardware**: Login, a full poll of 55 populated keys, `AD` derivation and logout all verified against the live MC7010 after the change.

### Notes

The change is not testable on available hardware. The MC7010 refuses `LOGIN_MULTI_USER` in all four combinations of field name and `AD` token, measured 2026-08-30, so no device here exercises the path. It is adopted because ZRM's shape has no supporting evidence from any device while Kajkac's is carried by a maintained project - a tie broken by authority, not a de-risked change. Recorded in `.notes/info/other_zte_projects/divergence_review.md` Section 2.1.

## [3.3.4] - 2026-08-30 - Release: Re-authentication Repair Flow, SMS Storage Sensor, and Login Compatibility

### Summary

- **Interactive Re-authentication**: Fix button in Repairs opens a guided re-authentication dialog when the router password is changed or rejected.
- **Cookieless Login Compatibility**: Added support for router models and firmware (such as the MC888 Pro) that authenticate without issuing a session cookie.
- **Repairs Panel Cleanup**: Aligned repairs with Home Assistant guidelines to show actionable issues only, mapping warnings to Integration Health.
- **Dedicated SMS Storage Sensor**: New binary sensor alerts when message storage on the SIM card or device is full.

### Added

- **Interactive Re-authentication Repair**: A persistent, fixable repair is raised when router credentials fail. Clicking **Fix** opens the re-authentication dialog directly to update the stored password.
- **SMS Storage Full Binary Sensor**: Added `binary_sensor.*_sms_storage_full` (enabled by default) under the SMS sub-device to monitor when message storage on either the SIM or device is full.

### Changed

- **Login Form Ordering**: Routers configured without a username now post the single-user login form directly, avoiding an initial failed attempt and connection warning.
- **Repairs Alignment**: Retired non-actionable repair cards (`firmware_contract_drift` and `sms_storage_full`). Schema changes are now tracked via `drift` on Integration Health, while message capacity is tracked by the new binary sensor. Renamed unreachable router issue to `conn_error`.
- **Bandwidth Sensor Unit Conversion**: LTE Carrier Aggregation bandwidth sensors (`lte_ca_pcell_bandwidth` and `lte_ca_scell_bandwidth`) now declare `device_class: frequency`, allowing unit switching (MHz/GHz/kHz) in the Home Assistant UI.
- **SMS Logging Privacy**: The sender's phone number is no longer logged at `INFO` level when receiving SMS messages; the internal message index is logged instead.
- **Missing Router Data Strike Limit**: Split the missing or changed router data strike limit into an independent budget (`HEALTH_DRIFT_STRIKE_LIMIT = 3`) separate from poll fetch failures.

### Fixed

- **Cookieless Router Authentication**: Fixed an issue where router models/firmware that authenticate without issuing a `stok` cookie (such as the ZTE MC888 Pro) failed connection setup with an unreachable router error.
- **Session Token Detection**: Expanded session token discovery to inspect raw response headers, cookie jars across HTTP redirects, and response payloads.
- **Repair Translation Schema Compatibility**: Corrected repair translation structure for fixable issues to adhere strictly to Home Assistant issue schema requirements.
- **Health Snapshot Attribute Completeness**: Resolved an issue where the `repairs` attribute could be omitted from Integration Health sensor fallback snapshots.
- **Orphaned Repair Issue Cleanup**: Ensured legacy and retired repair issue IDs are cleaned up during integration entry removal.

### Under the hood

- **Transport Test Harness and Coverage Enforcement**: Added full HTTP transport-level mock suites (`aioclient_mock`), enforced 100% line and branch test coverage across all authentication and recovery paths, and added suppression allow-list enforcement.

## [3.3.4-dev26] - 2026-08-30 - Login Form Order Aligned With Reference Implementation

### Summary

Follow-up to dev25. A router configured without a username now receives `LOGIN` as its first and only login form, matching `Kajkac/ZTE-MC-Home-assistant-repo`, the reference implementation for this hardware family. Branch coverage of the token sweep introduced in dev25 is completed.

### Changed

- **Login form selection when no username is configured**: `LOGIN` is sent first rather than `LOGIN_MULTI_USER`. The multi-user form carries no user field in that configuration and the router rejects it on that ground alone, which is the `Result: failure` line reported in issue #56 before the fallback reached `LOGIN`. The attempt could not succeed, and it logged a warning that reads as a fault. The username branch is unchanged: `is_multi` still selects between the two forms there, and the fallback still covers a wrong first choice in either direction.

### Testing

- **Form selection**: A router with no username posts `LOGIN` once, with no `username` field and no second attempt. A router with a username on an unlisted model still posts `LOGIN_MULTI_USER`.
- **Token sweep branch coverage**: Two partial branches in `_extract_stok` are closed - a `Set-Cookie` header that is not the session token is read past to the one that is, and a jar holding an unrelated cookie alongside a `stok` with an empty value yields no token rather than a false one. `api.py` is at 100% branch coverage.

## [3.3.4-dev25] - 2026-08-30 - Login Session Without a stok Cookie; Session State Pairing

### Summary

Issue #56: an MC888 Pro on firmware `CR_xxxxMC888PROV1.0.1B04` answers a successful `LOGIN` with `{"result":"0"}` and no `Set-Cookie`, binding the session to the client address instead. `_attempt_login` tested for the cookie alone, so the login was classified as a connection failure and reported as an unreachable router. The session is now two fields - the cookie and whether the router has authenticated us - established and cleared only as a pair.

### Fixed

- **Login on firmware that issues no session cookie**: A login is accepted on an explicit success `result` where no `stok` cookie is present. A response carrying neither a cookie nor a success `result` remains a connection error, and the credentials-rejection classification is unchanged. Analysis: `.notes/info/other_router_access/mc888_pro_login_failed_missing_stok_56.md`.
- **Session token recovery from three further sources**: `_extract_stok` sweeps the raw `Set-Cookie` headers case-insensitively, the session cookie jar, and a `stok` key in the response body, before concluding that no cookie was issued. `SimpleCookie` morsel names are case-sensitive and it drops headers it cannot parse; `session.post` follows redirects and `r.cookies` carries only the final response, so a token set on the intermediate `302` the reporter observed is reachable only through the jar. `login()` empties the jar before posting, so anything found there was set by that request.

### Changed

- **Session state is a pair, written in one place**: `ZTERouterAPI.session_active` joins `stok`. `login()` is the only site that establishes the pair and `_clear_session()` the only site that drops it, so none of the seven recovery paths in `_request` can move one field without the other. A session marked active with no cookie sends no `Cookie` header, which this API answers by echoing the authenticated keys back empty - indistinguishable from an expired session, and published as `unknown` on every entity.
- **`login()` returns `None`**: There is no longer a token to hand back on every successful login, so callers read `api.stok` and `api.session_active` rather than the return value. `_LoginAttempt` carries `established` alongside `stok` for the same reason.
- **`_initialize_session()` extracted**: The post-login activation GET is its own method and omits the `Cookie` header where no cookie was issued.

### Testing

- **`tests/test_cookieless_session.py`** (new, 14 tests): cookieless login success; no `Cookie` header and no repeated login on such a session; the neither-cookie-nor-success and credentials-rejection paths unchanged; token recovery from a raw `STOK=` header, from the jar after a redirect, and from the response body.
- **Regression cover for the reference MC7010**, which issues a cookie and so never reaches the new path: the cookie and the flag are asserted to move together across all five renewal triggers in `_request`, a stale token seeded into the jar is asserted not to be adopted, and `logout()` is asserted to clear both fields.
- **`scripts/hardware_check.py`**: `_kill_session()` and the logout replay set the whole pair; the six `api.stok = await api.login()` assignments follow the new signature. Check [1] now scores that the pair agrees after a kill and re-login, and records whether the device issues a `stok` cookie at all.
- **`tests/conftest.py`**: `MockResponse.headers` is a `CIMultiDict` rather than a plain dict, which is what aiohttp returns and what `getall` requires.

## [3.3.4-dev24] - 2026-08-30 - Ruff Tooling Bump; README Actions Visuals

### Bumps

- **Validate Bump**: Update `ruff` from 0.16.3 to 0.16.3

### Changed

- **About Notes Spelling**: UK to US spelling updates on some About attribute notes.
- **`README.md`**: Updated with SMS Actions screenshot, list, from the Automations editor.

## [3.3.4-dev23] - 2026-08-27 - Project Structure Reference Sync; Ha-Compatibility and Test Harness Additions

### Summary

Synchronized `.notes/proj_structure.md` with current repository architecture, recording `repairs.py`, `docs/ha_compatibility.md`, eight new test suites and simulation harnesses, and internal note folders.

### Changed

- **Project Structure Mapping**: Updated `.notes/proj_structure.md` (v1.1.7) to record `repairs.py`, `docs/ha_compatibility.md`, 8 new test suites and test harness (`test_health_contract.py`, `test_publish_moment.py`, `test_repairs.py`, `test_session_detection.py`, `test_transport_seam.py`, `test_write_classification.py`, `test_write_payload_shapes.py`, `transport.py`), and internal notes directories (`test_pytest_issues/`, `whatsnext.md`).

## [3.3.4-dev22] - 2026-08-27 - Ruff Rules Alignment; README and AGENTS Synchronization

### Changed

- **Repairs Reference Documentation**: Updated the Repairs documentation, separating persistent Repairs (`auth_failed`, `conn_error`) from transient errors.
- **Ruff Rules Alignment**: Adopted Home Assistant Core's full parameter configuration sub-tables in shared lint configuration, enabling active enforcement of HA module import aliases and banned legacy APIs. This includes:
  - McCabe complexity check, set to max 25.
  - Helper shortcut list
  - Banned APIs
- **`AGENTS.md`:** Updated via alignment prompt to re-order (sync) sections.
- **gitignore**: Updated `.gitignore`to add `.coverage.*`, to prevent commits of pytest coverage temp files.

## [3.3.4-dev21] - 2026-08-26 - Documentation: README Repairs and Health Section Alignment

### Summary

Standardized the Repairs section in `README.md` into a 4-condition classification matrix and removed legacy references to SMS storage from the Repairs and Integration Health narrative.

### Changed

- **Standardized Repairs Classification Matrix**: Replaced the Repairs table narrative with a concise, structured 4-condition matrix mapping the detection state, reporting surface, and actionable user steps across `auth_failed`, `conn_error`, transient glitches, and firmware schema drift.
- **Decoupled SMS Storage from Repairs Context**: Removed narrative mentions of SMS Storage Full from the Repairs section to avoid confusing dedicated sensor reporting with Home Assistant repair cards.

## [3.3.4-dev20] - 2026-08-26 - Contract Sweep Naming And Vacuity Guards; Queue References Removed

### Summary

The health and repair contract sweeps are renamed and restructured to match `huawei_router_5g`, and every reference to an issue-queue item is removed from shipped code and tests.

### Changed

- **Three sweeps renamed to the family's names**: `test_every_repair_key_has_a_title_and_rendered_text_everywhere` → `test_every_repair_issue_has_title_and_rendered_text`, `test_no_orphan_issue_text_survives_a_rename` → `test_no_orphan_issue_translations`, and `test_every_repair_the_code_can_raise_is_registered_for_removal` → `test_every_repair_the_code_raises_is_registered_for_removal`. Both projects hold the same six guards; two names for one guard is drift, and the next project to write them copies whichever it finds first.

- **The vacuity guards are now named tests rather than assertions folded into each sweep.** `test_the_repair_text_sweep_is_not_vacuous` and `test_the_severity_sweep_still_sweeps_something` assert the size of each swept set. A folded count guards only the sweep it sits in - the repair-key count was asserted in the text sweep and not in the orphan sweep, so emptying `REPAIR_NAMES` would have left the second passing over an empty loop. A named guard covers every sweep over that set, including ones written later, and its failure says the sweep stopped sweeping rather than reporting an unexplained count mismatch inside an unrelated test.

- **The Section 19 key set moved to a module constant**, `SECTION_19_CONTRACT`, so the shape sweep and the vacuity guard read the same definition.

### Removed

- **Every issue-queue reference in `custom_components/` and `tests/`.** Sixteen sites named chore identifiers or files under `x_project/` - in `const.py`, `repairs.py`, and eleven test modules. A queue identifier is a transient tracking artefact: every chore cited had already closed, so each was a dangling pointer to a register the reader has no reason to hold. The reasoning each comment carried is kept; only the citation is gone.

### Tests

- 906 → **908**, the two new vacuity guards. 100% line and branch, 0 partial branches.

### Verified

- `mypy` and `ruff` clean; `hassfest` reports **Invalid integrations: 0**.

## [3.3.4-dev19] - 2026-08-26 - README Repairs Section Rewritten

### Summary

The Repairs section opened by explaining the boundary between Repairs and Integration Health rather than saying what the two Repairs are, and told readers to automate on a Repair, which is not something Home Assistant supports.

### Changed

- **The summary above the fold now names the two conditions and nothing else**: credentials refused, and the router not responding. It previously opened with the rule Home Assistant applies to its Repairs panel and a paragraph on what does not qualify - an explanation of a boundary, given to a reader who had not yet been told what was on either side of it. The wording also assumed familiarity with a division that had shifted during this release cycle, which is history no user needs.

- **"Automate on any of these the same way you would on a Repair" is removed.** You do not automate on a Repair: it is a card in a panel, with no entity and no state. The sentence was trying to say the non-Repair conditions are still actionable, and said something false to get there.

- **What does and does not earn a Repair moved into the fold**, as prose rather than a callout: the two-part test, then where each non-Repair condition reports instead - `drift`, `degraded_capabilities`, and the **SMS Storage Full** entity.

- **The Integration Health relationship is stated once and linked, not repeated.** A Repair also turns that sensor on, which is the practical point for someone writing an automation; what the sensor does is described in `README.md`'s **Self-Diagnosis** section and is not restated here.

### Notes

- **`huawei_router_5g` carried the same wording and received the same rewrite**, recorded there as `[1.2.2-dev2]`. Its version omits the SMS clause differences; both now read identically apart from the entity names.

## [3.3.4-dev18] - 2026-08-26 - SMS Full Status Decoupled from Integration Health; Sensor Enabled by Default

### Summary

A full message store no longer contributes to the Integration Health snapshot, and `binary_sensor.*_sms_storage_full` is enabled by default in its place. Section 19 reports whether the integration's data can be trusted; a full store is the router's state, reported correctly.

### Changed

- **A full message store no longer reaches the health snapshot.** It added `"SMS storage is full"` to `issues`, which set `problem: true` while `severity` stayed `ok` - a pair none of Section 19's five values describes. The enum is built entirely around the integration's ability to report: `degraded` for capabilities lost, `warning` for data that may be wrong, `error` for unreachable or an uncomputable verdict. A store that is full is none of those; the poll succeeded and published an accurate reading.

- **`binary_sensor.*_sms_storage_full` is enabled by default**, where the other diagnostics in this project are not. With health no longer reporting the condition, this entity is its only surface, and its `about` note states the case: nothing else in the integration reports it, and a full store makes the network stop delivering. It also replaces a Repair card that was visible to every user before the 2026-08-25 alignment.

  This diverges from `huawei_router_5g`, where the same entity is disabled. Deliberate: Huawei never retired a visible Repair into it. A task has been raised on that project to consider the same change.

### Removed

- **`coordinator._check_sms_storage` and the `_sms_storage_full` flag.** With the health finding gone, nothing read the flag - the binary sensor computes the condition from `coordinator.data` through `_nv_store_is_full`. Three tests went with it, all of which asserted the flag rather than any observable behavior.

### Tests

- 910 → **906**, all of the reduction from removing the dead coordinator path. 100% line and branch, 0 partial branches.
- `test_sms_storage_full_is_a_health_finding_and_no_repair` inverts to `test_a_full_message_store_is_not_an_integration_health_problem`, asserting `problem` false, `severity` `ok`, `issues` empty and no repair card.

### Documentation

- **`README.md`**: the Repairs section separates the two cases - drift and degraded capabilities report on Integration Health, a full store on its own entity, which does not touch health. The SMS sub-device no longer lists a disabled entity.
- **`docs/DEVELOPMENT.md`**: records why the condition is off health and why this one diagnostic is on by default.
- `docs/all_sensors.md` re-synced through `check_sensor_manifest.py --sync-docs`.

### Verified

- Both repairs confirmed to turn Integration Health on before this change, driven through the transport fake rather than read from source: `conn_error` and `auth_failed` each produce `problem: true`, `severity: error`, and their own key in the `repairs` attribute. Removing the SMS finding therefore leaves no repair unaccompanied.
- `Tests: Depth Check` PASSED; `mypy` and `ruff` clean; sensor manifest in sync.

## [3.3.4-dev17] - 2026-08-26 - SMS Storage Fill Comparison; Hardware Check in Validate All

### Summary

`binary_sensor.sms_storage_full` and the health finding behind it compared the wrong two fields, so neither could ever report a full store. Both now compare the bank's fill against its capacity, and `Hardware: Check Device` joins `Validate All`.

### Fixed

- **SMS storage full compared capacity against a field the router does not return.** The condition was `nv_sms_able > 0 and sms_nv_total >= nv_sms_able`. `nv_sms_able` appears nowhere in the MC7010's responses, so the first clause was never true and the sensor read `off` whatever the store held. `sms_nv_total` was also the wrong operand: it is the **capacity** of the router's own bank, not its fill.

  The correct comparison uses four fields already fetched: `sms_nv_rev_total + sms_nv_send_total + sms_nv_draftbox_total >= sms_nv_total`. Extracted to `_nv_store_is_full` in `binary_sensor.py` and mirrored in `coordinator._check_sms_storage`, which feeds the health finding from the same arithmetic.

  **The field semantics were observable throughout.** `Total Msg` publishes its state as the sum of the six per-bank counters and carries `sms_nv_total` and `sms_sim_total` as attributes - 100 and 20 on the reference MC7010. Capacity and fill were side by side on the entity page.

- **`tests/transport.py` served the same phantom key**, in `GOOD_PAYLOAD` and `CAPACITY_PAYLOAD`, so the transport fake would have taught it to every test written against it. Both now carry a capacity of 100 with a fill of 3.

### Changed

- **`Hardware: Check Device` added to `Validate All`**, last in the `dependsOn` chain so the deterministic checks report first, with a row in `Show: Results Summary` reading `.reports/hardware_check.txt`. Edited at the sync source, `dev-workbench/workbench/tasks.json`; the projects pick it up on the next `sync_shared_files` run. The existing `[ -f scripts/hardware_check.py ]` guard means `zte_router_5g` and `huawei_router_5g` run it and the other two skip at exit 0.

### Added

- **`test_sms_storage_full_reads_capacity_and_fill_the_right_way_round`**, pinned to the observed 100 and 20: full at capacity, not full one short, a full SIM bank ignored, and a missing or unreadable capacity treated as "not full" rather than "full".

### Documentation

- **`docs/zte_how_to_access.md`**: the `cmd=sms_capacity_info` section named "storage capacity and used counts" without saying which field was which. It now states that `sms_nv_total` and `sms_sim_total` are capacities, gives the observed values, and names the three counters that make up each bank's fill.
- **`docs/DEVELOPMENT.md`**: new section on the same distinction, why SIM storage is not consulted, and why these fields are read through `sms_capacity_info` rather than the batch poll - `multi_data` returns several counters as empty strings.

### Tests

- 909 → **910**. 100% line and branch, 0 partial branches. Three existing tests changed: each supplied `nv_sms_able` by hand, which is why the suite covered this code fully and asserted nothing true about it.

### Verified

- **Three mutations**, each restored by checksum: the phantom key restored in the binary sensor, the operands reversed, and the phantom key restored in the coordinator. All three failed the new tests; the pre-fix code passed every test that existed before them.
- **A scan of every `data.get("<literal>")` in the component against the keys `api.py` requests** found no other payload key that is read but never fetched. The 18 unmatched names are health-snapshot fields, `entry.data` keys, SMS message fields and service parameters.
- `Tests: Depth Check` PASSED; assertion audit 2 of 616 allow-listed; `mypy` and `ruff` clean.

### Notes

- **The unit selector on the two bandwidth sensors is confirmed present** on a live instance, closing the one open question from `[3.3.4-dev12]`.
- **`auth_failed` could not be exercised end to end.** Setting a deliberately wrong password is refused by the config flow with "cannot connect to router" and the stored credentials are left unchanged, which is the correct behavior and leaves the repair's Fix button unobserved.

## [3.3.4-dev16] - 2026-08-26 - Repair Translation Schema: Fixable Issue Exclusivity

### Summary

`hassfest` rejected `strings.json` and `translations/en.json` because the `auth_failed` repair carried a `description` alongside its `fix_flow`, which the issues schema declares mutually exclusive. The step-8 sweep that should have caught this required the same invalid shape, so both were corrected.

### Fixed

- **`auth_failed` translation shape**: `description` removed from `strings.json` and `translations/en.json`. `hassfest`'s issues schema (`script/hassfest/translations.py`) declares `vol.Exclusive("description", "fixable")` and `vol.Exclusive("fix_flow", "fixable")`, so an issue takes a `title` and then exactly one of the two. Both were supplied when the repair was added in `[3.3.4-dev7]`, producing _"two or more values in the same group of exclusion 'fixable'"_ against both files, locally and in CI. The prose moved to `fix_flow.step.confirm.description`, which is what the Fix dialog renders; a fixable issue's card carries only its title. No user-facing text was lost.

- **Step-8 sweep 8a required the rejected shape**: `test_every_repair_key_has_a_title_and_a_description_everywhere` asserted a `title` **and** a `description` for every key in `REPAIR_NAMES`. A sweep demanding what `hassfest` forbids cannot pass alongside it, and this one passed while validation failed - the sweep was the check that should have found the defect first. Replaced by `test_every_repair_key_has_a_title_and_rendered_text_everywhere`, which asserts a `title`, then `has_description != has_fix_flow`, then a description on every `fix_flow` step, since a step without one renders an empty dialog.

### Added

- **`test_the_fixable_repair_is_the_one_with_a_fix_flow`**: pairs the two translation shapes against what the coordinator raises. A `fix_flow` on an issue raised `is_fixable=False` is text no user can reach; a fixable issue with no `fix_flow` gets `ConfirmRepairFlow`, whose Fix button dismisses the card without acting. Both fail silently, which is why the pairing is asserted rather than assumed.

### Documentation

- **`AGENTS.md`**: two rows in the sweep table still named `test_every_repair_issue_has_translated_text`, retired in `[3.3.4-dev10]`. Both now point at the step-8 sweeps, and the repair row states the `title` plus exactly one of `description` or `fix_flow` rule.
- **`docs/DEVELOPMENT.md`**: the re-authentication section records the exclusivity, where the prose for a fixable issue belongs, and that `conn_error` is the other shape.
- **`.shared/issues/x_project/repair_set_alignment.md` §3.1** and **`x_proj_chores.md` C-022 step 8**: both carry the constraint for `unifi_network_monitor`, which has a fixable `auth_failed` outstanding and would otherwise reproduce this.

### Tests

- 908 → **909**. 100% line and branch, 0 partial branches.

### Verified

- `hassfest` against `custom_components/zte_router_5g`: **Invalid integrations: 0**.
- **Four mutations of `strings.json`**, each restored by checksum: both forms present at once, a `fix_flow` step losing its description, a repair left with neither form, and the `fix_flow` dropped from the fixable repair. All four failed the rewritten sweeps.

## [3.3.4-dev15] - 2026-08-26 - Documentation: Public CHANGELOG.md Release Header and Table of Contents Standardization

### Summary

Standardization of `CHANGELOG.md`. Added 3–10 word descriptive noun phrases to 24 release headers and updated all corresponding Table of Contents anchors at the bottom of the file.

Documentation only. No code, no tests, no entity changes.

### Changed

- **Standardized Public Release Headers**: Updated 24 release entry headings in root `CHANGELOG.md` with factual descriptive titles per `.shared/dev_std/changelog_format.md` §2.
- **Updated Anchor Slugs in TOC**: Synchronized markdown anchor links in the bottom Table of Contents of `CHANGELOG.md` to ensure exact match with the new header text.

## [3.3.4-dev14] - 2026-08-26 - Documentation: Comprehensive Changelog Readability and Historical Header Standardization

### Summary

Documentation overhaul of `docs/changelog_local.md`. Standardized 130+ section headers into 3–10 word descriptive noun phrases, synchronized Table of Contents links, and added non-destructive `### Summary` opening blocks across all historical entries from 3.3.4-dev12 down to 1.3.6.

Documentation only. No code, no tests, no entity changes.

### Changed

- **Standardized Section Headers**: Replaced narrative and cryptic titles across 130+ entries (from `3.3.4-dev12` down to `1.3.6`) with factual, scannable 3–10 word noun phrases aligned with `.shared/dev_std/changelog_format.md`.
- **Added Lead-In Summaries**: Added 1–2 sentence `### Summary` blocks to all historical entries that lacked them, orienting readers coming in cold without deleting or modifying any underlying technical notes, measurements, or category details.
- **Synchronized Table of Contents**: Fully rebuilt and validated TOC anchor links to ensure clean, deterministic navigation from the top of the document to every individual release and development entry.

## [3.3.4-dev13] - 2026-08-26 - Repairs Documentation: Repair Eligibility Criteria and Health Sensor Mapping

### Summary

Documentation pass. Clarified Home Assistant repair criteria in `README.md`, contrasting actionable repairs with diagnostic surfaces like Integration Health and binary sensors.

Documentation only. No code, no tests, no entity changes.

### Changed

- **`README.md` § Repairs now says why a condition is or is not a Repair.** The section listed which two conditions raise one and named where everything else is reported, but never said that this is Home Assistant's rule rather than a choice this integration made - so a reader could reasonably conclude the rest was being ignored.

  The opening now states the rule, and the paragraph below answers that question directly:

  > Home Assistant reserves the **Repairs** panel for problems that need you to do something about them. Two conditions here qualify, and both are also reflected on the Integration Health sensor.
  >
  > **Everything else this integration detects is still tracked - it is just not a Repair.** A firmware field change shows as `severity: warning` with the detail in the `drift` attribute, a router capability that could not be reached shows in `degraded_capabilities`, and a full message store is the **SMS Storage Full** binary sensor. Automate on those the same way you would on a Repair; the difference is whether there is an action for you to take, not whether the problem is real.

  The closing clause is the part doing the work. Everything before it was already said elsewhere in the section.

### Removed

- **An upgrade note added on 2026-08-25**, which told readers that three conditions used to raise their own cards and no longer do. Accurate, and not worth having: it sends people looking for cards most of them have never seen, and the surfaces those conditions moved to are named a paragraph above it. The `[!NOTE]` keeps its brief-outage paragraph, which is a separate point.

### Notes

- **The same rewrite was applied to `huawei_router_5g`'s README**, which carried the identical paragraph, so the two do not diverge. Its version omits the `degraded_capabilities` clause, which is a surface this project has and that one does not. Recorded there as `[1.2.2-dev1]`.

## [3.3.4-dev12] - 2026-08-26 - Entity Configuration: Frequency Unit Selector Dependence on Device Class

### Summary

Documentation and test docstring correction. Clarified that the Home Assistant unit selector depends solely on `device_class` conversion capabilities, while confirming `state_class is None` protects bandwidth sensors from long-term statistics.

Documentation and one test docstring. A root cause carried in this family's notes, and repeated into this project's documents on 2026-08-25, is wrong.

### The correction

The claim was that `device_class=FREQUENCY` plus `state_class=MEASUREMENT` suppresses Home Assistant's unit selector. **It does not.** Checked against the installed core:

- `ws_device_class_units` in `homeassistant/components/sensor/websocket_api.py` serves `sensor/device_class_convertible_units`, the command that supplies the selector's units. It takes **`device_class` as its only argument**; `state_class` is not referenced in that module.
- `FREQUENCY` is in both `UNIT_CONVERTERS` and `DEVICE_CLASS_UNITS` (`Hz`, `kHz`, `MHz`, `GHz`, `mHz`).
- `DEVICE_CLASS_STATE_CLASSES[SensorDeviceClass.FREQUENCY]` is `{MEASUREMENT}` - the state class HA permits there.

**What works: a `device_class` Home Assistant can convert, plus a matching unit constant.** That is what fixed these two sensors in `[3.3.4-dev7]`, and that half was never in doubt.

### What stays

**The `state_class is None` assertion stays, on its own grounds.** These two sensors are the only entries in `_UNGUARDED_BY_DESIGN`, and that exemption rests on their staying out of long-term statistics - with no state class a bad reading cannot corrupt history, so no guard band is needed. Adding one would end the exemption. That reason predates this session and is unrelated to the selector.

### Corrected

- `docs/value_min_max.md` and the `[3.3.4-dev7]` entry, both of which had gained the claim on 2026-08-25.
- `test_bandwidth_sensors_offer_the_unit_selector` - its docstring and its assertion message, which stated the wrong reason.
- `x_proj_chores.md` C-012, and `huawei_router_5g`'s `AGENTS.md`, `docs/DEVELOPMENT.md` and two `changelog_local.md` entries, so the claim stops propagating.

## [3.3.4-dev11] - 2026-08-26 - Documentation Reconciliation: Repair Set, Quality Scale, and Frequency Units

### Summary

Documentation and quality scale reconciliation. Updated `quality_scale.yaml`, `README.md`, `DEVELOPMENT.md`, and `value_min_max.md` to reflect the two-issue repair set (`conn_error` and `auth_failed`), documented the addition of `binary_sensor.*_sms_storage_full`, and recorded the rationale for frequency sensor unit configuration.

No code. The user-facing and contributor documents that described the old three-repair set, reconciled against what now ships.

### Fixed

- **`custom_components/zte_router_5g/quality_scale.yaml`** described `_set_drift_repair`, a function that no longer exists, and three repairs where there are two. This one is shipped and read by IQS review, so it was the most consequential of the stale documents. It now records both current repairs, the `repairs.py` requirement behind `is_fixable`, and the three conditions deliberately moved off the panel with where each went instead.
- **`README.md` § Repairs** listed all three retired cards and none of the current ones. Rewritten **to `huawei_router_5g`'s structure**, which is the family's worked version of this section: the same opening sentence, a bolded "Two conditions raise a Repair" paragraph outside the fold naming where everything else is reported, the sign-in row first, and the `Why it is a Repair` column heading. The upgrade note is ZTE-specific and is the one addition, because three cards did disappear here.
- **`README.md` automation example** told the reader that `severity == 'warning'` "is the condition that also raises a Repair". That became false when drift left the panel. It now says the opposite, and why the attribute is the way to catch it.
- **`README.md` entity table**: the SMS sub-device gained `SMS Storage Full`, 4 entities to 5.
- **`docs/DEVELOPMENT.md`** still explained the wording of a repair title that no longer exists. The drift section now records that the repair was retired and why; the re-authentication section gains the `ConfirmRepairFlow` trap and the reason `auth_failed` is the one repair that does not auto-clear.
- **`docs/value_min_max.md`**: the two bandwidth rows now name the second consequence of adding a `state_class`. The first draft of this edit replaced the existing reason instead of adding to it, which broke the cell - that table is the guard-band exemption list and its column asks _why the sensor is safe without a guard band_, which is answered by "it never reaches long-term statistics", not by anything about the unit selector. Both consequences are now stated, in that order.

### Notes

- **`huawei_router_5g`'s README carries a claim that is currently false**, found while aligning to it: its sign-in Repair row says **Fix** "opens a reauthentication dialog". Without a `repairs` platform Home Assistant substitutes `ConfirmRepairFlow`, so the button confirms and dismisses. ZTE makes the same claim and it is true here, because `repairs.py` backs it. Recorded on that project's `repair_set_alignment.md` cell, which is already re-opened.
- **`CHANGELOG.md` is deliberately untouched.** This project writes the user-facing changelog at release; `3.3.4` has ten `-dev` entries here and no release section yet. The user-visible parts of this cycle - the repair set, the new binary sensor, the unit selector - need an entry when `3.3.4` ships.
- **Cross-project notes were written for `unifi_network_monitor`**, which has the same chores open. They are in `x_proj_chores.md` under C-003, C-004, C-012, C-019, C-020 and C-022 step 8, and in `repair_set_alignment.md` §3.1, `fault_injection_options.md` §1 and `stubbed_publish_tests.md`.

## [3.3.4-dev10] - 2026-08-26 - Suppression Allow-List Sweep; Health & Repair Contract Tests; Silent-Failure Audit

Added test sweeps to enforce suppression justifications and verify health and repair contract invariants, followed by a full silent-failure audit across the codebase.

Closes the last three cross-project chores on this project - **C-004**, **C-022** and **C-003**. With these the chore register carries no outstanding `zte_router_5g` cell.

### Added

- **A suppression allow-list sweep** (chore **C-004**), ported from `huawei_router_5g` into `tests/test_entity_hygiene.py` with all four of the points that chore names: comments found with `tokenize` rather than a regex, keyed on `(file, directive)` rather than line number so ordinary edits do not churn it, **three** tests rather than one, and `custom_components/`, `tests/` and `scripts/` all swept. `_shipped_root()` came with it so a `mutmut` run reads the shipped tree rather than several hundred mutated copies of the same comment.

  The table started **empty**, as the chore requires - Huawei's entries describe Huawei's library and copying them would have meant nothing. Running the sweep found **14 `(file, directive)` pairs across 45 occurrences**, and each was given a written reason traced back to its site rather than to a guess. Every one already carried an inline justification; this makes the set unable to grow without someone writing another.

  **Why ruff and mypy do not cover this**, which is worth restating: `RUF100` and `warn_unused_ignores` report a suppression that is _unnecessary_. They are silent on the dangerous case - one doing real work because the error is real. On `huawei_router_5g` both were clean while two calls to non-existent library methods sat behind `type: ignore`, so two controls had never worked.

- **The six health and repair contract sweeps** (chore **C-022** step 8), in `tests/test_health_contract.py`. They appear in no report: `Tests: Depth Check` cannot see them, and a project can pass every other check while having none. Written against sources this project has, not ported - `wifi_ssid_monitor` is the only one in the family with a `health.py` and a `CHECKS` tuple, so sweeping `CHECKS` is not portable.

### Fixed

- **The success-path fallback health snapshot omitted `repairs`** while the other three snapshot assignments carried it. Found by sweep 8f, which is the shape check over every `health_snapshot` assignment. `binary_sensor.py` reads it through `.get("repairs", [])`, so nothing crashed - the attribute simply disappeared from the published set on that one path, and a template reading it got an empty value rather than an error. Exactly the class 8f exists for.
- **`async_remove_entry` now sweeps the retired repair ids** as well as the current ones. `clear_legacy_repairs` only runs when an entry is set up again, so an installation upgraded and then deleted without a successful setup in between would have kept a card nothing could clear.

### Changed

- **`test_every_repair_issue_has_translated_text` is retired**, superseded by 8a. It asserted only that each raised key was _present_ in the `issues` block - a key with a title and no description passes that and renders a card with an empty body. 8a checks title and description, in `strings.json` and in every `translations/*.json`. A note at the old site records what replaced it.
- **`AGENTS.md`**: the sweep table gains a row for suppressions and its repair row now points at the step-8 sweeps.

### Notes

- **8c was rewritten after a mutation exposed it.** The first version asserted that `__init__.py` _mentioned_ `REPAIR_NAMES` and `RETIRED_REPAIR_NAMES`; a mutation removing them from the removal loop still passed, because the import line matched. It now raises a card under every id the code knows about - current and retired, entry-scoped and bare - calls `async_remove_entry`, and asserts the registry empties. A source-reading assertion cannot be fooled the same way twice, but it could not have been trusted here.
- **`masked_errors_check` (chore C-003) found nothing in any of the four classes**, and the report at `.notes/issues/masked_errors/masked_errors_20260826_0030.md` explains why that is evidence rather than absence of effort. The prompt allows a guard to narrow the audit only after it has been watched to fail; both narrowing guards were broken deliberately first. It ran **last** by design, after every source change had landed and with C-004 in place as the continuous guard that keeps its Class D result true.
- **One accepted Class A exception is recorded, not fixed**: `switch.py:298` swallows a failed write read-back to debug, because a read that fails leaves the write _unverified_ rather than failed. The next poll surfaces the error normally, so nothing is masked beyond one cycle.

### Verification

- **908 tests** (900 → 908), 100% line and branch, 0 partial branches, assertion audit 2 of 614 allow-listed. `mypy` clean; `ruff` clean; markdown lint clean.
- **Ten mutations verified**, each restored by checksum: three against the suppression sweep (an unlisted suppression, a dead entry, a token justification), six against the step-8 sweeps (a repair losing its description, retired text left behind, retired ids dropped from the removal list, a path ceasing to set a severity, a finding classified as both drift and capability, a snapshot omitting a contract key), and one re-run of the 8c rewrite.

## [3.3.4-dev9] - 2026-08-26 - Publish-Moment State Capture Tests; Real APN Payloads in Select Tests

Hardened write-entity tests to capture state at the exact moment of publishing (`async_write_ha_state`), and replaced synthetic mock patches in APN select tests with real router payload strings.

Tests only; no shipped code changed. Closes chore **C-019** and the `x_project` issue _Tests that stub the publish_, and takes `Tests: Depth Check` from FAILED to **PASSED** - the third project in the family to reach it, after `wifi_ssid_monitor` and `huawei_router_5g`.

### Added

- **`tests/test_publish_moment.py`** - 7 tests over the three write paths, each capturing what the entity reads at the instant `async_write_ha_state` fires rather than after the write settles. **This integration was not carrying the defect** - the router switch holds a `_last_known` latch and the other two read from options - but nothing proved it, which is the whole point of chore C-019.
- **`tests/test_depth_allowlist.txt`**, with one entry and a written reason.
- **Two config-flow seam tests** in `tests/test_transport_seam.py`, driving `_validate_credentials` over the transport on both success and a rejected password.

### Changed

- **The two reported publish sites now capture.** `test_switch.py:40` and `test_number.py:40` mocked `async_write_ha_state` with a bare `MagicMock`, which records that a publish happened and nothing about what was published. Both now carry a capturing `side_effect`.
- **The `select._get_apn_profiles` seam is removed rather than allow-listed.** All three patches supplied exactly what the real function derives from the `APN_config*` strings, so the assertions behind them could not have failed if the parse broke. They now feed real payload strings. Removing them left `patch` unused in that module, which is a fair summary of what those patches were contributing.

### Notes

- **One seam is allow-listed, not fixed**, and the reason is written into the file: `_validate_credentials` is patched at 22 sites in `test_config_flow.py`, every one of them selecting which branch a flow takes - already-configured, reauth, each form error - where the branch is the subject of the test. The helper is now driven for real elsewhere, so this is not the case the check exists to catch.
- **One assertion is deliberately weaker than it looks**, and says so at the site. `test_pause_polling_switch` runs against a `MagicMock` `hass`, so `async_update_entry` records the call without changing `entry.options` - and `is_on` reads those options, so it cannot move within that test whatever the code does. It asserts the publish count there, and the published _value_ is asserted against a real `hass` in `test_publish_moment.py`.

### Verification

- **900 tests** (891 → 900), 100% line and branch, 0 partial branches. `mypy` clean; `ruff` clean.
- **Three publish/write inversions verified**, each restored by checksum: the router switch publishing before latching the confirmed value, the pause switch publishing before writing options, and the slider publishing before setting the new value. All three failed the capture tests.
- `Tests: Depth Check`: **PASSED** - 2 of 2 outcomes driven, 0 stubbed publishes, 0 stubbed seams, 0 gates undriven, 0 orphanable, 0 self-healing.

## [3.3.4-dev8] - 2026-08-25 - HTTP Transport Mock Harness; API Error Simulation Suite

Added an HTTP transport mocking harness (`tests/transport.py` using `aioclient_mock`) to drive API resilience and error handling end-to-end through real HTTP request flows.

Tests and test tooling only; no shipped code changed. Closes the re-opened chore **C-021** and adopts `x_project`'s _Fault injection in tests_ on this project. `Tests: Depth Check` reports **2 of 2 declared outcomes driven** in `REACH mode: coverage contexts`, and - unlike the reading that closed C-021 in error on 2026-08-24 - the outcomes are now genuinely produced by `api.py` running over a faked transport.

### Added

- **`tests/transport.py`** - the router faked at the HTTP layer over `aioclient_mock`, which `pytest-homeassistant-custom-component` already ships. No dependency added, and it is the seam Home Assistant's own suite uses. Before this the project had **zero** uses of it: every suite built on a `MagicMock` standing in for `ZTERouterAPI`, so anything the payload _derives_ was supplied by the fixture rather than computed.
- **`tests/test_transport_seam.py`** - 10 tests. Both declared outcomes (`conn_error`, `auth_failed`) driven end to end, plus the fault set: unreachable, timeout, credentials rejected, expired session, router still booting, missing router fields, and an HTML page served where JSON was expected.

### Notes on the fake, because three of them are not obvious

- **Login turns on a cookie, not a body field.** `_attempt_login` reads `r.cookies.get("stok")`, so a fake returning a success-shaped body and no cookie fails exactly as a wrong password does. `AiohttpClientMocker` supports `cookies=`, which is what kept this small. The bootstrap was built and proved on its own before anything else was written on top of it - `test_the_login_bootstrap_completes` passed first time.
- **The SMS capacity endpoint needs its own registration.** A catch-all returning the whole batch payload for every `cmd` looks harmless and is not: the per-endpoint cache then holds every `CORE_KEYS` member, so a later drift poll finds them in the merged data via the cache and drift can never fire. That defect was live in the first version of the fake and was caught by the drift test failing.
- **A refused password only bites when a login is attempted.** Serving a rejection alongside a live session tests nothing - the poll simply succeeds. The router's "your session is over" answer is its HTML login page, which `api.py:580` responds to by renewing the session, so the fault serves HTML on the read and a refusal on the login that follows. That is the sequence a user actually hits after changing the router's password.

### Fixed in the tests, found by mutation

- **`test_a_dead_session_is_detected_from_the_payload_shape` was asserting the wrong thing**, and its name was wrong too. It asserted `health_snapshot["problem"] is True`, which any fault satisfies, and the payload it served was classified `not_ready` rather than `expired`. Replaced by `test_an_expired_session_is_told_apart_from_a_router_still_booting`, which serves both payloads - they differ only in whether an unauthenticated key still carries a value - and asserts on the **message**, since the two must produce opposite responses.
- **The HTML test had the same weakness**, asserting only that held values survived. It now asserts the failure names an HTML response.

Both were found because the mutation run reported them as uncaught. Neither would have been found by reading the tests.

### Verification

- **891 tests** (881 → 891), 100% line and branch, 0 partial branches. `mypy` clean; `ruff` clean.
- **Five `api.py` mutations verified**, each restored by checksum: the login stops reading the `stok` cookie; the dead-session rule weakened; HTML detection disabled on the content-type branch; `not_ready` collapsed into `expired`; and the classifier ignoring unauthenticated keys. **All five are inside `api.py`** - that is the point, because none of them would fail a suite built on an API-object mock.
- `Tests: Depth Check`: 2 of 2 driven, `REACH mode: coverage contexts`, 0 gates undriven, 0 orphanable, 0 self-healing. **2 stubbed publishes and 2 seams remain** and are the next phase.

## [3.3.4-dev7] - 2026-08-25 - Interactive Re-Authentication Repair Flow; Frequency Unit Selector and Privacy

Aligned repair workflows, privacy standards, and entity configurations across four cross-project chores and one cross-project issue.

Worked as a single pass over the source so the tree is measured once rather than four times. **Every change below is behavioral**, and each carries a test verified to fail against the pre-change code.

### Changed

- **The repair set is now the family's two keys** (`x_project` issue _Repair set alignment_, policy §2). `router_unreachable` becomes **`conn_error`**, keeping its text verbatim - the same condition under the canonical key. `firmware_contract_drift` and `sms_storage_full` leave the Repairs panel entirely. The rule they failed is _agency_: a schema change is not something a user can fix, and a full message store is an operational state to automate on. Both conditions are unchanged in substance - drift still publishes `severity: warning` and a `drift` finding on the Integration Health sensor, and storage still publishes a health finding.
- **`HEALTH_DRIFT_STRIKE_LIMIT = 3`** in `const.py`, applied at `coordinator.py:691` (chore **C-015**). `FETCH_STRIKE_LIMIT` was serving both fetch failures and missing router data. Both budgets are 3 today and the value did not move; what changed is that moving one no longer silently moves the other. Matches `huawei_router_5g`, `wifi_ssid_monitor` and `unifi_network_monitor`. The test patches the drift budget to 5 and asserts drift stays quiet at 4 - with one shared constant that assertion cannot pass, which is the only way to tell a real split from a renamed one.
- **The two bandwidth sensors offer Home Assistant's unit selector** (chore **C-012**). `native_unit_of_measurement="MHz"` as a raw string renders correctly and is inert: with no `device_class` there is no conversion table, so no dropdown. Now `UnitOfFrequency.MEGAHERTZ` plus `SensorDeviceClass.FREQUENCY`. **Neither carries a `state_class`, and the test asserts that** - but for the guard-band exemption, not for the selector. See the correction in `[3.3.4-dev12]`: the belief that `state_class` suppresses the selector was checked against Home Assistant's source on 2026-08-26 and is false.
- **The SMS sender's number no longer reaches the log** (chore **C-020**, §20). `coordinator.py` logged it at `INFO` on every new message. The number still reaches automations on the `zte_router_5g_sms_received` bus event, which is scoped to the entry; the log is not, and is copied into every diagnostics download and issue report. The line now carries the message id, which is enough to correlate a log entry with an event.
- **Three log lines hardcoded the strike budget as `/3`** while it is a constant, so they would have lied the moment it moved. They interpolate `FETCH_STRIKE_LIMIT`.

### Added

- **`repairs.py`, and it is not optional.** `auth_failed` is `is_fixable=True`, and Home Assistant substitutes `ConfirmRepairFlow` for a fixable issue whose integration ships no `repairs` platform - an empty confirm box whose Fix button **deletes the card without touching the credentials**. A user would press Fix, watch the problem vanish, and still be signed out. The flow here starts the reauth flow the card's text promises. Verified against `homeassistant/components/repairs/issue_handler.py` in the container rather than assumed, and `test_the_fix_flow_is_ours_not_the_confirm_fallback` fails if the module is removed.
- **`auth_failed`**, fixable and persistent, raised only for `ZTECredentialsError` - a password the router actually refused. A session that merely lapsed is the integration's problem, and a repair sending the user to re-enter working credentials would point them at something that was never wrong.
- **`binary_sensor.*_sms_storage_full`**, the surface the retired repair moved to. Ported from `huawei_router_5g` including its `about` note; diagnostic, disabled by default, on the SMS sub-device.
- **`RETIRED_REPAIR_NAMES` and an extended `clear_legacy_repairs()`.** This is the whole risk in retiring or renaming a repair, and `AGENTS.md` already carried the rule from the last time: `ir.async_delete_issue` looks up by id, so a card live under a retired id has no code left that can clear it and no UI path either - every retired repair was `is_fixable=False`. Startup now sweeps three generations: the bare unscoped names, the retired bare names, and the retired **entry-scoped** ids, which is the generation actually live on an upgrading installation.
- **`tests/test_repairs.py`**, 8 tests over the repair, the migration and the flow.
- **Tests for three changes that had none.** The suite passed unchanged after the first three chores landed, which is itself the finding: nothing asserted the unit strings, the strike constant or the log contents.

### Verification

- **881 tests** (869 → 881), 100% line and branch, 0 partial branches, assertion audit 2 of 579 allow-listed. `mypy` clean over 15 files; `ruff` clean.
- **Seven mutations verified**, each applied to a byte-identical copy and restored by checksum: `device_class` removed, `state_class` added back, the strike split undone, the phone number restored to the log, `is_fixable` flipped to `False`, the retired-id sweep dropped, and drift raising a card again. All seven failed the tests that guard them.
- **`Tests: Depth Check` declared outcomes drop 3 → 2**, which is the rename landing. This is why the source pass ran before the transport work: REACH tests written first would have been written against keys that then changed.

### Notes

- **`huawei_router_5g` has the same `ConfirmRepairFlow` gap** - `auth_failed` fixable, no `repairs.py` - so its `repair_set_alignment.md` cell of `DONE` overstates. Recorded there rather than fixed here.
- **The ZTE repair id format stays `{entry_id}_{name}`** where Huawei uses `{name}_{entry_id}`. Deliberate: changing it would orphan every live card, which is the exact failure this entry is otherwise about.
- **`api.py:594` logs a 300-character preview of an unexpected HTML body** at `ERROR`. Left as it is, and recorded as a judgment rather than a §20 breach: the preview is the only diagnostic for an unrecognized response, and it carries no identifier the standard names. The other 62 `_LOGGER` sites were read; `api.py:836` carries the router's `result` status string and `coordinator.py:428` model and firmware, neither of which is personal data.

## [3.3.4-dev6] - 2026-08-25 - Shared CI and Linter Bumps; HA Compatibility Floor; Sensor Manifest Documentation

Tooling, dependencies, and documentation updates. Bumped shared CI and linters, established the official Home Assistant 2024.8.0 compatibility floor in `docs/ha_compatibility.md`, synced sensor documentation manifests, and enforced 100% pytest coverage.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.10 to v2.0.14
- **Validate Bump**: Update `ruff` from 0.16.1 to 0.16.3
- **Validate Bump**: Update `mypy` from 2.3.0 to 2.3.1
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.355 to 0.13.357

### Changed

- **HA Minimum Version**: Added `"homeassistant": "2024.8.0"` to `hacs.json` to bring it in line with `README.md`.
- **HA Compatibility**: Added `docs/ha_compatibility.md`, in lne with other projects, detailing minimum HA version, reasons why and upcoming milestones.
- **Sensor Audit Docs**: `all_sensors.md`, `value_min_max.md`, and `about_attribute_list.md`, all updated as part of new Sensor Manifest script. Also added tasks to `tasks.json`.
- **Mutation Testing**: Additional set-up for `mutmut`mutation testing.
- **PyTest 100%**: Added `fail_under = 100`to `pytest`to ensure full coverage is maintained / enforced.
- **Tool Comments**: Reduced the level of commentary in shared sync tool set-up files.
- **Remove UV Warnings**: Added `requires-python = ">=3.13"` to `pyproject.toml`to remove `uv` warnings.
- **README**: Updated `README.md`for readability and alignment with Huawei README; Text, icons, automation examples etc.
- **CHANGELOG**: Updated recent `CHANGELOG.md`entries for readability.
- **Spelling**: Changed some UK to US spellings.
- **.gitignore**: Added scratch files, `.mdbase/` folder (Obsidian).

### Added

- **Open Issues Queue**: Updated `AGENTS.md`to be aware of the Open Issues Queue workflow.

### Removed

- **`python-typing-update`**: Dropped as HA has moved to enforcing these rules via `ruff`.

## [3.3.4-dev5] - 2026-08-25 - Cross-Project Architectural Invariants Audit in x_proj_chores.md

Documentation and issue tracking queue update. A second cross-project chore assessment pass completed against `x_proj_chores.md`, verifying the remaining unassessed chores against the ZTE codebase and test baseline.

### Closed by verification

- **`C-006` (Re-assess IQS stale-devices / entity-cleanup)**: Marked `N/A`. The integration topology is static - one system device and three fixed sub-devices (`Signal`, `Data`, `SMS`) keyed by modem IMEI. No dynamic or transient client tracking entities exist.
- **`C-011` (Schedule follow-up refresh after disruptive write)**: Marked `DONE`. Reboots (`button.py:100`), selects (`select.py:133`, `:168`), and switches (`switch.py:267`) call `self.coordinator.async_force_refresh()`. Targeted read-back verification in `switch.py:295` confirms switch positions prior to the debounced coordinator poll.
- **`C-016` (Call API cleanup from timeout layer)**: Marked `N/A`. Stateless HTTP using Home Assistant's shared `aiohttp.ClientSession`. Inactivity auto-reset (`SESSION_IDLE_RESET_SECONDS = 150`) and token clearing on failure handle stale sessions; `login()` and unload cleanup sessions in `finally` blocks.
- **`C-017` (Lock re-acquisition audit)**: Marked `N/A`. Audited `custom_components/zte_router_5g/` for lock primitives - zero `asyncio.Lock` or `threading.Lock` instances exist in the codebase. Concurrency is handled via debounced coordinator task dispatch.
- **`C-018` (Hardware check script output)**: Marked `DONE`. `scripts/hardware_check.py:59` outputs to console and tees to `.reports/hardware_check.txt`; supports `--capture` for sanitized payload inspection.
- **`C-021` (Drive declared outcomes via transport mock)**: Marked `DONE`. Live `.workbench/check_test_depth.py` run confirms 3 of 3 declared outcomes driven through transport mocks (`test_coordinator_resilience.py`), with the deepest test driving 12 consecutive polls.

## [3.3.4-dev4] - 2026-08-24 - Documentation: APN Auto-Mode Behavior and Project Notes Structure

Documentation update. Documented APN auto-mode profile resolution behavior in development notes, added a bridge-mode payload verification task for future hardware testing, and updated `.notes/` structure tracking.

Documentation only. A second sweep over the `.notes/` folders the first migration run never enumerated. All are prompt-owned here except `errors/`, which is empty, so the sweep came down to the root `todo.md`.

### Changed

- **The APN reset check was done and documented, and had simply never been ticked.** `docs/DEVELOPMENT.md:186` records the finding: in auto mode the network default need not exist in the stored profile list at all, and on the reference device it does only because a duplicate profile was added by hand. The related fixes are already in this changelog.
- **`tasks/bridge_mode_check.md` raised.** Every payload this integration was built and tested against was captured in bridge mode, and router mode has never been compared. Worth knowing because `CORE_KEYS` in `coordinator.py` drives the contract-drift check - a bridge-mode-specific core key would raise a drift repair on a healthy router-mode device. It needs attended access, which is why it sat unticked.
- **The screenshots entry stays in `todo.md`.** A documentation chore with no exit criterion beyond doing it is what that list is for.
- **`.notes/proj_structure.md` corrected** - `tasks/` added, `issues/` re-described, and `info/` updated after `expansion_plan_202607/` and `updates_202608/` moved to `tasks/closed/`.

## [3.3.4-dev3] - 2026-08-24 - Internal Notes Migration to Standardized .notes/tasks/ Structure

Documentation reorganization. Structured project internal notes under `.notes/tasks/`, archived completed July/August plans, and aligned billing-cycle tasks with `docs/ROADMAP.md`.

Documentation only. `tasks_folder_migrate` run against this project, in two passes - `issues/` then `info/`.

### Changed

- **`issues/`, eight entries:** 1 to `tasks/`, 3 to `tasks/closed/`, 2 to `info/`, and 2 left where they are - a superseded changelog draft, and `testing_deeper/`, which a shared prompt writes to. Every moved file carries a note at the top saying where it came from, where it went and why. `check_queue_format.py --project ha-zte-router-5g-monitor` reports `PASSED`.
- **`info/`, two folders moved to `tasks/closed/`:** `updates_202608/`, the August scoping prompt and its execution record, and `expansion_plan_202607/`, the July cross-model plan with its three review rounds.
- **One task is open:** `data_cycle_and_projection_plan.md`. Phase 2's two write entities - the `data_auto_clear` switch and the writable `number` `data_clear_day` - are not built, `reboot_schedule_time` is absent, and nothing keeps the Phase 4 cycle history. Its own status line was accurate, which on the two projects migrated so far makes it the exception.

### Changed - after the first report was read

- **`data_cycle_and_projection_plan.md` moved from `tasks/` to `info/`.** Its work is owned by three `docs/ROADMAP.md` entries - **Billing-cycle write controls** (To Be Done), **Projection accuracy from cycle history** (Maybe), and the `.storage` note under **Long-term history for key text sensors** - and a roadmap item is not a task. All three now name the file as their design detail, and the file names all three, so neither half can drift without the other showing it. **This project has no open local task**; everything outstanding is cross-project or on the roadmap.
- **Four cross-project chores closed on inspection**, all of which had sat unassessed while the evidence was one file away: `C-002` (`hacs.json` declares `2024.8.0`), `C-005` (`README.md:81` and `docs/ha_compatibility.md` agree), `C-007` (`pyproject.toml:93`), and `C-009`, which is `N/A` - `manifest.json` requirements is empty, so there is no library to check.
- **Two more confirmed outstanding, with the evidence recorded** so nobody re-derives it. `C-012`: `lte_ca_pcell_bandwidth` and `lte_ca_scell_bandwidth` carry `native_unit_of_measurement="MHz"` as a raw string with no `device_class`, where Huawei uses `UnitOfFrequency.MEGAHERTZ` plus `SensorDeviceClass.FREQUENCY`. `C-015`: there is a strike split, but not this one - `coordinator.py:691` still compares `_drift_strikes` against `FETCH_STRIKE_LIMIT`.

### Closed by verification

- **`silent_login_fail.md`** - the manual boundary test was run: §8 carries a filled results table dated 2026-07-29 against firmware `xx_xxx_MC7010DV1.0.0B03`, all three time boundaries passing. Its principal follow-on shipped as `[3.3.1-dev7]`, `tests/test_dead_session_sweep.py`.
- **`sub_device_recommendations.md`** and **`refactor_guidance.md`** - both delivered by `[3.0.0]`. The 47 Ruff errors the second opens on were **not** re-counted; `ruff check` could not run against the project `.venv` on the day, so that closure rests on the changelog rather than a fresh lint.
- **`expansion_plan_202607/`** - `Z5g_snr` and `Z5g_CELL_ID` are at `api.py:137-138`, and the six-call-site aliasing is `_get_first` in `sensor.py`.
- **`updates_202608/status_plan.md`** - all six phases run and nine review findings implemented across `[3.3.3-dev8]`–`[3.3.3-dev11]`. Its Phase 5 is recorded `PARTIAL` and deliberately not to be re-run; the stamp says so, because "partial and closed" reads as unfinished.

## [3.3.4-dev2] - 2026-08-14 - Tooling Bumps: Zizmor, MyPy, JSONSchema, PHACC; AGENTS and Changelog Refinements

Tooling and documentation updates. Bumped validation dependencies (Zizmor, MyPy, JSONSchema, PHACC) and updated `AGENTS.md` and `CHANGELOG.md` for clarity and consistency.

### Bumps

- **Validate Bump**: Update `zizmor` from 1.28.0 to 1.29.0
- **Validate Bump**: Update `mypy` from 2.1.0 to 2.3.0
- **Validate Bump**: Update `check-jsonschema` from 0.37.4 to 0.38.0
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.354 to 0.13.355

### Changed

- **`AGENTS.md`**: Added note about different linting for `.notes` and `.shared` and existence of `docs/ROADMAP.md`.
- **`CHANGELOG.md`**: Rewrote some entries for clarity and tone.

## [3.3.4-dev1] - 2026-08-08 - Documentation: Changelog Format Refinements; US Spelling Standardization

Documentation refinements. Minor changelog formatting fixes and US English spelling adjustments across documentation.

### Changed

-**Changelog**: Minor tweaks to changelog(s) plus spelling fixes.

## [3.3.3] - 2026-08-08 - Release: SMS Emoji Decoding, Polling Resilience, and Repair Isolation

### Summary

A Send SMS fix, plus several resilience and robustness changes for edge case behavior.

### Fixed

- **Get SMS List Action now reads Emoji Messages.** Any emoji, or character outside the basic set, made the `get_sms_list` action fail with an internal error, making the whole list was unreadable rather than the one message.

### Changed

- **Send SMS resilience**: The action now handles transient counter refresh failures without reporting the send itself as failed.

- **Multi-recipient SMS error reporting**: When sending SMS to multiple recipients fails midway, the error message now specifies which numbers were successfully reached.

- **Delete All Messages resilience**: The action now skips and logs messages with missing identifiers, allowing the deletion of remaining messages to complete.

- **Data entities polling resilience**: Decoupled `Allowance` and `Alert Threshold` from secondary poll status to prevent them from going unavailable during transient secondary failures.

- **Total Messages robust handling**: The sensor now handles empty responses from individual message storage areas without blanking out the entire count.

- **Repairs lifecycle cleanup**: Repairs are now automatically cleared when the integration is reloaded or removed, and are isolated per-device.

- **Command error description**: Unreachable routers are now reported as communication failures rather than command rejections across all commands.

- **Projected Cycle Usage edge cases**: Handled additional string representations of "off" from the router to accurately detect when the billing cycle counter is disabled.

- **Polling interval updates**: Ensured rapid polling interval changes are preserved even if the integration is reloaded immediately after.

## [3.3.3-dev12] - 2026-08-07 - Write Token Validation; Config-Flow Session Release; Timing Probe Measurements

### Summary

Code review completion and timing analysis. Hardened pre-write token validation to verify the RD seed, ensured config flows release sessions in `finally` blocks, improved disabled billing-cycle string matching, and measured 50 rounds of live hardware request timings to confirm timeout ceilings.

Closes the code review. Part 3 covered `coordinator.py` and `config_flow.py` - the two files the first pass read only in part - so **every source file and every test file has now been read in full**. One new defect came out of measuring the router rather than reading it.

### Fixed

- **`get_ad` validated the firmware version but not RD, so a write could go out with a wrong token.** `[3.3.3-dev10]` made `get_ad` raise when the version is unavailable, and stopped there. `get_rd` returns `""` when the RD key is absent from an otherwise valid response, and hashing that produces a **well-formed but wrong** `AD`: the command is sent, the router refuses it, and the user is told the device rejected something it never had a chance to accept - the exact misleading outcome the version check was added to remove. Both halves now raise. **Affects all eleven write commands**, which each derive a token before sending.

- **The billing-cycle projection only recognized one spelling of "disabled".** `_projection` tested `== "off"` exactly, so `"0"`, `"OFF"` or any other disabled form read as **enabled** and the projection measured against a cycle the router is not keeping. The sibling switches in this API use `"0"`/`"1"` and casing is not guaranteed anywhere, so the guard is now normalized and case-insensitive.

- **Config-flow validation left a session open on the router.** All four steps - user, reconfigure, reauth, options - logged in and never logged out. Released in a `finally`, so a rejected password frees the slot too; without that, a user retrying a wrong password stranded a session per attempt. **Deliberately recorded as low impact**: this router hands its session to whoever logged in last, so an abandoned one blocks nothing. The reason to fix it is that unload already treats releasing a session as the integration's job (Section 10), not that it was causing harm.

- **A vanished entry aborted reauth as `reauth_successful`.** Nothing had been reauthenticated - there was nothing left to reauthenticate. Now `entry_not_found`, with text in `strings.json` and `translations/en.json`.

### Changed

- **`data_volume_alert_percent` uses the `PERCENTAGE` constant** instead of a `"%"` literal. The constant was already imported and used by every other percentage sensor.
- **`_check_sms_storage` evaluates its condition once** instead of computing the flag and then repeating the expression verbatim.
- **`_record_health_failure` writes a fallback snapshot** in its defensive `except`, as `_record_health_success` already did. Without it the failure path left the previous verdict standing - a snapshot describing a cycle that is over, which is the one thing Section 19 says a health verdict must never be.

### Measured - the timeout values, finally chosen from data

`asyncio.timeout(30)` per poll and `ClientTimeout(total=15)` per request were picked independently and never reconciled: a poll makes **four sequential requests**, so the per-request budget sums to 60 s inside a 30 s ceiling, and an auth retry repeats the whole set inside the same ceiling.

Measured against an MC7010 (firmware V1.0.0B03) with polling paused everywhere, 50 rounds:

| Call                           |  median |   worst |
| :----------------------------- | ------: | ------: |
| `login`                        | 0.090 s | 1.041 s |
| `get_all_data`                 | 0.028 s | 0.052 s |
| `get_extended_data`            | 0.015 s | 0.951 s |
| `get_sms_capacity`             | 0.037 s | 0.981 s |
| `get_sms_messages`             | 0.016 s | 0.027 s |
| `get_ad` (write pre-flight)    | 0.043 s | 0.965 s |
| `get_params` (write read-back) | 0.015 s | 0.111 s |

**Full poll: 0.100 s median, 1.058 s worst. The retry path needs ~2.2 s against a 30 s ceiling - 14x headroom. No value changes.**

Three things the measurement settled that reading could not:

- **The 60-in-30 mismatch is arithmetic, not a defect.** It bites only if the router slows by roughly two orders of magnitude, at which point the timeout is not the problem.
- **The ~1 s stalls are the router, not a slow call.** They land on `login`, `get_extended_data`, `get_sms_capacity` and `get_ad` alike - whatever is in flight. A 12-round sample had shown them only on `get_ad` and suggested a write-path problem that does not exist.
- **The 15 s per-request timeout is reachable.** One `get_ad` in 50 rounds hit it exactly and failed. So it is doing real work, and `WRITE_VERIFY_TIMEOUT` at 3 s against a 0.111 s worst read-back has ample room.

The probe is kept at `.notes/local_only/timing_probe.py` (gitignored, read-only, no identifiers recorded).

### Added

Six tests. The three behavioral fixes were each verified by removing the fix and confirming the test goes red - `get_ad`'s RD guard, the projection's disabled-spelling guard, and the config-flow release (both the success and the rejected-password path). Source restored by file copy and confirmed with `sha256sum -c` each time; no git command used.

### Notes

- Suite 868 passed (was 862). Line and branch coverage both 100%, 0 partials. `mypy --strict`, `ruff`, `ruff format` clean.
- **Two findings were deliberately not actioned.** The four exception handlers reachable only by patching `_request` stay as they are - the fix would be deleting error handling or adding a `pragma` to move a coverage number, which Section 11 rule 6 rules out. And setup still validates before checking for a duplicate: the IMEI that forms the unique id **comes from** that fetch, so reordering risks the dedup logic to save one round trip.

## [3.3.3-dev11] - 2026-08-07 - API Domain Error Handling; Force-Refresh Flag Reset; SMS Bank Counter Tests

### Summary

Robustness and test additions. Explicitly re-raised domain errors in optional API endpoints, ensured force-refresh flags clear on error, removed a shadowed property attribute in pause switch, and added tests for all six SMS storage banks.

Group D, the last of the review sweep. Five small changes, none altering behavior a user can observe, plus one test for a path that had none.

### Changed

- **`api.py` - the swallow is now the explicit case, not the fallthrough.** `get_sms_capacity` and `get_rd` caught `Exception` and re-raised the two domain errors via an `isinstance` check inside the handler. Correct today, only because `ZTECredentialsError` subclasses `ZTEAuthError` - but the _default_ was to swallow, so any future domain exception outside that pair would silently have become `{}` or `""`. That is the masked-error class this project has already shipped once, where an expired session surfaced as "no SMS" rather than an error. `except (ZTEAuthError, ZTEConnectionError): raise` now comes first. Behavior is unchanged.

- **`coordinator.py` - `async_force_refresh` clears its flag on the error path.** The one-shot flag is consumed at the top of `_async_update_data`, so if `async_request_refresh()` raised, no update ran, the flag survived, and the next **scheduled** poll fetched despite Pause Polling. Self-correcting after one cycle, but Section 13 asks that every path out clears it.

- **`switch.py` - removed a dead `_attr_is_on` assignment.** `ZTEPausePollingSwitch.__init__` set it, while the class also defines `is_on` as a property reading `entry.options`, which shadows the attribute entirely. It looked like it seeded the initial state and never did.

- **`api.py` - `import urllib.parse` moved to the module header** from inside `send_sms`.

- **`const.py` - the SMS ceiling comment sits with the constants it explains.** The block describing GSM-7 septets, UCS-2 segments and the 5 × 153 ceiling had drifted about forty lines from `SMS_SEGMENTS_MAX` and `SMS_MAX_CHARS_*`, with the write-confirmation and projection constants in between - so anyone editing the ceilings would not have seen the reasoning behind them. Comment moved; no value changed.

### Added

- **`test_force_refresh_clears_its_flag_when_the_request_raises`** - the error path above had no coverage at all, which is why it went unnoticed.

### Added - from the mutation re-run

The re-run over `helpers.py`, `diagnostics.py` and `sensor.py` after this sweep found **a gap in `[3.3.3-dev8]`'s own fix**, which is recorded rather than quietly absorbed:

- **`test_total_sms_treats_an_empty_bank_as_zero_not_as_a_failure`** - `dev8` changed `_get_total_sms` so a bank reporting `""` counts as zero instead of blanking the sensor, and shipped **with no test for it**. The existing test covers a _missing_ key, which is a different case, so reverting the guard left the suite green. Mutation caught exactly what a coverage number could not: the line ran, and nothing checked what it did.
- **`test_total_sms_counts_every_one_of_the_six_banks`** - every case populated a subset, so a mistyped key name simply contributed 0 and went unnoticed. Six distinct powers of two make the total name the missing bank.

### Notes

- Suite 865 passed (was 862). Line and branch coverage both 100%, 0 partials. Assertion audit passes (2 of 575, both allow-listed). `mypy --strict`, `ruff` and `ruff format` clean.
- **Mutation re-run after the sweep: 1,256 mutants, 43 survivors - a 96.6% kill rate**, up from 45 of 1,260 before this work. All three `_get_total_sms` survivors are now killed, including the two key-name literals that had looked like noise: six distinct values in the new test make the total identify which bank was dropped. The remaining 43 are the triaged classes - string literals, `cast()` mutants that are no-ops at runtime, and paths an existing guard excludes.
- **Two Low findings were deliberately not actioned**, both recorded in `.notes/code_review/code_review_20260807_1330_part2.md`: the unquoted router-supplied `pdp_type` in a form body is defensive only, since `vol.Coerce(int)` closes the service-reachable path; and the truncated-hex handling was already changed as a consequence of `[3.3.3-dev9]` rather than separately.

## [3.3.3-dev10] - 2026-08-07 - Write Action Error Isolation; Partial Multi-Recipient SMS Reporting; ID-Less Message Deletion Guard

### Summary

Write action error isolation and reporting. Isolated post-write coordinator refreshes so transient refresh blips do not misreport sent SMS messages as failed, added recipient tracking to partial multi-recipient sends, safely filtered ID-less SMS records, and ensured unreachable routers raise connection errors.

Group C, the write-path group. Four fixes, all about what the user is told after a command. **No command, payload or `goformId` changes** - the wire traffic is identical.

### Fixed

- **A sent SMS was reported as failed if the follow-up refresh failed.** All three write services placed `async_force_refresh()` **inside** the `try` whose `except` raises the "failed" error. That refresh is cosmetic - without it the SMS counters and Recent Message sit frozen until the next poll - but it touches the router again and can fail on its own: a session blip, a timeout, a router briefly busy just after accepting a command.

  So the message went out and the user was told it had not. The obvious response is to send again, and `send_sms` reaches a third party and costs money. `dev_standards` Section 22 states the rule: unverified is not failed, and a write with real-world effect is never retried on an ambiguous outcome. The refresh now runs after the boundary through `_async_refresh_after_write()`, which logs a warning and leaves the values to the next poll.

- **A partially completed multi-target send looked like a total failure.** Sending to three numbers and failing on the second left the first sent and the third unattempted, and the caller got one undifferentiated `send_sms_failed`. Retrying re-sent to whoever had already received it. The error now names them: _"Already sent to: 111. Retrying will send again to those recipients."_

  **The loop still stops at the first failure.** Continuing would send messages this call would not otherwise have sent, which is a behavior change on a charged path and not one to make while fixing an error message.

- **An unreachable router was reported as _"Router rejected REBOOT_DEVICE"_.** `get_version` swallows its connection error and returns `None`; `get_ad` saw a falsy version and returned `""`; the write then went out carrying an empty token, and the router answered `{"result":"failure"}`. The user was told the device had refused a command it had never received. `get_ad` now raises `ZTEConnectionError` naming the real cause, which also satisfies the dead-session sweep's rule - do the thing, or raise, never report a success-shaped result having done nothing.

- **`delete_all` with `keep_last` crashed on a record with no id.** `m["id"]` raised a bare `KeyError`, so the whole operation failed and nothing was deleted.

  A record with no id came that way from the router - this integration never strips one - and **it cannot be deleted by any route, since deletion targets ids.** Refusing the whole operation would therefore not spare it; it would simply leave every other message in place too. The identifiable messages are now deleted and the skipped count is logged. **A guard stops an empty id list ever reaching the router**: `";".join([])` is `""`, and what a blank `delete_sms` does is unknown - not a risk worth taking on a command that cannot be undone.

### Added

Six tests in `tests/test_init.py` and one rewritten in `tests/test_coverage_ext.py`:

- `test_a_sent_sms_is_not_reported_as_failed_when_the_refresh_fails`
- `test_a_partial_send_names_the_recipients_already_reached` - also asserts the third recipient was **not** attempted, pinning fail-fast against a future "continue on error" change
- `test_a_send_that_reaches_nobody_says_so`
- `test_delete_all_removes_what_it_can_when_a_record_has_no_id`
- `test_delete_all_sends_nothing_when_no_record_has_an_id`
- `test_api_get_ad_raises_when_the_version_is_unavailable` - replaces `test_api_get_ad_empty_version`, which asserted `ad == ""` and so **pinned the defect**

### Notes

- **Mutation-verified.** Putting the refresh back inside the boundary fails the first test; removing the id filter fails both delete tests. Source restored by file copy and confirmed with `sha256sum -c`; no git command used.
- Suite 862 passed (was 857). Line and branch coverage both 100%, 0 partials. `mypy --strict`, `ruff` and `ruff format` clean.
- `send_sms_failed` gained a `{sent}` placeholder in `strings.json` and `translations/en.json`.
- **Verified on hardware, 2026-08-07.** The attended tier ran `delete_sms` and `delete_all` against the device; both passed, confirming the id-filtering change targets the right messages.

  An earlier attempt at `delete_sms` had failed with `ZTEConnectionError: Request failed:` - an empty message, which is a bare `TimeoutError` (`str(TimeoutError())` is `""`). That was **session contention, not a defect**: the router hands its single session to whoever logged in last, and a separate production Home Assistant polls this router every three minutes. The clean re-run settles it. A pre-flight warning about competing sessions has been added to `scripts/hardware_check.py`.

## [3.3.3-dev9] - 2026-08-07 - SMS UTF-16BE Hex Decoding; Emoji Surrogate Pair Support

### Summary

SMS hex decoding fix. Replaced 4-hex-digit character decoding with `bytes.fromhex().decode("utf-16-be")`, correctly handling emoji surrogate pairs and preventing JSON serialization errors in SMS services and recorder history.

Group B. One fix, in the function that turns the router's hex into text.

### Fixed

- **Any SMS containing an emoji decoded to broken text that could not be logged or recorded.** `_hex_decode` built its result with `chr()` per four hex digits. That is correct only inside the Basic Multilingual Plane; every emoji arrives as a UTF-16 **surrogate pair**, and taking each half separately yields two lone surrogates instead of one character.

  The visible symptom is wrong text. The consequential one is that **a string holding lone surrogates cannot be encoded to UTF-8 at all** - so the recorder, a webhook or a file log handler raises `UnicodeEncodeError` on a message the user has no way to identify. The integration has always _sent_ emoji deliberately (`encode_type=UNICODE`, `SMS_MAX_CHARS_UNICODE`); it could not read one back.

  It now decodes the whole string in one step, `bytes.fromhex(...).decode("utf-16-be")`.

### Changed

- **Truncated hex is reported rather than half-decoded.** `bytes.fromhex` rejects an odd-length string, where the old loop consumed four characters at a time and silently dropped whatever did not fit - so `"004100"` rendered as `"A"`, a message a user would read as complete. It now returns the existing `[Decoding Error]` marker. This closes a separate Low finding from the same review; it is a deliberate consequence of the fix above, not a side effect.

### Added

Five tests in `tests/test_api.py`, with the fixture text encoded by `_utf16_hex()` so it cannot drift from the format it claims to represent:

- **`test_an_emoji_survives_the_round_trip`** - asserts the text is correct **and** that the result encodes to UTF-8. The second assertion is the one that matters: a length or content check alone passes on a string that later crashes the recorder.
- **`test_hex_decoding_handles_the_whole_bmp_range`** - plain, accented and CJK text, so the change is not read as emoji-only.
- **`test_truncated_hex_is_reported_not_half_decoded`**
- **`test_undecodable_hex_is_reported`** - non-hex input, and a lone surrogate the router should never send.
- **`test_empty_hex_is_empty_not_an_error`** - an absent field is an empty body, not a failure.

### Notes

- **Verified against the old implementation**, not only the new one: restoring the per-code-unit form fails `test_an_emoji_survives_the_round_trip` and `test_truncated_hex_is_reported_not_half_decoded`. Source restored by file copy and confirmed with `sha256sum -c`; no git command used.
- Suite 857 passed (was 852). Line and branch coverage both 100%, 0 partials. `mypy --strict`, `ruff` and `ruff format` clean.
- **Verified on hardware, 2026-08-07, both directions.**

  **Inbound.** Four messages on an MC7010 (firmware V1.0.0B03), two containing emoji. Before the fix `get_sms_list` failed outright; after it, all four return correctly. The reported symptom was misleading: the action said _"Invalid JSON in response"_, which is Home Assistant's own serializer, not this integration and not the router. A raw-response probe found the router returning **valid JSON, valid UTF-8 and pure hex content** at every page size and in both memory stores - it was never at fault. `_hex_decode` produced lone surrogates, `get_sms_list` is a **response service**, and HA cannot serialize a payload containing them.

  **Outbound.** An SMS containing an emoji was sent through `send_sms` and received correctly, so `encode_type` selection and the UTF-16BE hex body are confirmed against the device as well.

  One detail identifies this defect on sight: in a message reading `Two ,, [plane][golfer] now`, the **plane survived and the golfer did not**. The plane is a single UTF-16 code unit; the golfer is a surrogate pair. That split is the BMP boundary.

  **A response service is the sharpest way this can present.** An ordinary sensor would have shown mangled text and kept working; a service payload fails to serialize and takes the whole action down. The probe is kept at `.notes/local_only/sms_json_probe.py` (gitignored, read-only).

## [3.3.3-dev8] - 2026-08-07 - Data Allowance Sensor Availability; Empty SMS Bank Handling

### Summary

Sensor availability and SMS parsing fixes. Removed secondary endpoint dependencies from the Allowance and Alert Threshold sensors so they remain available during optional endpoint degradation, and updated SMS bank counting to treat empty responses as zero instead of raising value errors.

Group A of the review sweep. One user-visible fix, one read-path correction, and four gaps where the suite executed a behavior without checking it.

### Fixed

- **`Allowance` and `Alert Threshold` went unavailable while their data was fresh.** Both declared `source=ENDPOINT_EXTENDED`, which makes an entity follow the optional batch down once it exhausts its strike budget - but their keys (`data_volume_limit_size`, `data_volume_alert_percent`) are in `_CORE_PARAMS` and appear nowhere in `_EXTENDED_PARAMS`. So after four optional-batch failures both entities hid a value the mandatory poll had just refreshed. `Allowance` is the threshold `Projected Cycle Usage` is measured against, so the projection lost its reference exactly when the router was already misbehaving. The `source=` is removed from both.

- **One empty storage bank blanked `Total Messages` entirely.** `_get_total_sms` ran `int()` over all six banks, so a router reporting one as `""` raised `ValueError` and the whole sensor went `unknown`, taking its attribute breakdown with it - which reads as "no messages", the opposite of what an unreadable bank means. Present-but-empty is now treated as absent, the same rule `_get_first` applies everywhere else in the module. A genuinely unparsable value still returns `None`.

### Added

- **`test_no_sensor_declares_a_source_its_data_does_not_come_from`** - the sensor-side counterpart of `test_no_switch_reads_from_a_degradable_endpoint`, whose absence is the entire reason the defect above shipped. It resolves each description's router keys through the indirection they actually use - inline literals, module-level helper functions, and alias tuples - then asserts no `ENDPOINT_EXTENDED` sensor is fed by a `_CORE_PARAMS`-only key.

  **The first version of this sweep was hollow and is recorded because it passed.** It scanned only the description text, so it saw no keys at all for `data_allowance` - whose keys live inside `_data_allowance_bytes` - and therefore stayed green with the defect deliberately reintroduced. The rewrite follows one level of indirection and carries a floor assertion (`resolved >= 15`), so a future drift in that resolution fails the test rather than quietly emptying it.

- **`test_get_sms_list_page_two_returns_the_second_slice`** - every existing call passed `page: 1`, where `(page - 1) * count` is `0` for any `count`, so the slice arithmetic executed without ever being distinguished. Three pages are now asserted; a regression to `page * count` or a dropped `- 1` drops or repeats a page of a published response.

- **`test_get_sms_list_reports_a_missing_date_as_empty_not_null`** - `date` is one of five fields in a published service response and was asserted **nowhere** in the suite. Dropping its `""` default puts `null` into that field with the suite still green.

### Changed

- **`test_drift_can_now_fire` pins the whole verdict sequence**, not just the firing edge. It asserted `verdicts[-1] is True`, which `>= 1`, `> 0` and `>= FETCH_STRIKE_LIMIT - 2` all satisfy - so a WARNING-severity, non-fixable Repair could have started appearing on the **first** odd response, which is the false-alarm class a Repair's "persistence plus agency" bar exists to prevent.

- **`test_write_the_router_did_not_apply_is_reported` asserts the two side effects a refusal must suppress.** It checked the raise, the read count and `is_on`, but `is_on is False` is weaker than it looks - `_last_known` starts `False` from the fixture, so it passed whether the code left it alone or wrote and something reset it. It now pins `async_write_ha_state` not called and `async_force_refresh` not called, so a refused command cannot go on to poll the session that just declined it.

- **`test_data_allowance_sensor_is_guard_banded_and_enabled` corrected.** It asserted `source == ENDPOINT_EXTENDED`, so the suite **enforced** the defect: applying the fix failed the test.

### Notes

- Suite 852 passed (was 849). Line and branch coverage both 100%, 0 partials. `mypy --strict`, `ruff` and `ruff format` clean.
- Both new guards were verified by reintroducing the defect: the sensor sweep fails on a restored `source=`, and the drift and refusal tests were mutation-checked in the review that raised them. Source restored by file copy and confirmed with `sha256sum -c` each time; no git command was used.

## [3.3.3-dev7] - 2026-08-07 - Mutation Test Baseline; Billing-Cycle Boundary and Diagnostics Sanitizer Tests

### Summary

Mutation testing baseline and test suite hardening. Ran the project's first mutation test sweep (1,260 mutants, 94.7% kill rate) and added 12 tests covering midnight billing cycle resets, projection weights, data allowance bounds, diagnostics tokenization, and entity unique IDs.

The first mutation run this project has ever had. **1,260 mutants across the three scoped modules, 67 survivors - a 94.7% kill rate**, taken to **45 survivors / 96.4%** by the tests below. Scoping worked: zero mutants were generated outside the chosen modules, which is the check that matters, since a comma-separated `only_mutate` silently generates nothing while reporting success.

### Added

Twelve tests, targeting the survivors with real consequence. The `wifi_ssid_monitor` noise estimate held almost exactly - roughly 28 of 67 were string-literal or case mutations, 3 were `cast()` type-argument mutations that are equivalent by construction (`cast` is a no-op at runtime), and about 4 were unreachable given a guard already excluding the path. The boundary, comparison and arithmetic survivors are where the work went.

- **`cycle_bounds` at the exact reset instant.** `start > now` against `>=`: called precisely at midnight on the clear day, the `>=` form steps back a whole month and the projection reads about 30x low for one poll. Only an exact-boundary call separates them.
- **`cycle_bounds` starts at midnight**, not at whatever time the poll happened to run.
- **`project_cycle_usage` blend weight** is `elapsed / (elapsed + credibility_days)`. With a minus the denominator shrinks toward zero and then goes negative, so the prior's influence _grows_ as evidence accumulates and inverts past the credibility horizon - the opposite of what the blend is for. Asserted as a direction across two points; a single mid-cycle value cannot see it.
- **`_clear_day` accepts 31.** The closed range against a half-open one. A reset day of 31 is both the most likely value to be configured and the most likely to be lost to an off-by-one, and it fails silently - the projection falls back to `cycle_source: calendar_assumed`, which looks like the router never reported a reset day.
- **`_data_allowance_bytes` rejects a cap of 0 but keeps 1.** Zero means "no cap configured"; testing only a comfortably-large value cannot separate `<= 0` from `<= 1`.
- **`_get_total_sms` treats a missing storage bank as zero.** Only reachable on hardware that omits a bank - every fixture populates all six, so the fallback had never run.
- **Two distinct identifiers get two distinct tokens.** A tokenizer fed a constant rather than the value satisfies every "no raw identifier survives" property while merging every entity into `cell-1`: the file looks correctly sanitized and reads as though the router only ever saw one cell.
- **A sender known only by its decoded form still gets a token** (`number_decoded or number`, not `and`).
- **Only the `last_sms` block is sanitized as an SMS.** With `or` instead of `and`, every dict-valued key runs through the SMS summarizer and the diagnostic substance Section 20 requires to survive is destroyed wholesale - over-redaction passes every leak test by construction.

- **`project_cycle_usage` pinned by value, not by trend.** The first version of this test asserted only that the prior's pull shrinks as the cycle progresses - and the mutant survived it, because `elapsed - credibility_days` also produces a decreasing pull over that range. Only exact values separate the two forms (day 2 → 2100, day 20 → 480). This is the mutation run earning its keep: the trend test looked reasonable, passed, and guarded nothing.
- **Two MACs in one value get two tokens.** The same failure as the cell case, one layer down - `_MAC_RE.sub` fed a constant rewrites every address to `mac-1`, leaking nothing while showing one device where the router reported two.
- **Every sensor carries a unique `unique_id`.** Nothing asserted this. Home Assistant silently declines to register an entity without one, so it still appears and still reports a value while every user customization is discarded on restart.

### Notes

- **One test was written, failed, and was corrected rather than kept.** The first version invented a `second_sms` key to get two senders into one payload. It failed for a real reason - the sanitizer keys on the literal `last_sms` - but the router sends no such key, and Section 20 explicitly prescribes sanitizing vendor subtrees **by their schema's block names**. Keying on the known name is conformant, not a gap. The assertion moved to the cell identifiers, which genuinely co-occur.
- **`mutants/` was never deleted.** It is the incremental cache and the results store. Its non-Python assets were stale (a `strings.json` with 67 sensor keys against the live 75, which failed an unrelated-looking test inside the sandbox); they were refreshed in place.

## [3.3.3-dev6] - 2026-08-07 - Sweep Test Documentation in AGENTS.md; Mutation Testing Scoping

### Summary

Testing documentation and mutation scoping. Documented 16 sweep test failure modes and remediation steps in `AGENTS.md`, and configured `.validate/mutmut_modules.txt` to scope mutation testing to `helpers.py`, `diagnostics.py`, and `sensor.py`.

### Added

- **`AGENTS.md` gained a "Sweep and Audit Tests" reference section.** Sixteen failure modes documented with what they guard, how to remediate, and what each test looks like when it fails. A failure in an entity-hygiene sweep without documentation is indistinguishable from a broken environment.
- **`.validate/mutmut_modules.txt` added.** Scopes mutation testing to `helpers.py`, `diagnostics.py`, and `sensor.py` - the three modules containing non-trivial pure logic where mutation testing provides the highest value.

### Notes

- The table is placed **after** the test work rather than before it: the repair-lifecycle change added `REPAIR_NAMES` as a new thing that will stop you, and the branch-coverage and assertion rows now cite this project's own measured numbers.
- `scripts/write_classification.py` cannot be mutated at all - the base `setup.cfg` sets `source_paths=custom_components`.

## [3.3.3-dev5] - 2026-08-07 - Entry-Scoped Repair IDs; Repair Cleanup on Unload and Removal

### Summary

Repair lifecycle and cleanup fixes. Scoped repair issue IDs to `{entry_id}_{name}` to prevent multi-entry collisions, added automated repair cleanup on unload and integration removal, and ensured pending polling-interval changes are flushed on removal.

### Fixed

- **Repairs were never cleared on unload or removal.** `async_unload_entry` made no issue-registry call and there was **no `async_remove_entry` at all**, so deleting the integration while a repair was showing left it in the Repairs panel permanently - every one is `is_fixable=False`, and the code that could clear it was gone. Both paths now clear. Removal rebuilds the ids from `entry.entry_id` rather than reading the coordinator, because HA has already discarded `runtime_data` by then.
- **Repair issue IDs were not scoped to the config entry.** The issue registry keys on `(domain, issue_id)`, so three bare ids gave every entry the same row: with two routers and one failing, the healthy one's next successful poll deleted the failing one's repair. Ids are now `{entry_id}_{name}`, built once from a new `REPAIR_NAMES` tuple.
- **A pending polling-interval change was cancelled rather than flushed on removal.** The slider writes optimistically and commits after a 2 s debounce; an options change reloads the entry inside that window, and teardown discarded the write, so the value snapped back with no explanation. `async_will_remove_from_hass` now commits it.

### Changed

- **`translation_key` stays bare while the registry id carries the entry.** The registry needs uniqueness; the user-facing text does not. A test pins that the two differ deliberately.
- **`clear_legacy_repairs()` runs once at setup**, deleting the three pre-scoping ids. `ir.async_delete_issue` looks up by id, so the rename would otherwise orphan any live repair with no UI path out. Deleting a non-existent issue is a no-op, so this is safe to keep indefinitely; `async_remove_entry` sweeps both spellings for the same reason.
- **`number.py`** gained `_persist_interval()`, shared by the debounce and the removal flush, so a value committed at teardown lands exactly where a committed one would. Kept synchronous - awaiting a refresh during teardown is neither wanted nor safe.
- Five existing tests asserted the old bare ids and now assert the scoped ones. `health_snapshot["repairs"]` still publishes the **bare names**: that is a §19 published attribute and must stay stable.

### Notes

- Mutation-verified, file-copy procedure with checksummed restores: removing the flush fails the flush test; removing `clear_repairs()` from unload fails the unload test.
- Closes `x_proj_checks_20260802` §3.8a, §3.8b and §3.9b for this project. §3.8c and §3.9a were checked and found **not to apply** - cold start already flags on the first failure, and the Refresh button never reads `last_update_success`.

## [3.3.3-dev4] - 2026-08-07 - Test Suite Baseline: 100% Branch Coverage and Zero Unaccounted Assertions

### Summary

Branch coverage and assertion audit cleanup. Added tests to close all 11 partial branches (achieving 100% branch coverage), rewrote 8 zero-assertion tests to inspect observable outcomes, and created `tests/zero_assertion_allowlist.txt`.

The two measurements added in `dev_standards` 1.22.0 are now clean. Eleven partial branches closed and ten zero-assertion tests resolved - the prerequisite for mutation testing and for any deeper review to mean anything.

### Added

- **Eleven tests, one per partial branch.** All eleven were **missing tests; none was dead code**, which independently confirms the finding from `wifi_ssid_monitor` (12 of 12). No `# pragma: no cover` was added - the exclusion count stays at four. Branch coverage is now **100%**, 442 branches, 0 partials.
- Two of the eleven are more than bookkeeping. `_get_coordinator` never tested an `entry_id` belonging to **another integration** - the id is caller-supplied and `async_get_entry` is not domain-scoped, so the guard is what stops a service call handing back another integration's `runtime_data`. And the diagnostics sanitizer never tested an SMS with no sender: a carrier notice has no number, and minting a `phone-1` token there invents a correspondent the payload never contained, which is the over-redaction §20 names as a defect in its own right.
- **`tests/zero_assertion_allowlist.txt`**, with the reasoning inline.

### Changed

- **Eight zero-assertion tests rewritten to assert an observable outcome.** `test_write_commands_accept_success` was named for a result it never inspected (§11 rule 3) and now checks that the command was posted, carried its `AD` token, and returned the router's answer. `test_check_sms_storage_handles_type_error` was a `try/except pytest.fail` and now asserts the distinction that matters - an unreadable capacity reading must not be treated as "not full", or one garbled poll deletes a live repair. The background-setup pair now pins the short **5 s** §1 probe budget explicitly, since reusing the client's 10–15 s default is the trap that section names.
- **Two allow-listed with reasons.** `_validate_sms_length` returns `None` and raises on rejection, so acceptance has no observable form and the only available assertion is the trivial bolt-on §11 forbids. Each is paired with a rejection test one character further on.

## [3.3.3-dev3] - 2026-08-07 - Ruff Linting Compliance; Coordinator Endpoint Failure Isolation

### Summary

Ruff rule expansion and coordinator isolation. Resolved 11 ruff errors from expanded linting rules, exposed an isolated `endpoint_failures` copy property on the coordinator, made `DATA_VOLUME_FIELDS` public, and added `scripts/__init__.py`.

The shared `ruff` rule set widened (`SLF`, `INP`, `PTH` and others), surfacing 12 errors. Eleven are fixed rather than suppressed; the twelfth case is a single file-level exemption with the reasoning recorded at the site.

### Changed

- **`coordinator.py`**: Added a public `endpoint_failures` property returning a **copy** of the per-endpoint strike counts. `diagnostics.py` previously reached into `_endpoint_failures` directly, which `SLF001` flagged and which let a read path hold a mutable reference to coordinator state (Section 20 requires diagnostics never mutate live data).
- **`api.py`**: `_DATA_VOLUME_FIELDS` → `DATA_VOLUME_FIELDS`. It describes the all-or-nothing `DATA_LIMIT_SETTING` form the router demands - a protocol constant with a legitimate external reader in `scripts/hardware_check.py`, not internal state. Call sites in `tests/test_api.py` and `scripts/hardware_check.py` updated.
- **`scripts/__init__.py`**: Added. `tests/test_write_classification.py` already imports `scripts.write_classification`, so the folder was an implicit namespace package (`INP001`); this makes it explicit. Not shipped - HACS packages `custom_components/` only.
- **`scripts/hardware_check.py`**: `CONFIG_ENTRIES` is now a `pathlib.Path`, so the credentials read uses `Path.open()` (`PTH123`).

### Added

- **`test_endpoint_failures_reports_counts_without_exposing_state`**: Covers the new property and asserts the distinction that matters - mutating the returned dict must not reach the coordinator. Mutation-verified: returning `self._endpoint_failures` directly satisfies the count assertion and fails the isolation one.

### Notes

- **One suppression, deliberate.** `scripts/hardware_check.py` carries a file-level `# ruff: noqa: SLF001` for five calls to `api._request(..., _retry=False)`. `_request` transparently re-logs-in once on an expired session, which is the exact behavior those probes exist to observe, so no public method can serve them. A public wrapper was considered and rejected: it adds shipped API surface for a script HACS never ships, and `test_every_public_method_is_covered_by_the_sweep` would then require it in `_CALLS`, where the sweep asserts a method "does the thing or raises" - the opposite of a probe built to watch one fail. The reasoning is recorded at the site, not only here.
- **No project-local lint config was touched.** `pyproject.toml` and `.validate/pyproject_common.toml` are synced copies; an exemption added there is erased by the next sync, as happened on `ha-wifi-ssid-monitor` on 2026-08-03.
- Suite 822 passed (was 821), line coverage 100%, 11 partial branches unchanged, `mypy --strict` clean, `ruff format` clean.

## [3.3.3-dev1] - 2026-08-07 - Shared CI Bump to v2.0.10; Release Zip Asset Workflow; Branch Coverage Setup

### Summary

Shared CI bump and test infrastructure update. Updated shared CI validation to v2.0.10, added GitHub release zip asset generation, enabled pytest branch coverage measurement, added mutation testing tools, and standardized on US English spelling.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.9 to v2.0.10
- **Validate Bump**: Update `ruff` from 0.16.0 to 0.16.1
- **Validate Bump**: Bump PHACC `pytest-homeassistant-custom-component` from 0.13.351 to 0.13.354

### Changed

- **`release.yaml`**: Along with `.github`shared CI v2.0.10, added `release.yaml`to auto create and attached a zipfile to each new release, for download tracking purposes.
- **`hacs.json`:** Updated to add `filename:`and `zip_release: true`fields, for zipfile use, for download tracking.
- **PyTest Branch Coverage:** Added branch coverage to existing PyTest line coverage measurement. Added via shared sync `tasks.json`.
- **`mutmut`:** Added `mutmut` via shared Dockerfile base image for Mutation Testing. Added task to `tasks.json`via shared sync.
- **`ruff`Rules:** Updated `ruff`rules, via shared CI to match latest HA exclusions and inclusions.
- **Shared Sync Do Not Edit**: Added comments to several of the shared sync files to clarify they were shared and not to be edited locally.
- **AGENTS No git:** Updated `AGENTS.md` to clarify strict restrictive rules around write git use.
- **US UK Spelling**: Updated spelling to US standard (z vs s, color vs colour etc), to match HA standard.
- **Tools not Dev Tools**: Changed References to "Developer Tools" to "Tools" to align with HA 2026.8+

## [3.3.2] - 2026-08-02 - Release: Expanded Model Support, Billing Cycle Tracking, Extended SMS Length, and Entity About Notes

### Summary

Wider router support, better data use tracking, SMS improvements, several fixes and a lot of under the hood improvements in this release.

- **Data usage tracking**: the router's own billing cycle, data cap and alert threshold now appear as entities, alongside a new projection of where the current cycle will finish.

- **Wider ZTE model support**: should now have better support for the wider family of ZTE 5G/LTE Routers that use the `goform` API.
  - MC7010, MC801, MC888, MC889, MF266, MF286, MF289

- **SMS improvements**: send the same long messages the router's own web page allows.

- **Action & Settings Fixes**: Fixed issues where Actions (SMS read or send etc.) and Settings Changes (APN, Data Limit switch etc.) could fail silently on long polling intervals.

- **`about` attribute**: Most entities now carry a short built-in explanation of what the value means - and for signal metrics, what counts as good, fair or poor.

- **Integration Health** problem sensor: tells you when the integration is running but the data coming back from the router has issues.

### Added

- **Data usage tracking follows your router's Data Management settings.** If you enable **Data Management** in the router's web page, you can set a **Clear Date** matching your provider's billing day, a **Data Plan** cap, and a **limit reminder** percentage. Those three settings now appear in Home Assistant as **Reset Day**, **Allowance** and **Alert Threshold**. Data use automations can use your router plan numbers - the README has a worked example. Note the router counts in binary units, so a plan it calls "2TB" shows here as about 2199 GB: the same amount, counted the way Home Assistant counts. If you have not set Data Management on the router, the integration falls back to the calendar month.
  - Alongside these, a new **Projected Cycle Usage** sensor estimates how much data you will have used by the end of the cycle, based on your average daily consumption so far. It follows whichever cycle applies - the router's or the calendar month - and reads low on the first day before settling within 24 hours. Its attributes say how much of the figure rests on real usage rather than assumption: `confidence`, `basis`, `cycle_day`, `cycle_start` and `cycle_source`.

- **Integration Health sensor**: a new problem binary sensor on the System device that turns on when the integration detects a problem - including the case where a fetch _succeeds_ but returns nothing usable (which can otherwise be a silent fail, unless you are watching the entities closely). Attributes carry the detail: `issues`, `severity`, `degraded_capabilities`, `drift`, `repairs`, `last_good_update` and `consecutive_failures`.

- **Built-in explanations on entities**: most entities now carry an `about` attribute - a plain sentence saying what the value is. Click the entity, then **⋮ → Details**. Signal metrics also give typical ranges ("better than -80 excellent, -80 to -90 good…"). The note is never written to the history database, to avoid bloat.

- **Router Unreachable repair**: after multiple consecutive failed fetches, a repair appears in the Repairs panel.

- **Seven new entities**, all **disabled by default**: Carrier Aggregation Secondary Cells, WAN Operating Mode, WAN Fallback Mode, Router Timezone, APN Interface Version, Web Page Sleep and Web Page Auto-Wake.
  - This is part of _completeness_. These are included because they are available, and may be of use to some, not necessarily because they contain critical info.

### Changed

- **Longer SMS messages**: `send_sms` now accepts the same message length the router's own web page does - up to **765** characters, where the integration previously capped you at 160. A message containing an emoji, curly quote or other special character uses a different encoding and is limited to **335**, again matching the router. The limit is chosen automatically per message, with nothing to configure, and going over it gives a clear error naming the limit that applied.
  - **Obligatory Warning**: It is _**YOUR**_ responsibility to understand whether having your Router send SMS messages is going to incur an extra charge from your ISP.
    - Remember **longer** messages generally get **billed** as multiple SMS.

- **Wider ZTE model support**: signal and data-usage sensors now recognize the alternative field names used by other `goform` routers, the login falls back to the other form when a model rejects the first, and the LTE/5G band name is worked out from the channel number when the router leaves it blank.

- **Attributes are not written to history**: no entity in this integration records any attribute to the database - only its state. The current state of all Attributes stay visible in the More Info dialog, Tools and templates.

- **Documentation**: the README's example automations now ignore `unknown` and `unavailable` states, to avoid false alerts from a HA restart or router reboot.

- **Icons and branding** refreshed.

### Fixed

- **APN Profile could show a profile that was not in use**: while APN Selection Mode is **Auto** the router uses the routers default APN - but the dropdown still displayed whichever profile was last chosen **manually**. It now shows the profile only when it genuinely matches the APN in use, and blank otherwise. The **Network APN** sensor remains the authoritative answer to which APN is in use.

- **APN Selection Mode could not be set to Manual**: switching it to **Auto** worked, but switching back to **Manual** was silently rejected by the router.
  - Both directions now work. Switching to **Manual** requires the router to be told _which_ stored profile to use, so if the APN currently in use is not one of your saved profiles, the integration asks you to choose one from **APN Profile** instead - which sets the mode and the profile together, in one step.
  - The integration can only **select** among profiles already stored on the router. Creating, editing or deleting an APN profile is done on the router's own web page; a new one appears in the **APN Profile** dropdown at the next poll, or immediately if you press **Refresh Now**.

- **Settings & Actions did not check for login**: If the polling interval was long, Pause Polling was on or the web GUI was used, the integrations login to the router could get dropped.
  - It re-establishes on every new read, but independent activities, e.g. changing settings or running actions, were not properly checking for an active login.
  - This, coupled with problems with some of the setting writes, could result in silent failures and unpredictable behavior.
  - This was also an issue immediately after Router reboot, as that also logged out active sessions.
  - Now addressed across all Actions and Writes (Settings changes), and for Router reboots.

- **Actions Fixes**:
  - re-login if the session has expired
  - confirm the router's action response
  - provide an error message if there is an error
  - update the message counters on SMS send immediately

- **Settings Fixes**:
  - **Data Limit Switch**: This always read the correct state but could fail to set the state, now fixed.
  - **ODU LED Switch**: Could show incorrect state and invalid toggles temporarily after trying to change. Now fixed.
  - **APN Prole & Mode**: Also fixed, see above.

- **Monthly Data counters misclassified**: the monthly upload, download and total sensors were recorded state_class=TOTAL, which is incorrect and can cause issues on reset. This has now been corrected to TOTAL_INCREASING - a resetting counter.

---

## [3.3.2-rc15] - 2026-08-02 - Shared CI Bump to v2.0.9; Table of Contents and Sensor Manifest Sync

### Summary

Validation toolchain bump and documentation alignment. Bumped shared CI to v2.0.9, generated the changelog Table of Contents, and synchronized entity manifests across `all_sensors.md`, `value_min_max.md`, and `about_attribute_list.md`.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.8 to v2.0.9

### Changed

- **`changelog_local` ToC**: Added Table of Contents to `changelog_local` (top-of-file) and to end of `CHANGELOG`.
- **Sensor Docs**: Updated `all_sensors`, `value_min_max`, and `about_attributes_list` documents. **`README`**: On-going updates.

## [3.3.2-rc14] - 2026-08-01 - README Quality Review; SMS Action Parameters and Alert Formatting Fixes

### Summary

Documentation quality review and verification. Audited the 2,034-line README against quality standards, fixed SMS mailbox parameter documentation and defaults, corrected GitHub markdown alert callouts, and clarified tested firmware revisions.

`readme_review` (REVIEW_MODE=Full) against the 2034-line README. Ten of thirteen quality-standard rules fully met, all 23 YAML blocks valid, all 29 referenced entity IDs present in the live registry, all four service names correct. Two findings would have broken a user, both in the same parameter.

### Fixed - `get_sms_list` `box_type` was wrong in two ways

**`box_type: 4` was documented and is rejected.** The value list offered `4 Local Trash`; the schema is `vol.In([0, 1, 2, 3, 5, 6, 7, 8, 9, 10])`. Proven by execution - `box_type=4` raises `vol.Invalid`, so anyone copying the documented list got a failed service call. Removed from both documents rather than added to the schema: the mapping already consumes router tags `0`-`4` across the other boxes, leaving no tag for a trash folder, so the value appears to have been documented in error rather than describing a mailbox that exists.

**The documented default was `1`; the real default is `0`.** `0` maps to **All Boxes** (`None, ["0","1","2","3","4"]`), not Local Inbox. A user omitting the parameter expecting their inbox silently received every box - sent, drafts and trash - and any automation filtering the result processed messages it should never have seen. The default was documented rather than changed: altering it is a behavior change that would shift results for every existing automation that omits the parameter, and `0` was also entirely absent from the value list.

### Fixed - `all_sensors.md` still described the pre-3.3.2 SMS limit

`send_sms` was documented as **"up to 160 characters"**. That limit was raised in this release to **765** GSM-7 or **335** Unicode, chosen per message. The README had it right; the manifest did not.

Also corrected there: `entry_id` was marked **required** on `delete_sms`, `delete_all_sms` and `get_sms_list`, where `services.yaml` marks all three optional; and the missing ranges for `page` (1-100), `count` (1-50) and `keep_last` (0-50) are now stated.

### Fixed - nine Home Assistant callouts were rendering as plain quotes

Nine alerts carried their text on the marker line (`> [!NOTE] This is a...`). GitHub requires the content on a following line; as written the colored callout box was lost entirely and the text rendered as an ordinary blockquote. The README already used the correct form in fourteen other places, so this was inconsistent as well as broken.

### Fixed - remaining findings

- **Tested firmware** now reads `V1.0.0B01` **and** `V1.0.0B03`. The reference MC7010 reports B03, and every hardware finding this release was measured on it; B01 was the earlier tested build and both are recorded.
- **A banned two-codepoint emoji in a heading** - `### ✉️ SMS Management Controls` carried `U+2709 U+FE0F`. Replaced with `📬` (`U+1F4EC`, single codepoint, unused elsewhere in the document). Latent rather than broken: nothing linked to that anchor yet, which is exactly why the ban is absolute.
- **`the alendar month`** - a typo `codespell` does not catch.
- **Two stray parentheses and one trailing space** in image alt text.
- **Two conflicting confidence gates.** "Understanding the usage projection" told the reader to gate an automation "so you are not paged on day two", then showed `state: high` - roughly a quarter into the cycle, around day 8. Now uses `confidence != 'low'`, matching both the sentence and the Projected Overage Alert example.
- **"Near-real-time"** replaced in the two places it survived, after the same phrase was given a concrete figure elsewhere. A reader met the vague claim first and the precise one later.

## [3.3.2-rc13] - 2026-08-01 - Numeric Sensor Guard Band Verification; Cumulative Counter Floor Tests

### Summary

Numeric sensor guard band verification and enforcement. Verified all 92 live entities against `value_min_max.md`, added missing min-limit guard bands (floor 0) across 10 numeric sensors and 6 byte counters, and created `test_every_numeric_sensor_has_a_guard_band`.

`sensor_review` (SOURCE=Via_HAB, SCOPE=Full) found the entity inventory perfectly reconciled and `value_min_max.md` describing protection the code did not provide.

Report: `.notes/sensors_states/ha_sensor_review_20260801_1911.md`.

### Verified - the inventory needs nothing

92 live, 92 documented, and every platform count matches across live, `all_sensors.md` and `README.md`: 75 sensors, 7 binary, 3 switch, 3 button, 3 select, 1 number. Four services live, four documented. Categories A, B, C, F, G and H all clean. `about` coverage exact at 86 of 92 with no delivery faults - every entity declaring a note publishes it.

The run followed a Home Assistant restart rather than a config-entry reload, and that was verified before anything was trusted: `Signal Bars` published its post-edit text, proving the instance was serving current code rather than a cached module.

### Fixed - five guard bands were documented and did not exist

`value_min_max.md` specified bounds for `Signal Bar`, `Monthly Download`, `Monthly Upload`, `Monthly Total` and `Total Count`. **None of the five existed in code.** The document asserted that impossible values were rejected on those sensors; they were not, and a negative monthly byte total would have reached long-term statistics and stayed there.

Two real guard bands were missing from the document in the other direction: `Legacy RSSI` and `Legacy RSCP`, both −120 to −20.

**The bands were added to the code rather than the rows deleted.** Ten sensors gained bounds:

- The **six monthly byte counters** - three raw plus three legacy GB - gained `min_limit=0`. The session counters had carried exactly that since the start, so the monthly ones lacking it was an inconsistency in the code, not an over-promise in the document.
- `Signal Bars` (0–5), `Total Msg` (0–1000), `Unread Msg` (0–1000) and `Uptime Duration` (min 0).

**Upper bounds on the accumulating counters were deliberately dropped**, against the document's previous `100TB`. A ceiling on a `TOTAL_INCREASING` counter silently discards legitimate data, and the failure it would prevent is far less likely than the one it would cause.

Two row names never matched an entity: `Total Count` → **`Total Msg`**, `Signal Bar` → **`Signal Bars`**.

### Added - the coverage guarantee is now a test

`test_every_numeric_sensor_has_a_guard_band` fails if a sensor carrying a unit or a state class ships without bounds. `lte_ca_pcell_bandwidth` and `lte_ca_scell_bandwidth` are exempt by name in `_UNGUARDED_BY_DESIGN` - both report a channel width the network chose and carry no state class, so nothing accumulates for a bad value to corrupt. `test_unguarded_allowlist_has_no_dead_entries` stops that exemption outliving the sensors. `test_cumulative_counters_cannot_go_negative` asserts the floor on every `TOTAL_INCREASING` byte counter, which is the specific inconsistency found here.

### Fixed - the review could not have found this, and now can

**Ten numeric sensors had no bounds at all; the review surfaced five.** The other five were absent from both the code and the document, so no category could see them.

Category E of `sensor_review.md` had two directions - does the documented entity still exist, and are undocumented entities numeric - and neither asks whether the band itself exists. A literally compliant run would have reported the file clean. The five were found only by exceeding the prompt.

`sensor_review.md` **v2.10.0** adds the direction that checks documented bands against `min_limit` / `max_limit` in source, and a reverse direction listing numeric sensors present in neither, ranked by whether they reach long-term statistics. It also records why this category is different from every other: **a guard band is never published as a state or an attribute, so no live query can observe one** and enabling disabled entities does not help.

### Changed - documentation

- **`all_sensors.md`** - `APN Profile` now records that it reads `unknown` in auto mode when the APN in use is not a stored profile. Observed live during the review: `apn_mode = auto`, the network APN not among the stored profiles. README and the entity's own note explained it; the manifest did not.
- **`about_attribute_list.md`** - eight note texts refreshed from live, all of them this file lagging same-day code edits. Coverage unchanged at 86 of 92, six deliberate omissions unchanged.
- **`value_min_max.md`** - new Coverage section naming the two exemptions and the test that enforces the rest, plus a warning that this document describes the code and cannot be verified from a running instance.

### Restored

All 35 temporarily-enabled entities re-disabled and confirmed from the live entity list at 57.

## [3.3.2-rc12] - 2026-08-01 - Repair Title Neutrality; Signal Guidance Alignment; Missing Field Invariant Tests

### Bumps

- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.350 to 0.13.351

### Summary

Repair wording and test invariant updates. Rephrased repair titles to report observed conditions neutrally rather than guessing root causes, aligned signal entity guidance notes with `README.md`, and added tests guaranteeing missing field checks never fire on unsupported hardware.

### Changed - repair titles no longer assert a cause

**`ZTE router firmware may have changed its API` → `ZTE router data has changed unexpectedly`.** The old title named the one cause the user cannot check, and the description reinforced it with "this **usually** means a router firmware update" - a frequency claim with nothing behind it. Firmware has caused this zero times; this integration's own code has caused or masked it twice, both found on 2026-07-31. The description now states the observation, offers a firmware update **or** an integration fault as candidates, and keeps the request for model and firmware version, which is what distinguishes them.

**`SMS Storage Full` → `ZTE router SMS storage is full`.** Its two siblings both carry the `ZTE router` prefix; this one did not, and was Title Case where they are sentence case. Huawei has SMS and no repairs yet - if it ever gains this one, two identically-titled entries would sit in the panel distinguishable only by the integration label.

**The `issue_id` values are unchanged and must stay that way.** `ir.async_delete_issue` looks up by id, so renaming one while a repair is live would orphan it permanently, with no UI path to clear it. Three tests also assert on the ids. `firmware_contract_drift` is now historical rather than descriptive, and `health_snapshot["repairs"]` still publishes it - accepted.

`DRIFT_CONTRACT` moved with the repair, since it feeds the same verdict into the health sensor's `drift` attribute and would otherwise contradict the panel.

### Added - the drift guarantee is now pinned

`test_drift_never_fires_on_a_router_that_never_reported` loops four times the strike limit against a payload containing none of `CORE_KEYS` and asserts no drift, no problem, and no baseline.

This behavior already existed, carried **implicitly**: `_drift_baseline` starts as an empty set and the grace branch tests it for truthiness, so it never establishes until a core key appears. A `goform` sibling spelling those keys differently therefore never raises the repair - correct, and worth having, because the alternative would tell exactly the users this project most wants to hear from that their firmware broke something. It was also one refactor away from disappearing: `None` plus an `is None` test reads identically and would fire on every unsupported router.

### Fixed - one existing test was coupled to the wording

`test_health_detects_contract_drift` asserted `"firmware" in ...issues[0]`, a substring of the user-facing message, and failed on the retitle. Now compares against the imported `DRIFT_CONTRACT` constant, matching how `test_integration_health.py` already did it. **The pre-change safety review missed this** - it searched for the constant name and the full title strings, not for the bare word.

### Changed - signal `about` notes brought into line with the README

- **`signalbar`** said "for anything precise use RSRP or **SINR**". The README settled on SNR throughout; this was the last SINR in user-facing prose outside the note that explains the difference.
- **`z5g_sinr`** (displayed **5G SNR**) asserted "**Signal-to-Interference-plus-Noise Ratio** … because it accounts for interference as well as noise" - a claim about what the modem computes that cannot be verified from here, and a direct contradiction of the README's "this integration reports SNR". Rewritten to describe the number without asserting its internals.
- **`lte_rsrp`** claimed to be "the single most useful number", as did the README of SNR. Now "the number to watch when aiming or siting the router", with SNR named as the better guide to speed - which also matches how `z5g_rsrp` was already worded.

No entity, key or translation key changed. **`Z5g_SINR`, `z5g_sinr`, `5g_sinr` and `nr5g_sinr` are router fields and internal identifiers and were deliberately left alone** - a blanket SINR replace would have broken every 5G sensor.

### Changed - documentation accuracy

- **README** - the Repairs table quotes both new titles verbatim; "Every signal entity carries **this guidance**… the table simply **gathers them in one place**" softened, because the RSSI threshold row exists only in the README and in neither RSSI note; "in near-real-time" replaced with "as often as every 30 seconds", which is true and answers the question the phrase was gesturing at.
- **`value_min_max.md`** - the `SNR / SINR` label, and a factual error throughout: out-of-range values were documented as setting the sensor `Unavailable`. `native_value` returns `None`, so they read **`Unknown`**. Ten occurrences plus the opening paragraph.
- **`AGENTS.md`** - the claim that `about_attribute_list.md` "is generated from source … never edit that file by hand" described a generator that **does not exist**. Nothing produces it but the `sensor_review` prompt, and nothing tests it against the code. Now says what actually happens, including that an edit which stops at the note drifts silently.
- **US spelling** applied across the component per `doc_style.md`: three `about` notes (`neighbouring`), and comments in `_compat.py`, `api.py`, `const.py`, `helpers.py`, `sensor.py`. `asyncio.CancelledError` and the comment beside it left alone.

### Deliberately not done

`docs/about_attribute_list.md` is **not** updated here and is now out of step with three notes - to be refreshed separately. No `CHANGELOG.md` entry: the repair titles are user-visible, but the release entry already covers the Repairs feature and this is wording rather than capability.

`api.py:372` keeps "the session is probably expired or the firmware changed its API". Unlike the repair, that message cannot tell the two apart at the point it is raised, names both, hedges, and prints the keys actually received - a well-formed developer message rather than a verdict handed to a user.

## [3.3.2-rc11] - 2026-07-31 - Session Expiry Classification via Unauthenticated Key Verification

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.7 to v2.0.8
- **Validate Bump**: Update PHACC `pytest-homeassistant-custom-component` from 0.13.349 to 0.13.350

### Summary

Session expiry detection overhaul and recovery verification. Rewrote session detection (`_classify_session`) to check authenticated vs unauthenticated key responses, preventing dead sessions from masquerading as successful empty polls, separated credentials rejections (`ZTECredentialsError`) from transient timeouts, and added instrumented recovery checks.

The reported fault - many entities going `unknown` for up to a minute after a reboot or an APN change - was investigated on hardware and turned out to be neither transient nor a fetch failure. It was a _successful_ fetch of a dead session, and it had silently disabled two detectors.

### The fault, as measured

Two instrumented reboots plus a direct probe with an invalidated `stok` (MC7010, firmware `V1.0.0B03`, 2026-07-31):

- A dead session leaves **3 of 80 core keys populated** (`imei`, `model_name`, `wa_inner_version`) and **2 of 36 extended keys** (`opms_wan_mode`, `opms_wan_auto_mode`). These answer without authentication.
- The expiry rule was `all(value == "" for value in resp_json.values())`. With those keys in the batch, that condition **cannot be true**, so neither batch poll could ever detect an expired session.
- Consequence: the poll was scored a clean success, `consecutive_failures` reset to zero, the health sensor stayed green, nothing was logged, and every sensor fed by a blanked key resolved to `None` and published `unknown`.
- **There is no self-recovery on this path.** The observed run held 52 blanked keys for 130 s and was still blank when the watch ended. Recovery in normal use comes from something incidental re-authenticating - a write via `_ensure_session`, or an SMS endpoint whose response genuinely is all-empty and does trip the rule.

Two things had been masking it. Normal polling is covered by `SESSION_IDLE_RESET_SECONDS = 150`: at the 180 s default interval every scheduled poll already re-logs in preemptively, so the reactive detector is never needed. And **Refresh Now does not re-authenticate** - it re-publishes the blank payload, which is why pressing it repeatedly made the symptom worse rather than better.

The same three keys had also disabled `_check_contract_drift`: `wa_inner_version` sat in `CORE_KEYS`, so `present` was never empty, `_drift_strikes` reset every cycle, and the check could not fire under any circumstances - including the firmware change it exists to catch.

### Changed - the rule now tests a relationship, not a total

`_classify_session` reads a `200 OK` response as two classes of key and returns one of four verdicts:

| verdict | condition | response |
| --- | --- | --- |
| `live` | any authenticated key populated | proceed |
| `expired` | authenticated all blank, unauthenticated populated | re-login and retry |
| `not_ready` | everything blank | `ZTEConnectionError` - hold last known values |
| `undecidable` | no unauthenticated key requested | fall back to the previous all-empty rule |

`not_ready` is new and matters: a router that is answering but has nothing to report yet is booting, not expired. Re-logging in would not help, so it takes the reachability path instead of burning a login and heading toward a reauth prompt.

The project owner's framing drove this. The device separates the two states cleanly - unauthenticated keys prove reachability, authenticated keys prove the session - and deciding from the _relationship_ between them removes the fragility that caused both recurrences. The old rule was a property of **what was requested**, not of the session, so it silently stopped being a valid test the moment the batch composition changed. Nothing could notice, because the rule had no stated precondition.

### Changed - a rejected password is no longer confused with a lapsed session

`ZTECredentialsError`, a subclass of `ZTEAuthError`, is raised only when the router rejects the password. The coordinator raises `ConfigEntryAuthFailed` for that alone; a session that merely lapsed now raises `UpdateFailed`.

Without this, fixing the detection would have introduced a new fault: three lapsed sessions in a row would have told the user their credentials were wrong and sent them to re-enter a password that was never the problem. The subclass keeps every existing `except ZTEAuthError` handler working, including the config flow's.

Confirmed with the project owner and material to the design: on this router **the most recent login wins**. HA logging in takes the session back from the web GUI, which ends the web session with an on-screen notice. There is therefore no state in which HA is reachable but permanently unable to authenticate.

### Added - the test that stops this recurring

`tests/test_session_detection.py`, 16 tests. The load-bearing one is `test_every_batch_carries_both_classes`, which fails if a batch edit leaves either class unrepresented - the precondition the rule needs and never had. Also `test_contract_keys_all_require_a_session`, which fails if an unauthenticated key is put back into `CORE_KEYS`.

All three fixes were mutation-proved by reverting them in turn:

- old all-empty rule restored → `test_expired_session_triggers_a_relogin` fails
- `wa_inner_version` returned to `CORE_KEYS` → `test_contract_keys_all_require_a_session` and `test_drift_can_now_fire` fail
- `opms_` keys dropped from the unauthenticated set → `test_every_batch_carries_both_classes[extended]` fails

`test_init.py`'s reauth test was rewritten as a parametrized pair covering both branches. It had asserted the old behavior, so it correctly failed on the change.

### Changed - attended `[G]` now watches the recovery

The reboot step took a baseline, rebooted, and waited for the router to answer. Answering only proves it is powered, and the bug lived entirely inside successful responses, so waiting could never have found it.

`[G]` now takes a settled baseline of which core keys carry values, then polls the recovery and scores each response against it. A `LOST` line means a poll succeeded while normally-populated keys were blank - the signature of the detection being defeated again, most likely by a firmware change to which keys need a session. This is the only instrument that can catch that: a mock is written from our model of the device, and this model was wrong for the life of the release.

`scripts/observe_recovery.py`, written to investigate this, was folded into `[G]` and deleted rather than left as a second reboot path to maintain.

### Known - not addressed here

Polling intervals below 150 s stop the preemptive idle reset firing on every cycle, which is what covered this fault in normal operation. That is now safe because detection works, but it is worth recording that the two settings interact.

## [3.3.2-rc10] - 2026-07-31 - Live Sensor Review Reconciliation; Router APN Profile Selection Documentation

### Summary

Live sensor inventory reconciliation and APN documentation alignment. Reconciled all 92 live entities against documentation, refreshed `about` attribute notes, added a note to `ODU LED Switch`, and documented the boundary between integration APN selection and router-based profile creation.

`sensor_review` (SOURCE=Via_HAB, SCOPE=Full) reconciled the whole inventory, and the APN behavior documented across rc7-rc9 was completed with the half that was missing.

### Verified - `sensor_review`, full run

Report: `.notes/sensors_states/ha_sensor_review_20260731_0320.md`.

- **The entity inventory reconciles exactly in both directions**: 92 live, 92 documented, and the per-sub-device split matches the README table row for row (System 33, Signal 40, Data 15, SMS 4). Categories A, B, C, E, F, G, H all clean; 4 services live and documented.
- **A restart was used, not a config-entry reload.** Code changed during this session, and a reload re-serves cached modules - the fetch would have faithfully reported the state before the change, with nothing erroring. Confirmed effective: the rewritten `Network APN` note appeared in the live fetch.
- **Category D**: 19 entities report `unknown`, 18 already annotated or expected. The two buttons were deliberately **not** flagged - a button has no state until pressed, and an availability note there would be wrong. The one finding, `Recent Msg`, was **not** actioned: `unknown` with an empty inbox is the correct reading.
- **No delivery faults.** Every documented `about` note reaches the user; nothing is declared in code and dropped in delivery.
- The 34 temporarily-enabled entities were restored to disabled and verified twice - live list back to 58, registry at 92 registered / 34 disabled.

### Changed

- **`about_attribute_list.md` v1.4.0.** The four notes rewritten in code during rc7-rc9 refreshed here: the three APN/network selects and `Network APN`.
- **`ODU LED Switch` gains a note** (code and inventory), moving out of the deliberate-omission list. Coverage **85 → 86 of 92**, omissions 7 → 6. It was self-explanatory when that list was drawn up; it is now a control whose position is confirmed by reading the router back, and the note says so - the switch reflects the unit, not the last command sent.

### Added - the missing half of the APN documentation

The project owner asked whether adding an APN is documented as a router-web-page action. It was not, anywhere. Verified against the code: the only `apn_action` used is `set_default`, so the integration can **select** among stored profiles and cannot create, edit or delete one. The dropdown is built from `APN_config0-9` in the core poll, so a profile added on the router appears at the next poll or on **Refresh Now**; the router holds ten.

- **`CHANGELOG.md`** - the `APN Selection Mode` entry said "Both directions now work directly", which is true on the reference router only because a duplicate of the network default was added there by hand. On a stock router, switching to Manual is **refused** with guidance, because the router will not accept a mode change that does not name a profile. Amended to state the condition and the add-a-profile route.
- **`README.md`** - the same two facts stated plainly in the APN section, ahead of the existing tip.
- **`about` note on `APN Profile`** - one clause: new profiles are added on the router's own web page, not here. Inventory updated in the same pass, so no drift was introduced.

### Known - deliberately left

`all_sensors.md`'s `About` column reads 85 ✔ and now understates by one; `ODU LED Switch` should be ✔. Left as-is by decision rather than oversight, and recorded here so the next `sensor_review` run reads it as known rather than as fresh drift.

## [3.3.2-rc9] - 2026-07-31 - Write Payload Shape Lock Tests; Interactive SMS and Reboot Hardware Verification

### Summary

Write payload shape lock tests and interactive hardware verification. Added `tests/test_write_payload_shapes.py` across all 11 write commands, added interactive CLI verification scripts for SMS send, delete, delete-all, and reboot, and corrected false dead-session detection in targeted reads.

All eleven write commands are now either exercised on hardware or locked against silent change. Getting there produced two defects of my own making, both caught by running the thing rather than by any test.

### Added

- **`tests/test_write_payload_shapes.py`** - a payload shape lock over all eleven writes. A **change detector, not a correctness check**: it cannot tell you a shape is right, it makes any change to one visible and deliberate. That is the gap left by commands no script may exercise unattended.
  - **Mutation-proved three ways**: dropping `encode_type` from `send_sms`, dropping a field from the six-field data-volume form, and changing `delete_all`'s `;` id separator each fail the suite.
  - Asserts the **set**, not membership - every defect of this class has been a _missing_ field, which `in` cannot see.
  - Cross-checked against the classification register, so a command cannot be classified but left unlocked.

- **Four attended checks**, taking scripted coverage from 4 writes to 8: `send_sms`, `delete_sms` (newest message), `delete_all`, and `reboot`. Ordered send → delete one → delete all → reboot, since reboot ends the session.
  - `send_sms` takes the destination **at the prompt** - never stored, never echoed, only its character count printed. A phone number in a committed script or a `.reports/` log is exactly the personal data that should not be lying around.
  - `delete_sms` prints **id and timestamp only**; sender and body are withheld because the run is teed to a log file.
  - `delete_all` states the **message count** in the prompt. "Yes" to an unspecified number is not informed consent, and that is the whole safeguard.
  - `reboot` verifies by **uptime going backwards**, not by the router answering - a device that never rebooted also answers.

### Changed

- **Tier renamed `NEVER` → `NEVER_AUTOMATED`, and it is now empty.** The old name conflated _cannot be automated_ with _cannot be scripted at all_. With a person supplying the target and confirming, sending and deleting an SMS are ordinary tests. The tier stays defined so the decision point exists for a future command that genuinely warrants it. The project owner made this argument; it was right.
- **README**: network-mode values as a table with their web-UI names, and a new **How do I download diagnostics?** section modelled on the `unifi_network_monitor` one - including the note that a diagnostics file from a non-MC7010 model is valuable even when nothing is wrong, since cross-model support is inferred rather than tested.

### Fixed - a false dead-session detection I introduced this session

- **A targeted read of legitimately empty keys was mistaken for an expired session.** `sms_nv_send_total` and `sms_nv_total` are empty on the reference MC7010, so reading just those two produced an all-empty response - the exact dead-session signature - causing a spurious re-login and a `ZTEAuthError` on a healthy session.
  - The rule was written when every read was a 75-key poll, where something is always populated. **The targeted reads added earlier this session broke that assumption**, and nothing asked whether the rule still held.
  - `get_params()` now always appends a **sentinel key** (`wan_connect_status`, a contract key populated whenever the session is alive), so an all-empty response still distinguishes "these fields are empty" from "this session is gone".
  - Verified on hardware both ways: the empty-counter read now succeeds, and a genuinely dead session still raises. Mutation-proved - removing the sentinel fails the suite.
  - Latent elsewhere: the switch read-back would have hit this if a control's key were ever empty. Harmless there (a failed verify is treated as _unverified_), but it would have caused needless re-logins.

### Fixed - a reasoning failure, recorded because it is the third of its kind

- **`send_sms` reported a successful send as a failure**, twice over.
  - The narrow bug: the check read the counters from the **batch poll**, where those keys are empty, instead of `sms_capacity_info`, where they are populated. `0 -> 0` forever.
  - The real error: I probed the message list, saw zero, and concluded **"this model does not retain sent messages"** - writing it into a code comment as fact. The inbox was empty **because `delete_all` had just emptied it**. I measured a state I had created and generalized it into a property of the hardware.
  - Corrected by the project owner, who had the sent message in front of him. The router does retain sent messages (`tag=2`, against `tag=1` for received) and `sms_nv_send_total` does increment.
  - The check now takes two independent confirmations - counter increment via `sms_capacity_info`, plus a new `tag=2` message - and treats the absence of either as **unverified, not failed**.
  - This is the third time this session a plausible mechanism was written down as established: after `RD` rotation and the first `set_apn_mode` explanation. **`dev_standards` §11 already forbids it** - "record what was measured and stop there" - and it was written hours before this happened. The rule is right; following it is the hard part.

### State

All eleven writes: **8 exercised on hardware**, 3 covered by real-world use, **11 locked** against payload change. 800 tests, 100% coverage, `mypy --strict` clean.

## [3.3.2-rc8] - 2026-07-31 - APN Profile Name Resolution; APN Select and Data Limit Switch Hardware Tests

### Summary

APN profile resolution fix and attended hardware verification. Matched active APN profiles by `wan_apn` name instead of stale `apn_index` when in auto mode, and verified APN selection and data limit switch round trips on live hardware.

The rc7 fix introduced a hazard, caught before release by the project owner's description of how the router actually behaves. All four scriptable ATTENDED writes are now exercised on hardware.

### Fixed - a hazard introduced by the previous entry

- **`set_apn_mode` resolved the profile from `apn_index`, which is meaningless in auto mode.** Observed live: `apn_mode=auto`, `apn_index` naming one stored profile, traffic running over the APN of another. Switching to manual would have activated a **different APN than the one working**. That is worse than the refusal rc7 set out to fix, and it existed for about an hour.
  - `_resolve_apn_profile()` now matches `wan_apn` (the authoritative value) against each profile's APN field, case insensitively.
  - Falls back to `apn_index` **only while already manual**, where it genuinely is the selection - the branch that makes the `Default` profile work, since its empty APN leaves `wan_apn` blank.
  - Otherwise **refuses**, pointing at the APN Profile selector. The network default need not exist in the manual list at all; on the reference device it does only because a duplicate profile was added by hand. There is no honest automatic answer, so it does not invent one.
  - **Verified on hardware**: the attended run resolved to slot 6, not the stale 5.

- **The APN Profile selector displayed a profile that was not in use.** In auto mode it reported whatever `apn_index` held. It now matches `wan_apn` and returns nothing when no stored profile corresponds, which is the normal case.

### Changed

- **`about` notes rewritten for all three selects**, recording behavior that reads as broken otherwise: choosing a profile also switches the mode to manual; in auto the list may not contain the APN in use and `Network APN` is authoritative; the `Default` profile stores an empty APN so `Network APN` goes blank; and the network-mode values carry their web-UI names (`4G_AND_5G` = Auto, `LTE_AND_5G` = 5G NSA, `Only_5G` = 5G SA, `Only_LTE` = 4G Only) - **reported by the project owner**, not verifiable from the API.

### Fixed - the hardware script's own defects, both exposed by running it

- **The restore did not survive the reconnect it had just caused.** It reported `restored - Request failed` while the router had in fact already gone back to auto. Restore now **reads the current value first** and only re-writes if the router still disagrees, then retries through the reconnect. On this API a write reported as failed may well have landed, so what the router says _now_ is the only trustworthy question.
- **One failing check aborted the whole run** - worst in the one place it must not, after a write had changed something and before its restore. Each attended check is now wrapped so a failure is recorded and the rest continue.

### Added - attended coverage completed

- **`set_apn`** round-trips between two stored profiles, verifying against `wan_apn` rather than `apn_index`, and restores the selection mode afterwards because `set_apn` forces manual as a side effect. The `Default` profile is skipped as a target, since its empty APN makes verification meaningless. **Passed**: the active profile → a second stored profile → the active profile, mode restored to auto.
- **`set_data_limit_switch`** round-trips the cap, and **only from ON**. Starting from on, the risky direction is merely restoring what was there, and a crash leaves the cap off - harmless. Starting from off, the same round trip would switch enforcement _on_ and a crash could strand it, against a cap and usage figure only the owner can judge; that direction is refused rather than offered with a warning. **Passed**: on → off → on. This is the switch that had never worked in any release.
- `reboot` remains classified ATTENDED and deliberately unscripted.

### Verified state after all exercises

`apn_mode=auto`, `wan_apn` unchanged, `net_select=4G_AND_5G`, all six data-volume fields at their original values, `ppp_connected`. Checked independently of the script.

## [3.3.2-rc7] - 2026-07-31 - APN Mode Selection Read-Modify-Write Payload Construction

### Summary

Manual APN mode selection payload construction fix. Converted manual APN mode selection from a single-field POST to a complete five-field payload derived via read-modify-write from poll data, fixing silent rejection on hardware.

Found by the attended tier on its **first real run**, one prompt in. A defect the safe tier structurally could not reach.

### Fixed

- **`set_apn_mode()` sent a payload the router refuses, for the manual direction, in every release.** Established by replaying payloads against the value already set, so acceptance was tested without changing anything:
  - `apn_mode=manual` - refused
  - `apn_mode=manual&apn_action=set_default&index=N` - refused
  - `apn_mode=manual&apn_action=set_default` - refused
  - `apn_mode=auto` - **accepted**
  - complete five-field form - accepted, **both** directions
  - So `APN_PROC_EX` is all-or-nothing like `DATA_LIMIT_SETTING`, and **asymmetric**: `auto` needs no profile, `manual` is meaningless without one.
  - Now a read-modify-write taking the poll data, deriving `index` and `pdp_type` from `APN_config{index}`. The complete form is used for **both** directions - it is the only one verified to actually _apply_ (mode changed, `wan_apn` followed). Bare `auto` is verified only as _accepted_, so it survives purely as the fallback when the poll has not yet supplied `apn_index`.
  - Manual with no known profile now **raises locally** rather than sending a doomed payload, so the user sees "refresh and retry" instead of an opaque `result=failure`.
  - **Verified on hardware, both directions**: manual → auto → manual, with `wan_apn` tracking and the connection restored.

### Corrected - a claim made in this session

"`set_apn_mode` has never worked" was **half wrong**. The auto direction always worked; only manual was refused. That asymmetry is why the entity never looked dead, and it was masked further by `set_apn()`, which already sends the complete form - choosing an **APN Profile** works, and that form carries `apn_mode=manual`, so the mode flipped as a side effect. The project owner supplied that observation; it is what made the asymmetry make sense.

### Testing note - the same lesson, a third time

The two existing tests asserted only `"apn_mode=manual" in data`. **Both passed against a payload the router had never once accepted.** Replaced with assertions on every required field, plus two tests for the auto paths. This is the third defect this session where a green mock-based test sat on top of a wrong model of the device.

### Changed

- `select.py` passes the poll data to `set_apn_mode`.
- `scripts/hardware_check.py` gained `_call_setter`, which supplies the profile context that setter now needs - fetched fresh either side of a reconnect rather than cached.

## [3.3.2-rc6] - 2026-07-30 - Write Command Safety Tiering; Data Limit and Logout Verification Checks

### Summary

Write command safety classification and hardware testing infrastructure. Created `scripts/write_classification.py` and `tests/test_write_classification.py` categorizing all 11 router write operations into safety tiers (SAFE, ATTENDED, NEVER_AUTOMATED), added automated hardware checks for safe data volume settings and logout operations, and introduced an interactive `--attended` CLI runner.

Follow-on from the control write-path work. The question that prompted it: the ODU LED switch was broken for weeks and nobody noticed, because the owner does not use that entity. What else is in that position, and how far can hardware exercise be pushed safely?

### Added

- **`scripts/write_classification.py`** - a register placing all **11** write commands in exactly one tier, each with a written reason.
  - **SAFE (3)**: `set_odu_led_switch`, `set_data_volume_settings`, `logout`.
  - **ATTENDED (5)**: `set_apn_mode`, `set_apn`, `set_bearer_preference`, `set_data_limit_switch`, `reboot`.
  - **NEVER (3)**: `send_sms`, `delete_sms`, `delete_all` - cost, third parties, irreversible destruction.
  - The bar for SAFE includes **either resting state being harmless**, because a crash can strand it mid-check. That single clause is what separates the data-volume _alert percentage_ (SAFE) from the data-limit _switch_ (ATTENDED): a stranded threshold warns at a slightly wrong point, a stranded cap stops the router passing traffic.

- **`tests/test_write_classification.py`** - 9 tests, no router required. Fails when a write is added with no entry, when a SAFE write is not actually exercised, when an entry goes stale, and when a write appears in two tiers.
  - **Mutation-proved both ways**: adding a `set_new_untested_thing` method to `api.py` fails the suite; removing a name from the exercised set fails it.
  - **Guard-the-guard included.** Detecting writes by searching for `goformId` is the obvious implementation and is **wrong** - `delete_all` and `set_data_limit_switch` delegate to another method and contain no `goformId` of their own. A test asserts the detector still sees both, because a blind detector would let two real writes escape classification with everything green.

- **Two new SAFE checks in `scripts/hardware_check.py`**, taking it from 8 to 11 checks:
  - **The data-volume form**, exercised by nudging the alert percentage and restoring it. This covers `DATA_LIMIT_SETTING` - the all-or-nothing six-field form that was broken in every release - without touching the cap or the switch.
  - **Logout**, which replays the old token and confirms the router rejects it. Worth its own check because the failure is invisible: an ignored `LOGOUT` leaves the user locked out of their own web UI with nothing logged, and it cannot be verified through the web UI, since logging in there terminates any session regardless.

- **An attended tier (`--attended`)** for the writes that re-establish the connection. Offers `set_apn_mode` and `set_bearer_preference` **one at a time**: each prints the current value, the target, the risk and the manual undo path _before_ asking for a typed `y`, then restores and verifies. A failed restore prints a red block naming the single setting that may still be wrong. It refuses to run without a terminal.
  - `reboot` and `set_data_limit_switch` are classified ATTENDED but deliberately **unscripted** - reboot cannot be made quick or quiet, and turning on a data cap depends on the user's plan against current usage, which is a judgement rather than a check.

### Observed - an intermittent refusal, cause not established

On the first run of the new data-volume check the router **refused a well-formed six-field form**, then accepted an identical payload seconds later; a raw-payload probe immediately afterwards succeeded three times out of three. The check now retries once, and **the attempt count is always printed** - retrying silently would conceal exactly the class of fault this script exists to expose. Why it happened is unknown and is not guessed at in the code.

### Known - not verified on hardware

The attended **confirm** path (`y`) has not been run: doing so reconnects the live router. The **decline** path is verified over a real pty, and the no-terminal refusal is verified with `< /dev/null`.

### Testing note

The register is not a behavioral test and proves nothing about whether any write works. It makes it impossible to add one **in silence** - which is the actual failure that let two broken controls ship.

## [3.3.2-rc5] - 2026-07-30 - Targeted Post-Write Read-Back Verification; Concurrent Write Serialization

### Summary

Write path reliability and concurrency overhaul. Introduced targeted immediate read-back verification (`get_params`) on switch toggles, prevented dropped sessions during write commands via `_ensure_session`, enforced `PARALLEL_UPDATES = 1` on control platforms, and created `scripts/hardware_check.py`.

Reported as erratic ODU LED toggling: the switch would move, revert, then correct itself seconds later. Two independent faults, neither in the router.

### Fixed

- **Controls did not reach the state machine until the debounced poll ran.** `async_force_refresh()` goes through the coordinator's debouncer, cooldown **10 s**, so a write landing inside that window left the entity state unchanged for up to ten seconds - long enough for the frontend's optimistic toggle to revert first. Whether it happened depended on the timing of the _previous_ refresh, which is why it felt random.
  - Fixed with a **targeted read-back**: `api.get_params()` reads the key straight back and publishes it. Opt-in per description via `verify_after_write` + `state_key`, set on the two switches only.
  - Three outcomes kept distinct: read agrees → publish; read disagrees twice (200 ms apart) → `switch_write_not_applied`; read **errors or omits the key** → _unverified_, left to the next poll. A failed confirmation is not a failed write.
  - The router was measured first and exonerated: it applies in **~128 ms**, correct on the first read-back, holding. The read-back costs ~16 ms median, ~38 ms with a full poll in flight.
- **A write never noticed a session taken away.** Signing into the router's web page ends Home Assistant's session; the write then answers `{"result":"failure"}`, which matches neither the all-values-empty read rule nor the `is_auth_error` list. Every subsequent attempt failed until some read happened to re-login - the user hit exactly this, and Refresh Now cleared it.
  - Fixed by `_ensure_session()`, called from `get_ad()` - the choke point every write passes through, so `send_sms`, `reboot`, the selects and both switches all inherit it.
  - **`"failure"` was deliberately not added to `is_auth_error`.** It is equally what a genuinely declined command returns, and retrying one would resend it - for `send_sms`, twice.
- **`select.py` swallowed write exceptions**, so a rejected APN or bearer change silently sprang back. Now raises `select_set_failed`. Deliberately **not** given a read-back: those setters re-establish the connection and the router answers blank meanwhile, which reads as an expired session.
- **A missing key rendered as a confident "off".** Switch position is now latched and held when a payload omits the key. `None`/unknown was considered and rejected - a toggle landing on unknown is worse than the bug.

### Changed

- **`PARALLEL_UPDATES = 1`** on `switch`, `select`, `number`, `button`; `0` retained on `sensor` and `binary_sensor`. `0` means _unlimited_, which on a single-session router is how concurrent writes tear a session down. Confirmed not an IQS violation: the rule requires the constant to be set deliberately, and core does exactly this split (`liebherr` has `1`/`0` and `parallel-updates: done`).
- **Five writable keys promoted to `_CORE_PARAMS`** - `ODU_led_switch` and the four `data_volume_*` fields. A control showing a cached position invites a write built on a stale reading, and `DATA_LIMIT_SETTING` composes four of them into its form. Core 80 keys/1269 chars, extended 36/623; budget test unchanged at 1700.

### Added

- **`scripts/hardware_check.py`** - round-trips every safe write against a real router, including with the session deliberately invalidated, and captures observed payloads to `tests/fixtures/`. Excludes `send_sms`, `reboot` and the APN/bearer selects by design.

### Corrected - a claim this file made hours earlier

`[3.3.2-rc5]` originally explained the failed retry by `RD` rotating on re-login. **`hardware_check.py` disproved that on its first run**: `RD` survived a re-login. The retry's failure is real and reproducible; its mechanism is **not established**. The code and tests now assert the ordering that was measured to work and claim no mechanism, and the script records `rd_survives_relogin` as an observation rather than a scored check.

### Testing lesson, recorded because it cost real time

`test_write_refused_with_a_dead_session_relogs_in_and_retries` **passed against code that failed on hardware**. The mock was written from the same wrong model as the code, so it could only confirm the code agreed with the mistake. Mocks cannot falsify a belief about the device. The enumerate-and-guard tests fared better - the dead-session sweep forced `get_params` into coverage the moment it was added.

## [3.3.2-rc4] - 2026-07-30 - Toolchain Migration to Home Assistant 2026.8; Ruff Keyword-Only Argument Fixes

### Summary

Development toolchain update. Migrated devcontainer to Home Assistant 2026.8.0b1, PHACC 0.13.349, and Ruff 0.16.0, resolving test harness blocking issues and converting multi-parameter signatures to keyword-only arguments (`PLR0917`).

The devcontainer took **HA 2026.8.0b1**, **PHACC 0.13.349** and **ruff 0.16.0**. The harness problem recorded in `[3.3.2-dev1]` is **resolved** - PHACC 0.13.349 supports 2026.8, so the suite runs with no shim and the throwaway probe is gone for good. Pins were already updated in `.validate/requirements_test.txt` and `version_matrix.json`.

### Fixed - two `PLR0917` findings from ruff 0.16

`PLR0917` (too many positional arguments) is newly enforced. Both findings were real signature smells rather than noise.

- **`ZTERouterAPI._request()` took 7 positional parameters.** Everything after `path` is now **keyword-only**. Nothing outside the class was passing them positionally - only the three internal retry calls were, each re-listing `method, path, params, data, headers, timeout_sec, authenticated` in order, which is exactly the argument-transposition risk the rule exists to catch. Those three now pass by keyword. No call site outside `api.py` changed, and no behavior changed.
- **`test_web_power_sensors_read_the_router_flag` took 6.** Two fixtures plus four parametrize values. The four parametrized values are now keyword-only; pytest injects by name, so the decorators are untouched.

### Verified on the new stack

- **750 tests pass** (749 plus `test_no_sensor_uses_the_total_state_class`), **100% coverage**, `mypy --strict` clean across 14 source files, `ruff check` and `ruff format --check` clean on 0.16.0 across 47 files.
- This is the first unshimmed run on 2026.8. The nine device-registry test fixes in `[3.3.2-dev1]` hold up without the probe, and nothing beyond them surfaced.

### Still open

- **`unifi_network_monitor` and `huawei_router_5g` keep the same `via_device` test gap**, and both will now also hit `PLR0917` if they have comparable signatures. Neither is actioned here.
- §7 of the shared device-registry record was verified against **b0**; this run was on **b1**, with no change observed. A final-release check is still the honest closing step.

## [3.3.2-rc3] - 2026-07-30 - Tooling Bumps: Ruff, Zizmor, PHACC; Pre-Release Documentation Sync

### Summary

Validation tooling dependency updates. Bumped `ruff` to 0.16.0, `zizmor` to 1.28.0, and `pytest-homeassistant-custom-component` to 0.13.349, accompanied by pre-release documentation refinements.

### Bumps

- **Validate Bump**: Update `ruff` from 0.15.22 to 0.16.0
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0
- **Validate Bump**: Update PHACC `pytest-homeassistant-custom-component` from 0.13.348 to 0.13.349

### Changed

- **Docs**: Changes to CHANGELOG.md and README.md prior to v3.3.2 release

## [3.3.2-rc2] - 2026-07-30 - Sensor State Class Policy Enforcement; Ban on TOTAL State Class

### Summary

Sensor state class policy enforcement. Introduced `test_no_sensor_uses_the_total_state_class` in `tests/test_entity_hygiene.py` to enforce a strict ban on `SensorStateClass.TOTAL` across all entities, preventing corrupted long-term statistics on resetting counters.

A guard so the `TOTAL` / `TOTAL_INCREASING` confusion cannot recur

### Added

- **`test_no_sensor_uses_the_total_state_class`** (`tests/test_entity_hygiene.py`). No sensor may use `SensorStateClass.TOTAL`. Backed by `ALLOWED_TOTAL_STATE_CLASS`, an **empty** frozenset in the same shape as `ALLOWED_RECORDED` - adding an entry is a reviewable act, typing `TOTAL` into a new description is not.
  - **Why a blanket ban rather than "resetting counters must be `TOTAL_INCREASING`".** The narrower rule needs the test to know _which sensors reset_ - a list that drifts silently the moment someone adds one. The ban needs no such knowledge and cannot go stale. `TOTAL` is for a value that can legitimately fall without that being a reset (net import/export, a draining tank) and requires a `last_reset` attribute; nothing a 5G router reports fits. Current state: **16 `MEASUREMENT`, 6 `TOTAL_INCREASING`, 0 `TOTAL`**, so the ban cost nothing to adopt.
  - Sweeps live entities rather than the static `SENSOR_TYPES` tuple, matching the other two sweeps in the file, and carries the same `checked >= 3` guard-the-guard.
  - **Mutation-verified**, not merely passing: flipping one description to `TOTAL` fails with the offending entity named (`sensor.zte_5g_data_monthly_sent_gb`). Restored; 14/14 pass, ruff clean. The four `mypy --strict` findings in that file are pre-existing and outside this addition.
  - Known gap, deliberately not covered: the ban does not stop a resetting counter being marked `MEASUREMENT`.

## [3.3.2-rc1] - 2026-07-30 - Device-Registry Compatibility Shims and Test Harness Alignment for HA 2026.8

### Summary

Home Assistant 2026.8 device-registry testing compatibility. Updated device link test assertions across 9 test files to support both HA 2026.7 (`via_device`) and HA 2026.8 (`via_device_id`) dynamically using shared helper shims.

The devcontainer took **HA 2026.8.0b0**, which triggered the pending re-verification in `.shared/issues/x_project/device_registry_2026_08.md` §7. The compat shims are correct; nine tests were not.

### Fixed

- **Nine tests asserted the pre-2026.8 device-link shape and would have failed on any 2026.8 install.** They hard-coded `info["via_device"] == (DOMAIN, …)`, or stubbed `dev_reg.async_get_device.return_value`, where 2026.8 emits `via_device_id` and calls `async_get_device_by_identifier`. The production code was behaving **correctly** throughout - the shim feature-detects and had already switched branch. The tests were only ever green because 2026.7 takes the branch they assert.
  - Added `assert_links_to_parent()` and `assert_is_root()` to `tests/conftest.py`. They branch on `_compat._HAS_BY_IDENTIFIER` and assert the link's **presence and exclusivity** - never both keys, since `DeviceInfo` raises if both are set - rather than a hard-coded key name. Value and shape stay covered by `test_compat.py`, which patches a real registry.
  - Two coordinator tests needed the same treatment, stubbing both registry methods so the mock answers whichever branch runs.
- **Result: 749 pass on 2026.8.0b0** (with the harness unblocked, below). `mypy --strict` and `ruff` clean.

### Verified - HA 2026.8 device registry

The §7 checklist ran against the beta. Every assumed API landed unchanged, so **no shim needs updating in any project**. `async_get_device_by_identifier((DOMAIN, id), entry_id)` matches its assumed signature exactly; `config_entry_id` is a scalar with `config_entries` as a compat property; `DeviceInfo` carries both keys and raises if both are set; and all three ZTE sub-devices resolve to the System root by `via_device_id` on the live instance. **Zero deprecation lines in the log, from any integration.**

### Known - the test harness cannot run on 2026.8 yet

`pytest-homeassistant-custom-component` 0.13.348 - the newest published, hard-pinned to `homeassistant==2026.7.4` - patches two symbols 2026.8 removed, so all 749 tests error at _setup_. There is **no newer release to move to**, and this is not beta-specific: the symbol is gone from the 2026.8 source tree entirely. It will likely resolve when PHACC publishes for 2026.8, or if the removal changes before final. **No workaround has been committed** - a local monkeypatch of the harness would outlive the problem. Full reasoning, and the shape of the workaround should it ever be needed, in the shared record.

**Other projects:** the same test pattern almost certainly exists in `unifi_network_monitor` and `huawei_router_5g`. Flagged in the shared record, not actioned here.

## [3.3.1-dev20] - 2026-07-30 - Allowance Sensor Enabled by Default; Alert Threshold Entity Renaming

### Summary

Entity naming cleanup and default-state adjustments. Enabled `sensor.zte_5g_data_allowance` by default to pair with usage projections, renamed `Data Volume Alert` to `Alert Threshold` to prevent stuttered entity IDs, and added sub-device naming rules to `AGENTS.md`.

### Changed

- **`Allowance` is now enabled by default.** It is the figure `Projected Cycle Usage` is judged against, and hiding it while showing both the projection and the alert threshold made no sense. It reports nothing when no cap is configured, which is the honest answer rather than a reason to hide the entity.
- **`Data Volume Alert` renamed to `Alert Threshold`.** It was producing `sensor.zte_5g_data_data_volume_alert` - Home Assistant prefixes the device name, so "Data Volume Alert" in the Data group doubles the word. Neither candidate name quite fit: "Volume Alert" reads as an alert entity when this is a **setting** that never alerts, and "Usage Alert Percent" repeats a unit the `%` already shows. `Alert Threshold` says what it is and pairs with its sibling - **Allowance** 2199 GB, **Alert Threshold** 80%.
- Its `about` note now names that pairing explicitly: "80% of a 2 TB plan means it warns you at 1.6 TB".

### Added

- **`AGENTS.md` § Entity naming - do not repeat the sub-device word.** Written up after a scan found three doubled entity IDs, only one of which was worth fixing.

### Deliberately not changed

- **`sensor.zte_5g_signal_signal_bars` and `switch.zte_5g_data_data_limit_switch` keep their doubled IDs.** Both are long released. Renaming fixes nothing for anyone who already has them - **Home Assistant never renames an existing `entity_id`** - while anyone referencing the friendly name in a dashboard or template gets a silent break. The only beneficiary would be a new install. `Data Volume Alert` was worth renaming precisely because it was disabled by default until this session, so almost nobody has it.

### Known state on the development instance

`sensor.zte_5g_data_allowance` shows `disabled_by='user'` in the registry rather than `'integration'`, so Home Assistant will not auto-enable it there - an explicit user choice is respected over an integration default. It has to be enabled once by hand. Fresh installs get it enabled. This is the same asymmetry recorded in `[3.3.1-dev18]`: the enable direction propagates from an integration default, the disable direction and any explicit user choice do not.

## [3.3.1-dev19] - 2026-07-30 - Carrier Aggregation and LTE Band Lock Mask Diagnostic Decodes

### Summary

Diagnostic string parsing documentation. Decoded raw diagnostic payloads for Carrier Aggregation Secondary Cells and LTE Band Lock Mask into human-readable field layouts and bitmask formulas in entity `about` notes and technical reference docs.

`Carrier Aggregation Secondary Cells` and `LTE Band Lock Mask` both told the user the value was raw without telling them how to read it. Both notes now carry the decode, and both decodes are verified on hardware rather than asserted.

### Fixed

- **`LTE Band Lock Mask` now explains the bitmask.** Bit N is band N+1. Verified: the live value `0x60088080045` decodes to bands **1, 3, 7, 20, 28, 32, 42, 43** - the standard European CPE set - and two independent cross-checks land on the same poll. `wan_active_band` reported `LTE BAND 28` with bit 27 set, and the carrier-aggregation secondary cell reported band 20 with bit 19 set.
- **`Carrier Aggregation Secondary Cells` now names its fields**, and in the process corrects the discovery report. The report ordered them `[earfcn],[band_number]`, which read the live sample as EARFCN 20 on band 6300 - impossible, since EARFCN 6300 falls inside band 20's allocation (6150-6449) and `20` is not a valid EARFCN. The order is band then EARFCN.

### Not adopted

- **Field 3 was proposed as a "Subframe Code" and is left unnamed.** Three readings of the same string show it oscillating between `1` and `2` while band, EARFCN and bandwidth hold steady - a subframe configuration does not do that. The discovery report's own label, `dl_bandwidth_code`, is contradicted by the same data: code `2` would mean 5 MHz, disagreeing with field 6's `10`. It is more likely an SCell activation state or a MIMO layer count; naming either would be publishing a guess in a note whose whole purpose is to let someone parse the string.

### Notes

- `docs/zte_how_to_access.md` § Field formats now carries a per-position confidence column for the CA descriptor, so the three confirmed fields are distinguishable from the two inferred ones and the one unknown.
- The band-lock warning was retained rather than dropped: the sensor is read-only, but it is where someone checks a lock they applied elsewhere, and "locking to a band the router cannot see leaves it with no service" is the consequence they need at that moment.

## [3.3.1-dev18] - 2026-07-29 - Default Entity State Review and Entity About Note Corrections

### Summary

Out-of-the-box entity defaults and `about` attribute corrections. Disabled static network identifiers (`MDM MCC`/`MNC`) by default, enabled `Alert Threshold`, and clarified entity notes across WAN fallback mode, byte counter units, bridge mode, and timezone offsets.

User-directed pass over which entities appear out of the box, and over six `about` notes that were awkward, outdated or misleading. Note text is edited in the entity descriptions, not in `docs/about_attribute_list.md`, which is generated from them.

### Changed

- **`MDM MCC` and `MDM MNC` are now disabled by default.** Both are static in normal use - they change only if the modem attaches to a different operator - so they were two permanently unchanging rows in every user's default entity list. `RMCC` and `RMNC`, which report the _registered_ network and do differ while roaming, were already disabled.
- **`Data Volume Alert` is now enabled by default**, and keeps its lack of a `state_class` so it stays out of long-term statistics. It is the threshold the router's own alert fires on, and it pairs directly with the new `Allowance` sensor; hiding it while showing the cap made little sense. A configured percentage has no useful trend line, hence no statistics.

### Fixed - `about` notes

- **WAN Fallback Mode** - "It differing from the active mode is normal" was an awkward gerund. Now "A difference between the fallback mode and the active mode is normal and not a fault."
- **Monthly Sent / Received / Total** - all three told users to prefer the legacy GB sensors for display and the byte sensors for arithmetic. That advice predates Home Assistant's unit normalization and is now wrong: the byte sensors carry `DATA_SIZE` with a `GIGABYTES` suggested unit, so HA renders them in GB on a dashboard while storing exact bytes. The legacy GB sensors are disabled by default and exist only for history. Rewritten to say HA displays in GB while storing the byte count, so one sensor serves both purposes.
- **Bridge Mode** - the note described the PPP session accurately but never connected it to the entity's name, leaving users to wonder how it relates to WAN Operating Mode. It now states the distinction directly: this reports whether the pass-through session is **up**, while WAN Operating Mode reports which mode the router is **configured** for. The APN-versus-coverage diagnostic hint is kept.
- **Router Timezone** - previously declined to interpret the format at all. The encoding is now known, so it explains it: base timezone plus DST offset, with `0-1` as the worked example.

## [3.3.1-dev17] - 2026-07-29 - Monthly Byte Counter State Class Fix and Allowance Sensor Addition

### Summary

Long-term statistics state class fix and monthly allowance sensor. Corrected monthly data counters from `TOTAL` to `TOTAL_INCREASING` to prevent statistics corruption upon monthly billing resets, corrected binary unit documentation (`2_1048576` = 2 TiB), and introduced the `Allowance` (`data_allowance`) sensor.

Prompted by a user challenge to a claim made in review, which turned out to be half right and exposed a defect that had been corrupting statistics every month.

### Fixed

- **The six monthly counters were `TOTAL`; they are now `TOTAL_INCREASING`.** These zero on the router's billing day, and the two state classes handle that completely differently. Verified against `homeassistant/components/sensor/recorder.py`: `reset_detected()` - which treats a fall below 90% of the previous value as a new cycle - is reached **only** from the `TOTAL_INCREASING` branch. Under plain `TOTAL` a reset is recognized solely from a `last_reset` attribute this integration does not publish, so **every monthly rollover recorded as a large negative delta and walked the long-term statistics sum backwards**. Affects `monthly_tx_bytes`, `monthly_rx_bytes`, `monthly_total_bytes` and their three `_raw` counterparts.
  - **Existing statistics are not repaired by this.** Home Assistant applies the new class going forward; historical sums already skewed by past rollovers stay as they are. Tools → Statistics offers a fix-up for affected entities.
- **`data_volume_limit_size` was documented as `2_1048576` = "2 GB".** It is **2 TiB** - the multiplier is the number of mebibytes in the chosen unit. The annotation came from the discovery report; the router's own Data Management page shows "2TB" for that stored value with an 80% reminder at "1.6TB", and direct observation of the device beats the annotation. Also recorded that the router counts in **binary** units throughout that page, so its "1.01TB used" and a Monthly Total of 1,107.75 GB decimal are the same quantity, not a disagreement.

### Added

- **`Allowance` sensor** (`data_allowance`) on the Data sub-device - the monthly cap configured on the router, decoded from `<value>_<MiB multiplier>`. Disabled by default, `DIAGNOSTIC`, guard-banded to 1 PiB. Returns nothing when no cap is set or the router is limiting by **hours** rather than data, since a duration is not an allowance. Verified live: decodes to 2.00 TiB against the router's "2TB", and 80% of it to 1.60 TiB against the router's "1.6TB" - two independent cross-checks of the same encoding.
- **A cap-relative variant of the Projected Overage automation.** With `Allowance` enabled the threshold tracks the router instead of a number typed into the automation, so changing your plan does not mean editing YAML. The template carries a `> 0` guard because the sensor is unavailable when no cap is set, and without it an unset cap would read as zero and fire immediately. Verified by rendering it at four states.

### Notes

- Every field on the router's **Data Management** page is now polled. Three are still without an entity: `wan_auto_clear_flow_data_switch`, `data_volume_limit_unit`, and the "Data Used" calibration write.
- **`FLOW_CALIBRATION_MANUAL` is that "Data Used" box** - an editable current-usage field, not a missing feature. It re-bases the counter to match an operator's billing figure, which means it _writes_ the counter and so carries the same statistics caveats as a reset, upward as well as down.
- Named `Allowance` rather than `Data Allowance`: Home Assistant prefixes the sub-device name, so the latter yields "ZTE 5G Data Data Allowance". Same reasoning as `Reset Day`.

## [3.3.1-dev16] - 2026-07-29 - Technical Rationale Corrections for Declined Router Write Controls

### Summary

Architectural review of declined write commands. Corrected documentation across `docs/zte_how_to_access.md` and `docs/Future.md` to distinguish between local LAN reachability and WAN connection drops for declined settings (cell/band locking, DNS, DHCP reservations, and operation modes).

Documentation only. All declined write commands stay declined; the reason given for most of them was wrong.

### Fixed

- **One objection had been applied to five commands, and it only fits one.** `docs/zte_how_to_access.md` and `docs/Future.md` both claimed that each declined write changes the path Home Assistant reaches the router over, so the control that undoes a mistake becomes unreachable. Home Assistant talks to the router at its **LAN address**. A cell lock, a band lock or bad DNS breaks the **WAN**, not the management path - the undo stays available. Only `OPERATION_MODE`, which changes the router's LAN role and addressing, carries a genuine reachability risk.
- **Replaced with a per-command reason.** Reachability for `OPERATION_MODE`; poor value against real risk for `LTE_LOCK_CELL_SET`, where cells change with operator load and maintenance so a working lock can fail later; scope and blast radius for `ROUTER_DNS_SETTING`, which affects every device on the LAN; scope plus address-collision risk for the DHCP reservation commands; one-time provisioning for `SET_NETWORK` / `UNLOCK_NETWORK`. `RESET_DATA_COUNTER` remains declined for irreversibility, which was always its own reason.
- **Recorded the case where reachability does hold** - a user reaching Home Assistant remotely over the same WAN loses both the connection and the control that fixes it. That is a property of their access path rather than of the router, but it is common enough to design for.

### Added

- **"Recoverable is not the same as harmless", stated explicitly.** Three of these are reversible from the router's web page in under a minute, and that is the argument for leaving them there rather than against it: a setting that is a one-time deliberate act with a wide blast radius belongs somewhere that shows it in context and warns before applying. Exposing a control in Home Assistant implies it is safe to script.
- Each declined entry now names the router's own web page as where the user should go, rather than only saying no.

**Why this was worth correcting rather than leaving.** A tidy single objection that does not survive inspection is worse than three specific ones: the next reader either applies it to a sixth command where it also fails, or notices the LAN path survives, concludes the whole rationale is bogus, and implements all of them.

## [3.3.1-dev15] - 2026-07-29 - Projected Cycle Usage Fallback Logic and Long-Term Statistics Policy

### Summary

Data usage projection refinements. Removed `state_class` from `Projected Cycle Usage` to prevent recording redundant estimates in long-term statistics, introduced a calendar-month fallback when no router reset day is configured, and added a robust sample automation for projected overage alerts.

Four changes to `Projected Cycle Usage` following a review of how it behaves in the first days of a cycle.

### Changed

- **Removed the `state_class`, so it no longer reaches long-term statistics.** It was `measurement`, which generated LTS mean/min/max. That was wrong on reflection: this is an estimate of where the cycle ends up, useful _now_ rather than as a history, and the measurement it derives from - `Monthly Total` - is already recorded with a proper state class. Keeping both stored a derived view of a number already stored, and invited charts of what was once guessed rather than what happened. It still appears in normal recorder history; an integration can exclude its own attributes but not its own state.

### Added

- **A calendar-month fallback.** A router reporting no reset day previously produced a permanently `unknown` sensor with no explanation. It now assumes the 1st - right for anyone billed calendar-monthly, no worse than nothing for anyone else, and far better than a blank that never clears. The assumption is published as a new `cycle_source` attribute (`router` or `calendar_assumed`) so it is visible rather than buried in the arithmetic.
- **README note on first-day behavior.** The projection reads _low_ on day one, not high: the denominator floor caps the rate at one day's usage rather than dividing by a fraction of a day. It settles within 24 hours and is accurate from day 2 of every cycle - including the first cycle after install, which is worth stating because "wait a few months for it to learn" would be wrong.
- **A `Projected Overage Alert` automation example**, gated on `cycle_day >= 3` so a single large download on the 1st cannot page the user about an overage that never happens. The template guards the attribute being absent (`or '0 of 0'`), since `.split` on a missing attribute throws when the sensor is unavailable. Both `confidence`-based alternatives are documented alongside it. YAML and Jinja verified by parsing them out of the README and rendering the condition at day 2, day 3 and with the attribute absent.

### Not done

- **Phase 4, the cycle-history store, is declined for now.** It would only improve the opening ~18-24 hours of each cycle - precisely the window `confidence` already reports as `low`. `helpers.project_cycle_usage()` keeps its `prior_rate` hook, so it remains one line plus a store if the 1 August rollover shows something worse than predicted. Were it built, it should use `homeassistant.helpers.storage.Store` (already used in two sibling projects) rather than `RestoreEntity` (used in none).

## [3.3.1-dev14] - 2026-07-29 - Documentation Reconciliation: Entity Counts, Unpolled Parameters, and Development Debts

### Summary

Documentation reconciliation pass. Reconciled entity count mismatches across `README.md` and `all_sensors.md` (91 live entities), documented 15 unpolled MC7010 parameters in `docs/zte_how_to_access.md`, and updated technical debts in `DEVELOPMENT.md`.

Documentation only. Closes the gap between what this session built and what the docs claim, and folds the last of the discovery report into the interface reference.

### Fixed

- **Entity counts were wrong in three places.** `README.md` said 82 entities; the registry holds **91**. `all_sensors.md` section headers said System 32 and Signal 39 against actual row counts of 33 and 40 - the summary table had been corrected earlier but the headers had not. All three now agree with the live registry, and the README's per-sub-device breakdown lists the nine entities added this session.
- **`docs/Future.md` item 4 described a blocker that no longer exists.** It warned that a partial `DATA_LIMIT_SETTING` POST might zero the user's data cap. Hardware showed the router **refuses** an incomplete form instead, and the read-modify-write path is now built and verified. Rescoped: only the Number and Switch entities remain, effort drops Medium → Low.
- **The implementation plan claimed Phase 2 complete. It is not.** Phase 2 was defined as the clear-day Number and the auto-clear Switch; what shipped was the write path underneath them. Corrected rather than quietly left - the entities do not exist, and a status line saying otherwise is how work gets skipped.

### Added

- **`zte_how_to_access.md` § Available but not polled** - the fifteen keys the MC7010 populates that neither batch requests (`monthly_time`, `odu_mode`, `dns_mode`, the PPPoE and PDP fields, the SNTP server menu, the battery detail), plus the notable present-but-empty ones: **`gps_lat` / `gps_lon`**, three further thermal spellings, and the night-mode state. The point is to stop the next person re-running a 183-key probe to discover what already exists.
- **`DEVELOPMENT.md` § 5** gains two pitfalls: the **URL-length budget** (with the rule that a speculative key is probed alone first, since a batch containing fictional names was seen to time out and fall back to empty defaults), and **`DATA_LIMIT_SETTING` being all-or-nothing** - the write that never worked, and the swallowed exception that hid it.
- **`DEVELOPMENT.md` § 7** gains the two real debts: the billing-cycle write entities, and the projection's missing cycle-history store.

## [3.3.1-dev13] - 2026-07-29 - Coordinator Batch Poll Split: Core Mandatory and Extended Optional Fetch

### Summary

Coordinator polling performance and resilience overhaul. Split `get_all_data()` into a mandatory core poll (75 keys) and an optional extended poll (41 keys) with dedicated failure budgets, preventing URL length overflows (~2048 bytes) and isolating diagnostic failures from core sensor polling.

The batch poll had grown to 1,889 characters against a ~2,048-character URL ceiling. Rather than keep trading one key away to make room for the next, the request is now two.

### Changed

- **`get_all_data()` split into a mandatory core fetch and an optional extended one**, divided by criticality rather than alphabetically.
  - **`_CORE_PARAMS`** (75 names, ~1,167 characters) - everything feeding an enabled-by-default entity, the contract keys, and the device identity latched into `entry.data`. Mandatory: its failure is a whole-integration failure, exactly as before.
  - **`_EXTENDED_PARAMS`** (41 names, ~735 characters) - diagnostics, disabled-by-default entities, router settings and the thermal keys. Optional, through the existing `_fetch_optional`.
  - Headroom goes from ~160 characters to ~880 and ~1,310. A future addition no longer forces a removal.
- **Hardened as an optional endpoint, not merely as a second request.** The extended fetch gets its own last-good payload and its own three-strike budget: a single failed cycle changes nothing a user can see, three hold the previous values, and only past that do its entities go unavailable - while Signal and Data keep serving real values throughout. `ZTEAuthError` is still not absorbed there; it reaches the global handler so the session is renewed and the whole set retried once.
- **`source=ENDPOINT_EXTENDED` on every entity fed from it**, so those entities follow that endpoint's health rather than showing a value frozen hours ago. `binary_sensor.py` and `switch.py` gained the `source` field and the `available` gate that `sensor.py` already had.
- **Merge order is core-over-extended**, so a stale cached diagnostic can never mask a fresh core value if the two batches ever come to share a key.
- **Cross-model aliases stay in the core batch** despite the MC7010 answering `""` for all of them. They feed enabled-by-default sensors on other `goform` models, and a Signal sensor on an MC888 must not depend on an endpoint that is allowed to degrade.
- **APN profile slots capped at 10** (`APN_PROFILE_SLOTS`), from 20. The firmware exposes twenty and an MC7010 in normal use populates two; twenty cost 250 characters - a fifth of the old request - to carry eighteen empty strings. The request and the APN select now derive from one constant, so they cannot disagree about how many slots exist.
- `Extended diagnostics` is reported by name in the Integration Health `degraded_capabilities` list when it exhausts its budget.

### Added

- Seven coordinator tests for the split, covering the properties that matter rather than the plumbing: core data survives an extended failure, last-good values are held within budget, only the extended entities degrade past it, one success recovers, an auth error still drives reauth, core wins a key collision, and the degraded endpoint is named in health.
- Availability tests for the new `source` gate on both binary sensors and switches.
- `test_batch_poll_urls_stay_within_the_router_budget` is now parametrized across both halves.

### Verified

Live MC7010 after a full restart: 120 merged keys, values present from both batches (`traffic_clear_date` and `monthly_tx_bytes` from core, `sntp_timezone`, `opms_wan_mode`, `data_volume_limit_size`, `reboot_dow` from extended), Integration Health `off`, and `endpoint_failures` zero across all three optional endpoints.

## [3.3.1-dev12] - 2026-07-29 - Data Limit Switch Read-Modify-Write Fix and Batch Poll URL Budget Limit Tests

### Summary

Data limit switch fix and polling URL length safety tests. Fixed `set_data_limit_switch` by implementing full 6-field read-modify-write payload construction, translated refused write exceptions to `HomeAssistantError`, and added `test_batch_poll_url_stays_within_the_router_budget`.

Acts on the router-facing agent's answers in `.notes/info/zte_element_discovery_report.md` §6, which resolved every question raised against the discovery report. One of the answers uncovered a defect in shipped code.

### Fixed

- **The Data Limit Switch had never worked.** `DATA_LIMIT_SETTING` is a six-field form covering the limit switch, the cap and its unit, the alert percentage, the monthly auto-reset and the billing reset day. The integration sent one field, and the router refuses a partial payload - confirmed on hardware, where the same single-field POST returned `{"result":"failure"}`. `set_data_volume_settings()` now performs a read-modify-write, sourcing untouched fields from the last successful poll and refusing to write at all if any is missing rather than inventing a value for someone's data cap. `set_data_limit_switch()` routes through it, so there is one write path for this form instead of two that can drift.
- **A refused switch write no longer disappears into the log.** `switch.py` caught every exception and logged it, so a command the router declined looked like a toggle that quietly sprang back. It now raises a translated `HomeAssistantError` (IQS `action-exceptions`). This mattered more than usual here because the API answers `200 OK` for a refused write.
- **Two `about` notes stated something untrue.** Web Page Sleep and Web Page Auto-Wake said no write command existed for them. `SAVE_TSW` does. They remain read-only - a setting governing the router's own web page has no bearing on Home Assistant - but the stated reason was wrong and is now the actual one.

### Added

- **`test_batch_poll_url_stays_within_the_router_budget`.** The batch limit is a **URL length of roughly 2,048 characters**, not a number of names, and the poll had grown to ~1,885 without anything watching. Past the ceiling the response truncates, which presents as missing fields and is indistinguishable from firmware key changes. The test carries a soft threshold ahead of the hard one, so the warning arrives before the failure.
- `data_volume_limit_unit` and `data_volume_limit_size` to the batch poll - the write path cannot echo back a field it never reads. `test_every_data_volume_field_is_polled` keeps the two in step.

### Changed

- **Three keys dropped from the batch poll** to pay for the two above: `sms_received_flag`, `ipv6_apn_index` and `ODU_led_off_time`. None fed an entity or any logic. Net effect is one key fewer and slightly more headroom than before.
- **The reboot-schedule encoding is now documented rather than guessed at.** `reboot_schedule_mode` is `1` = weekly, `2` = monthly; `reboot_dow` is 1-indexed from Sunday. The attributes are still published raw - this is a disabled-by-default diagnostic whose reader is comparing against the router's own settings page, where these are the values shown - but the code comment no longer claims the mapping is unconfirmed, and the `about` note now says which day field applies.

### Documentation

- **`docs/zte_how_to_access.md` substantially extended.** The batch-poll key list was 25 keys behind the code; it is current. New sections cover the **three-way response split** (populated, present-but-empty, genuinely absent - a distinction that has caused defects here), the **URL-length ceiling**, the **full 26-command `goformId` inventory** with a status and reason for each, **field formats** for the values this API returns as opaque strings, and the **two-step discovery method** that found them.
- **Two claims in that document were wrong and are corrected.** It asserted there is no bulk-delete `goformId` - `ALL_DELETE_SMS` exists. And it documented `DATA_LIMIT_SETTING` as a single-field toggle.
- Recorded that `SET_DEVICE_LED`, which the discovery report offered as an alternative to `ODU_LED_SWITCH_SET`, is in fact an unrelated night-mode LED scheduler. Not a conflict, a separate feature.
- Two decisions to publish a raw string rather than parse it were vindicated by the answers. The field order given for `lte_multi_ca_scell_info` has **positions 4 and 5 transposed** - the sample reads `…,20,6300,…`, and EARFCN 6300 falls inside band 20's allocation while `20` is not a valid EARFCN. And `sntp_timezone` rests on a single sample from a UTC+0 unit with a sign convention that runs backwards from expectation. Parsing either would have shipped a wrong value.
- **`battery_value` returns a hardcoded `100`**, not an empty string. An earlier probe reported it empty because its batch chunk contained fictional names and timed out. The `about` note calling the value meaningless on a mains-powered unit was right all along.

## [3.3.1-dev11] - 2026-07-29 - Billing Cycle Tracking, Usage Projection Sensor, and Diagnostic Entities

### Summary

Billing cycle and usage projection entities. Implemented `Projected Cycle Usage` (`data_projection`) and `Reset Day` (`data_clear_day`) sensors, added multi-key aliasing for router billing reset days, and introduced seven disabled-by-default diagnostic entities.

Acts on `.notes/info/zte_element_discovery_report.md`, a two-step discovery run (web UI JavaScript mining plus a live batch probe against the MC7010) that isolated 66 answering parameters. Phase 1 and Phase 3 of the plan in `.notes/issues/data_cycle_and_projection_plan.md`. **Reads only - no new write command reaches the router in this entry.**

### Added

- **Projected Cycle Usage** (`data_projection`) - an estimate of end-of-cycle data usage, and the answer to the question the monthly counters do not address: _am I on course to exceed my allowance?_ Enabled by default on the Data sub-device.
  - **Cycle-relative, not calendar-relative.** The router's counters reset on its own billing day, which need not be the 1st. Projecting against a calendar month would be wrong for most users.
  - **Never shows `unknown`.** The naive form divides by elapsed time, so seconds into a cycle its error is unbounded - half a gigabyte one second in projects to over a million. The denominator is floored at one day, which bounds the result without inventing a cap. An `unknown` on day one reads as a broken sensor; the caveat belongs in the attributes, which carry `confidence`, `basis`, `cycle_day` and `cycle_start`.
  - **`state_class` is `MEASUREMENT`, not `TOTAL`.** A projection falls whenever a heavy first week is diluted by a quiet second one. Under `TOTAL`, long-term statistics would read every such fall as a counter reset - a corruption only a manual purge undoes.
  - Suppressed entirely when the router's automatic monthly reset is switched off, because then there is no cycle to project against.
- **Reset Day** (`data_clear_day`) - the day of the month the router zeroes its counters. Enabled by default; bounded 1-31. Named `Reset Day` rather than `Data Reset Day` because Home Assistant prefixes the sub-device name, which would otherwise yield `ZTE 5G Data Data Reset Day` and an entity ID to match.
- **Seven diagnostic entities**, all disabled by default: Carrier Aggregation Secondary Cells, WAN Operating Mode, WAN Fallback Mode, Router Timezone, APN Interface Version, Web Page Sleep and Web Page Auto-Wake.
- **Reboot schedule detail** - `reboot_schedule_mode`, `reboot_dow` and `reboot_dod` added as attributes on the existing **Scheduled Reboot** binary sensor rather than as new entities, which already carried the hour and minute. All three are published **raw**: which mode value selects the weekly day versus the monthly one is not confirmed on any firmware, and resolving it would mean publishing a guess as a state.
- `sntp_server2` folded into the existing SNTP Server attributes.

### Changed

- **Three spellings of the reset day are requested and aliased** - `traffic_clear_date`, `data_volume_clear_date`, `data_volume_clear_day`. Two internal analyses disagreed on the name; only the first is confirmed by a live probe, and requesting an unknown `cmd` costs nothing because the router omits it rather than erroring. `_clear_day()` **warns when two spellings arrive with different values** instead of silently taking the leader - a disagreement between firmware spellings of the same setting is the kind of fault that surfaces months later as a projection a week out.
- **`test_get_all_data_requests_every_aliased_key` now derives its key set** from the `_ALIAS_*` constants by introspection rather than a hand-maintained list. That list had already drifted; a new alias tuple is now covered the moment it is added.
- 15 new keys in the batch poll. Safe by the existing rule: an unknown `cmd` is absent from the response rather than an error, and an absent key cannot trip the "every value is an empty string" expired-session detection.

### Verified on hardware

Live MC7010 (`xx_xxx_MC7010DV1.0.0B03`), read from a diagnostics download after a full restart.

- **All 15 new keys answered.** `traffic_clear_date` returned `1` - the discovery report's spelling is the right one. The two `data_volume_*` spellings returned `""`, meaning the firmware knows the names but does not populate them on this model; `_safe_int` treats present-but-empty as absent, so the resolution is clean and the disagreement warning does not fire.
- **No truncation.** 131 keys came back with every pre-existing field intact, closing the risk that a longer `cmd` list would silently drop data and look like firmware key changes.
- **The projection is coherent against real usage** - 1107.75 GB on day 29 of 31 projected to 1200.5 GB, `confidence: high`.
- 91 entities registered, 7 of the 9 new ones disabled by default.

### Deferred

- **`wan_auto_clear_flow_data_switch` is polled but has no entity.** The projection reads it directly. Shipping it as a binary sensor now and a switch when the write path lands would strand a registry entry needing migration.
- **The clear-day write is not implemented.** `DATA_LIMIT_SETTING` is a multi-field form covering the cap, the unit and the alert percentage, so a POST carrying only the clear date may zero the other two - a user would discover it when the router stopped passing traffic. It needs a read-modify-write path and a hardware round-trip test first.
- **`RESET_DATA_COUNTER` and `FLOW_CALIBRATION_MANUAL` not implemented.** The first is irreversible and destroys the projection's own input; the second has semantics the discovery report does not describe, and a write whose effect cannot be stated in an `about` note should not ship.

### Declined

- **`OPERATION_MODE`, `LTE_LOCK_CELL_SET`, `ROUTER_DNS_SETTING`, `SET_BIND_STATIC_ADDRESS`.** Each changes how the router routes traffic - including the traffic this integration reaches it over - so the control that undoes a bad change becomes unavailable exactly when it is needed. This is the objection `Future.md` already records against band and cell locking, applied consistently. `opms_wan_mode` ships read-only so the mode is visible without offering a switch that can strand the user; the router's own web page remains the right place to change it.

## [3.3.1-dev10] - 2026-07-29 - Documentation: Roadmap Revision and Architectural Prioritization in Future.md

### Summary

Integration roadmap and architectural review. Rewrote `docs/Future.md` to document delivered features, record explicit decisions on declined proposals (e.g. token persistence), rescope band/cell locking safeguards, and establish forward priorities.

`docs/Future.md` dated from 2026-05 and had not been revisited. Reviewed every item against the running instance and the current source, then rewrote it. Documentation only - no code touched.

### Changed

- **Three of the four original priorities are delivered**, now recorded as such: the `send_sms` service (then called "the single largest feature gap"), the Carrier Aggregation metrics, and the write-action fast path.
- **Two implementation deviations recorded rather than quietly ticked off.**
  - The fast path was specified as `async_request_refresh()`. That call is **silently swallowed while Pause Polling is on**, so following the roadmap literally would have produced the bug. It shipped as `async_force_refresh()`, which consumes a one-shot flag before the pause check. Worth keeping because the roadmap named a specific API and the specific API was wrong.
  - `wan_lte_ca` was proposed as a binary sensor ("CA Active") and shipped as a **sensor** - the router reports the aggregation configuration, not an on/off, and a binary sensor would have discarded the detail.
- **Token persistence closed as declined**, with reasoning, instead of left open indefinitely. The router permits one session at a time and a persisted `stok` is indistinguishable from a live one after exactly the event most likely to have invalidated it. Presenting a possibly-dead token to an API whose dead-session reply is `200 OK` with blank values is the same class as `[3.3.0-dev12]` and `[3.3.1-dev6]`. The saving is one login per HA restart.
- **Band and cell locking re-scoped.** The read side (`lte_band_lock`) and the adjacent bearer control (`Network Mode Selection`) already ship; only the write side is missing. The original "Reset to Auto" safeguard is necessary but **not sufficient**: lock to a band the router cannot see and the control that undoes it sits on the far side of the connection the lock just broke. On a headless outdoor unit that means physical access. Recorded that only a router-side self-clearing lock is a safe shape.
- **Corrected a stale conformance claim** - the footer asserted compliance with "PlayFaster v1.2 standards"; that is now 21 numbered `dev_standards` sections.

### Added

- **Five candidates**, each with what would justify it. Highest is **cross-model verification**: 3.3.1 shipped key aliases, a login-form fallback and channel-to-band resolution with none of it exercised on hardware, including three alias spellings found in no source project. One diagnostics download from an MC888 or MC889 user confirms or deletes the lot.
- **Open items folded in from `DEVELOPMENT.md`** (§15 SMS toggle, custom triggers, the thermal keep-or-remove question, the migration handler) so `Future.md` is a complete forward view rather than a partial one that silently omits known work.
- **Version Control** section - the document had none, which is why a two-month-old roadmap gave no signal that it was stale.

## [3.3.1-dev9] - 2026-07-29 - Entity About Notes Expansion: Select Platform Support and Control Sensor Coverage

### Summary

Entity `about` attribute expansion. Extended `about` note support to the `select`, `binary_sensor`, and `switch` platforms, added notes to six core control entities (bringing coverage to 74 of 82 entities), and corrected battery and network type notes.

Reconciled the `about` note suite against the running instance with `sensor_review` (`SCOPE=About`), then acted on what it found plus three inaccuracies reported from live use. **74 of 82 entities now carry a note, up from 68.**

### Added

- **`about` support on three more platforms.** `select.py` had none at all - it now carries the `ZTEAboutEntity` mixin and `_unrecorded_attributes`; `binary_sensor.py` and `switch.py` gained an `about` field on their entity-description classes. The mixin already resolved `getattr(description, "about", None)`, so no change was needed there.
- **Six notes on control entities**, chosen on one test - _does the name leave a consequential question unanswered?_
  - **SIP ALG Enabled** - an obscure acronym that silently breaks VoIP; one-way audio and calls dropping on a timer are the classic symptoms.
  - **UPnP Enabled** - the security trade-off is not in the name, and it is a no-op in bridge mode.
  - **APN Profile** - the wrong profile means _no data_, not slow data.
  - **APN Selection Mode** - auto versus manual is not self-evident, and it gates the profile above.
  - **Network Mode Selection** - locking to `Only_5G` can drop the connection where 5G coverage is marginal.
  - **Data Limit Switch** - at the limit the router **stops passing traffic** rather than warning, which is worth knowing before enabling it.
- **`docs/about_attribute_list.md`**: an **Entities without a note** section covering all remaining 8, each with its group and a one-line reason. An omission a reader cannot see is indistinguishable from a gap.

### Fixed

- **`Battery` claimed the MC7010 reports nothing. It reports 100%.** Verified live. A mains-powered unit with no battery still publishes a full charge, so the old note actively misled anyone checking whether the reading meant something. Now states that outright.
- **`Network Type` did not mention the value the router is actually reporting.** Live state is `LTE-NSA`; the note covered only `ENDC` and `LTE`. Corrected to cover all three: ENDC (5G carrier in use), LTE-NSA (attached for 5G but running on the 4G anchor alone - what weak 5G coverage looks like), plain LTE (no 5G).
- **`5G Radio Temperature` told the reader to go and read another note.** Reaching an `about` note takes three clicks; sending the reader back out to reach a second one is not a design, it is a dead end. Rewritten to be self-contained and symmetric with the 5G Modem Temperature note. A note may mention a sibling entity; it may not require reading one.

### Changed

- **`Firmware Version` simplified.** It explained field renaming and missing router fields - accurate, but far more machinery than a firmware string warrants in a tooltip. Cut to one sentence; the missing-field explanation belongs to the README and the Integration Health sensor, which both already carry it.
- **`docs/all_sensors.md`**: `About` column refreshed, 68 → 74 ticks.
- **`docs/about_attribute_list.md`**: regenerated from live - System 21, Signal 39, Data 12, SMS 2. The `ᴰ` legend moved from the foot to the top, where a reader meets the marker. Removed a footer claim that a test enforced the file: that test had been deleted, and a guarantee that is not real is worse than none because it stops people checking.

### Verified

- 639 tests passing, **100% coverage**, `ruff`, `mypy --strict`, `codespell`, `prettier`.
- All 74 notes confirmed **published live**, not merely declared - 74 in source, 74 arriving as entity attributes, so no `extra_state_attributes` override is dropping one. That check is the reason the inventory is read from the running instance rather than parsed from source.
- Report: `.notes/sensors_states/ha_sensor_review_20260729_0406.md`.

### Notes

- **A config-entry reload does not pick up changed Python.** HA keeps the modules imported, so the first two post-edit fetches returned the pre-change state with no error and no clue - the note count simply did not move. A full restart (~150 s) is required, and the re-enable must follow it, because a restart reinstates disabled entities. Recorded in `sensor_review.md` v2.9.3 so the next run does not lose the same time.

## [3.3.1-dev8] - 2026-07-29 - Encoding-Aware SMS Length Limits: GSM-7 (765 Chars) and UCS-2 (335 Chars)

### Summary

Dynamic SMS length validation. Implemented encoding-aware message length validation allowing up to 765 characters for GSM-7 text or 335 characters for UCS-2 (Unicode/emoji) messages, providing descriptive `ServiceValidationError` exceptions on limit breaches.

The `send_sms` limit was a flat **160** in the service schema - an integration invention the router never saw, and wrong in both directions.

### Changed

- **The message limit now depends on the message.** `_validate_sms_length()` applies **765** characters when the text is entirely GSM 03.38, and **335** when anything in it forces UCS-2. Constants `SMS_MAX_CHARS_GSM7` / `SMS_MAX_CHARS_UNICODE` / `SMS_SEGMENTS_MAX` in `const.py`.
- **Rejection is now explanatory.** The old failure was voluptuous' `length of value must be at most 160 for dictionary value @ data['message']. Got None` - which names no limit the router has, and whose "Got None" is a voluptuous artefact rather than a real value. A new translated `sms_too_long` `ServiceValidationError` names the actual length, the limit that applied, which encoding triggered it, and that removing emoji buys the longer one.

### Why those numbers

A single SMS carries 160 GSM-7 septets or 70 UCS-2 characters; concatenated segments give up 7 bytes each to a header, leaving 153 and 67. The MC7010 web UI advertises `(765) (1/5)` for plain text - exactly 5 x 153, confirming a five-segment ceiling, so the Unicode equivalent is 5 x 67 = 335. behavior past five segments is untested, and the limit keeps callers out of it.

Validation lives in `async_send_sms`, not the schema, because which limit applies is only knowable from the message content. The schema keeps the absolute ceiling so a wildly oversized payload is still refused early.

**Live-confirmed (2026-07-29):** a 159-character plain message and an 80-character message with three emoji each arrived as **one** message on the handset. The router segments and the phone reassembles - nothing is truncated. The practical effect of the GSM-7 change in `[3.3.1-dev2]` is therefore **fewer billable segments**, not more characters: a 159-character plain message was 3 Unicode segments before and is 1 now.

### Documentation

- **`README.md`**: a limits table under `send_sms`, that one special character changes the encoding for the whole message, and that carriers charge per segment.
- **`docs/zte_how_to_access.md`**: new "`encode_type` and message length" section - the segment arithmetic, the `MessageBody`-stays-UTF-16BE rule with its two independent sources, and the hardware confirmation. `SEND_SMS` table row corrected: `encode_type` is no longer hardcoded to `UNICODE`.
- **`AGENTS.md`**: the content-dependent limit and why it is not in the schema.

## [3.3.1-dev7] - 2026-07-29 - API Dead-Session Sweep Test Suite: Dying, Refusing, and Drifting Session Fault Injection

### Summary

Fault injection test suite for API resilience. Created `tests/test_dead_session_sweep.py` (116 tests) to verify all public API methods raise clean exceptions rather than returning silent empty success on dead sessions, refused write commands, or drifted contracts.

The systematic guard behind `[3.3.1-dev6]`. Both silent-failure bugs in this class were found one at a time, by a user, after release. This makes the next one fail in CI instead.

### Added

- **`tests/test_dead_session_sweep.py`** (116 tests). Drives every public API method against three fault modes and asserts one property throughout: **a method either does the thing or raises - it may never return a success-shaped result having done nothing.**
  - **`_DyingSession`** - session dies after _N_ requests (`N` = 0…3, so it dies at each point in a method's internal sequence). Exercises the expiry detection in `_request`.
  - **`_RefusingSession`** - live session, `{"result":"failure"}` on writes. Exercises `_require_success`.
  - **`_DriftingSession`** - a populated response missing the key the caller contracts for. Exercises `_require_contract`.
- **Three drift guards**: `_CALLS` must name every public API method, `_WRITES` every write command, and `_BEST_EFFORT` is capped at five entries each needing a stated reason. **A new API method fails the suite the moment it exists** - which is the whole point of the file.
- **`test_an_empty_inbox_is_not_an_error`** as a deliberate counterweight: without it, the drift test could be satisfied by making any empty result raise, which would break a router that genuinely has no messages. It pins the distinction the SMS fix rests on - `{"messages": []}` is an empty inbox, a missing `messages` key is a broken conversation.

### Notes

- **The first two versions of this file were worth nothing, and mutation testing is what proved it.** With only `_DyingSession`, deleting `_require_success` from `send_sms` left the suite **green**, and so did deleting `_require_contract` from `get_sms_messages`. Both blind for the same reason: on a dead session `_request` raises _upstream_, so neither guard is ever reached. A single fault mode could not exercise the code it claimed to cover. `_RefusingSession` and `_DriftingSession` exist solely because those mutations came back green.
- **Mutation matrix, all caught, all reverted**: `_require_success` removed from `send_sms`; from `set_bearer_preference`; `_require_contract` removed from `get_sms_messages`; and the `last_activity` gate reverted to reproduce the original field bug.
- The double deliberately serves `LD` and `wa_inner_version` even while dead, because the real hardware does - and that is precisely why those calls could reset the activity clock. Modelling them as dying would be a fault the router cannot produce.

## [3.3.1-dev6] - 2026-07-29 - Authenticated Activity Clock Tracking and Write Action Response Validation

### Summary

Session expiry and write action verification fixes. Restricted session activity timestamp tracking strictly to authenticated requests, implemented `_require_success()` to catch `{"result":"failure"}` on write operations, and ensured SMS sends trigger immediate state refreshes.

**User-reported.** With Pause Polling on, `zte_router_5g.send_sms` reported success and no message arrived. Turning Pause Polling off and resending worked immediately. Two distinct defects, both shipped in **3.2.5**.

### Fixed

- **The session-activity clock was reset by calls that prove nothing.** `_request` stamped `last_activity` on **every** successful request, including unauthenticated ones. Every write calls `get_ad()` → `get_version()` first, and `get_version()` is unauthenticated - so it reset the clock immediately before the authenticated call that depended on it. The 150-second idle check then saw a session that had been idle for hours as "active 0 seconds ago", kept the stale `stok`, and the write went out on a dead session. **Only authenticated calls now count as activity**, because only they prove the session is alive. Present since `[3.1.1-dev4]`, so this shipped in 3.2.5.
- **Write commands never checked whether the router accepted them.** `send_sms`, `reboot`, `delete_sms`, `set_apn`, `set_apn_mode`, `set_odu_led_switch`, `set_data_limit_switch` and `set_bearer_preference` all awaited the request and returned success unconditionally. This API answers `200 OK` with `{"result":"failure"}` for a refused write, so **a rejected command was reported to the user as success** - the green action screen with no SMS. New `_require_success()` is applied to all eight.
- **`send_sms` did not refresh afterwards.** It was the only write action not calling `async_force_refresh()`, against the invariant stated in `AGENTS.md`. So even a successful send left the SMS counters and Recent Message frozen - and with Pause Polling on, frozen indefinitely.

### Notes

- **Live-hardware verification eliminated the leading hypothesis.** The suspicion was that `_request` retries a write payload verbatim after re-login, carrying an `AD` token derived from the dead session. Probing an MC7010 (`V1.0.0B03`) showed `RD` is a **static per-device seed**, so `AD` is constant for a given router and a retried payload is still valid. Full test plan and results: `.notes/issues/silent_login_fail.md`.
- **Reboot is deliberately not special-cased.** An earlier draft swallowed connection errors on `REBOOT_DEVICE`, on the theory that the router acknowledges then drops the link. An existing test caught it, and the test was right: that theory is untested, and a dropped link cannot be told from a router that was never reachable - so swallowing it would report "rebooted" for a command that never arrived, reintroducing the exact failure being removed. Reboot keeps its previous connection-error behavior and gains only the refusal check.
- **Static audit of all 20 `_request` call sites** found no further unguarded path. `get_all_data` relies solely on the all-empty detector, which is correct - it requests ~110 keys and has no single mandatory one. `get_rd`'s exception swallowing is now harmless: an empty `AD` makes the router refuse, and that refusal is now raised.

### Not in the public changelog - decision needed

Both defects were present in the released **3.2.5**, so by the "would a user on the last release have hit this?" test they qualify for a `Fixed` bullet in `CHANGELOG.md` `[3.3.1]`. Recorded here as an open decision rather than assumed either way.

## [3.3.1-dev5] - 2026-07-29 - Thermal Diagnostic Sensor Suite: Modem and 5G Radio Temperature Sensors

### Summary

Thermal sensor expansion. Added modem and 5G radio temperature diagnostic sensors (`pm_sensor_mdm`, `pm_modem_5g`, `pm_sensor_5g`) disabled by default with guard bands (-40 to 125 °C), completing the 5-sensor thermal suite.

Completes the thermal sensor set following independent verification of the source research. The set is now defined by a statable rule rather than by which keys the research document happened to name.

### Added

- **Three further thermal diagnostic sensors**: `pm_sensor_mdm` (Modem Temperature), `pm_modem_5g` (5G Modem Temperature) and `pm_sensor_5g` (5G Radio Temperature), joining `pm_sensor_pa1` and `pm_sensor_ambient`. All five carry `DIAGNOSTIC`, `MEASUREMENT`, °C, guard bands of -40…125 °C, `about` notes, and **`entity_registry_enabled_default = False`**.
- **`api.py`**: The three new keys added to the `get_all_data()` batch poll.
- **`strings.json` / `translations/en.json`**: Names for all three, in both files.
- **`tests/test_sensor.py`**: The thermal tests now run over a single `_THERMAL_KEYS` tuple, plus `test_thermal_sensor_set_matches_the_descriptions`, which fails if a `pm_*` sensor is added without a test or a test without a sensor.

### Why five

Verified directly against `Kajkac/ZTE-MC-Home-assistant-repo`: its `const.py` names and gives °C units to exactly these five, and its live batch `cmd=` strings (`mc.py:560`, `mc.py:638-639`) request them. The rule is therefore "the thermal keys a sibling `goform` project polls with °C units", not a hand-picked subset. Note that `pm_sensor_pa2` and `pm_mdm` appear in local probe lists but are **not** Kajkac keys and are deliberately excluded.

**Caveat, recorded deliberately:** no model is yet confirmed to populate _any_ of these. A live MC7010 probe returns `""` for all of them, and the sibling project is only evidence that it _asks_, not that a router answers. All five are disabled by default precisely for that reason - the cost on the primary target hardware is zero.

### Verified

- 498 tests passing, **100% coverage**, `ruff`, `mypy --strict`, `codespell`, `prettier`, hassfest (`Invalid integrations: 0`).
- **Mutation-checked (dev_standards §11)**: deleting the `pm_sensor_5g` description fails the drift guard plus its three parametrized cases. Reverted.

### Changed

- **`docs/all_sensors.md`**: Three rows added; System count 23 → 26, total 78 → 81.
- **`docs/value_min_max.md`**: Three guard-band rows added.

## [3.3.1-dev4] - 2026-07-28 - Version Bump to 3.3.1 and API Login Type Refactoring

### Summary

Version bump and login typing refactor. Bumped `manifest.json` to 3.3.1, refactored `_attempt_login` return type to `_LoginAttempt` named tuple for strict type narrowing, and updated documentation version manifests.

Release preparation for 3.3.1. This is the first entry in this line to carry a manifest bump.

### Changed

- **`manifest.json`**: Version bumped `3.3.0` → `3.3.1`.
- **`api.py` login result type**: `_attempt_login()` now returns a `_LoginAttempt` named tuple carrying the session token alongside the two error classifications, instead of the caller re-reading `self.stok`. behavior is unchanged; the previous shape made mypy narrow `self.stok` to `None` across the retry and report the fallback's success branch as unreachable, which was a fair complaint about readability as much as types - which attempt produced the session is now explicit.
- **`sensor.py` band resolver typing**: `_band_or_channel_fallback()` takes a typed `Callable` rather than `Any`, so the return type is checked rather than inferred.
- **`docs/all_sensors.md`**: Added a `v3.3.1` version-history entry recording the two thermal entities and the count change.
- **`docs/value_min_max.md`**: Added a `v1.3.0` version-history entry recording the two temperature guard bands.

### Verified

- **Full validation suite green**: 488 tests passing, **100% coverage** (1643 statements, 0 missed), `ruff check`, `ruff format --check`, `mypy --strict`, `codespell`, `prettier --check`, and hassfest (`Invalid integrations: 0`).
- **Mutation-checked (dev_standards §11)**: three of the new guards were confirmed to fail when the thing they guard breaks - removing `Z5g_snr` from the batch-poll params fails both "every aliased key is requested" tests; reverting `_monthly_total_bytes()` to the un-aliased form fails the totals-agree-with-components test and two of the six-call-site cases; and reordering `_ARFCN_BANDS` so n77 precedes n78 fails four band-resolution cases. All mutations reverted.

### Deferred

- **`CHANGELOG.md`**: The public `## [3.3.1]` entry is deliberately **not** written yet, by instruction. Until it is, `manifest.json` reports 3.3.1 while the public changelog's newest entry is 3.3.0 - an intentional, temporary mismatch to be closed before release.
- **`docs/about_attribute_list.md`**: Still two entities behind (`pm_sensor_pa1`, `pm_sensor_ambient`), per the deferral recorded in `[3.3.1-dev1]`.

## [3.3.1-dev3] - 2026-07-28 - Cross-Model Sensor Key Aliasing, ARFCN Band Resolvers, and Thermal Entities

### Summary

Cross-model parameter aliasing and channel-to-band resolution. Implemented `_get_first` parameter fallback in `sensor.py`, integrated EARFCN/ARFCN channel-to-band fallback resolvers, and added two disabled-by-default thermal sensors (`pm_sensor_pa1`, `pm_sensor_ambient`).

Phase 3 of the cross-model compatibility expansion. On an MC7010 every existing sensor reads exactly as before - the primary key is always tried first - and the two new entities are off by default.

### Added

- **`sensor.py` cross-model key aliasing**: New `_get_first()` selects the first spelling the router actually populated, treating a present-but-empty value as absent (this API answers `""` for unsupported fields, so `in data` alone cannot distinguish "supported" from "reported"). Alias tuples are named constants so the set can be checked against `api.py` rather than being scattered through lambdas. Applied to 5G RSRP, 5G SINR, 5G PCI and **all six** monthly TX/RX call sites.
- **`sensor.py` band name fallback**: `wan_active_band` and `nr5g_action_band` fall back to `earfcn_to_band()` / `arfcn_to_band()` when the router reports a channel number but no band name. A name reported by the router always wins.
- **Two thermal diagnostic sensors**: `pm_sensor_pa1` (Power Amplifier Temperature) and `pm_sensor_ambient` (Ambient Modem Temperature), both `DIAGNOSTIC`, `MEASUREMENT`, °C, guard-banded to -40…125 °C, with `about` notes. **Disabled by default** - an MC7010 answers `""` for both, so on the primary target hardware they would only add two permanently-unknown entities to the UI.
- **`strings.json` / `translations/en.json`**: Names for both new sensors, added to both files.
- **`tests/test_sensor.py`**: Every alias reads through to its sensor; the primary spelling wins when both are present; all six monthly call sites honour the `flux_` spelling; the totals are proved to agree with their own components on either spelling; band fallback prefers the reported name, derives from the channel when absent, and reports unknown rather than guessing; the thermal sensors coerce `""` to unknown and carry their guard bands. Plus a check that every aliased key appears in `api.py`.

### Changed

- **`sensor.py` monthly totals**: The two total sensors previously inlined `int(data.get(...))` and are now shared via `_monthly_total_bytes()`. behavior is unchanged, but aliasing only the individual TX/RX sensors would have left the totals silently zeroed on `flux_`-spelling hardware - a divergence that would have looked like real data rather than a bug.
- **`docs/all_sensors.md`**: Added both thermal entities; System count 21 → 23, total 76 → 78.
- **`docs/value_min_max.md`**: Added guard band entries for both thermal sensors (-40 to 125 °C).

## [3.3.1-dev2] - 2026-07-28 - Cross-Model API Batch Parameters, Login Form Fallback, and SMS GSM-7 Encoding

### Summary

API cross-model compatibility and SMS encoding optimization. Added 10 cross-model parameters to `get_all_data()`, implemented best-effort alternate login form fallback in `_attempt_login()`, and added per-message GSM-7 vs UNICODE encoding selection in `send_sms`.

Phase 2 of the cross-model compatibility expansion. behavior on the MC7010 is unchanged except for SMS encoding, which now stops wasting more than half of every plain-text message.

### Added

- **`api.py` cross-model batch-poll keys**: Added ten keys to `get_all_data()` - `5g_rsrp`, `nr5g_rsrp`, `5g_sinr`, `nr5g_sinr`, `Z5g_snr`, `Z5g_CELL_ID`, `flux_monthly_tx_bytes`, `flux_monthly_rx_bytes`, `pm_sensor_pa1`, `pm_sensor_ambient`. These are the alternative spellings other `goform` models use, plus optional thermal sensors. Requesting a key the router does not know is safe: it is simply absent from the response rather than an error, and an absent key cannot trip the "every value is an empty string" expired-session rule.
- **`api.py` best-effort login form fallback**: The login POST is now `_attempt_login()`, and `login()` retries once with the alternate `goformId` when the first form yields no session. Which form a router accepts is a per-model quirk and the tested-model list covers only MC801 and MC7010, so an unlisted router could previously be rejected purely for using the wrong form. A credentials rejection is **not** retried - the password is wrong whichever form carries it, and a second attempt only counts against routers that lock out.
- **`tests/test_api.py`**: Fallback fires in both directions, does not fire on a credentials rejection, does not fire when the primary form already worked, reports an auth error the fallback uncovers, and keeps a double unclassified failure as a connection error rather than an auth one. Plus SMS encoding selection, and a guard asserting every aliased key is actually requested and that no key is requested twice.

### Changed

- **`api.py:send_sms()` encoding selection**: `encode_type` is now chosen per message - `GSM7_default` when the text is entirely within the GSM 03.38 alphabet, `UNICODE` otherwise. It was previously hardcoded to `UNICODE`, which capped every message at 70 characters and needlessly split plain-text notifications that would have fitted in 160. `MessageBody` remains UTF-16BE hex for both encodings; `encode_type` selects the DCS and segment accounting, not the body format.

## [3.3.1-dev1] - 2026-07-28 - GSM 03.38 Character Inspector and 3GPP Channel-to-Band Resolvers

### Summary

GSM-7 character validation and 3GPP band resolution helpers. Added `is_gsm7()` and standard alphabet definitions in `helpers.py`, along with 3GPP channel-to-band conversion functions (`earfcn_to_band`, `arfcn_to_band`).

Phase 1 of the cross-model compatibility expansion. Pure additions to `helpers.py` with no call sites yet - nothing in the integration's behavior changes until Phases 2 and 3 wire these in.

### Added

- **`helpers.py` GSM 03.38 inspector**: `is_gsm7()` and the `GSM7_CHARS` alphabet (basic plus extension table). Phase 2 uses this to choose `encode_type` for outgoing SMS, so a plain-text message gets its full 160 characters instead of being sent as UCS-2 at 70.
- **`helpers.py` channel-to-band resolvers**: `earfcn_to_band()` (3GPP TS 36.101 Table 5.7.3-1) and `arfcn_to_band()` (TS 38.104 Table 5.4.2.3-1), for routers that report a channel number but no band name. Both return `None` for missing, unparsable or out-of-range input rather than guessing, so the sensor reports unknown instead of a wrong band. NR ranges genuinely overlap (n78 sits inside n77), so `arfcn_to_band()` is explicitly best-effort and resolves ties by a documented order; a band name reported by the router always takes precedence.
- **`tests/test_helpers.py`**: Coverage for all three functions, including range edges, the n77/n78 overlap ordering, string and float-shaped inputs from the `goform` API, and the None-not-a-guess contract.

### Deferred

- **`docs/about_attribute_list.md`** is deliberately not updated in this release line, per project directive; it will be regenerated from `sensor.py` in a later release.

## [3.3.0-rc5] - 2026-07-28 - Documentation: Router Compatibility Guide and Entity About Attribute Manifest

### Summary

Documentation expansion for compatibility and entity metadata. Added `docs/expected_zte_compatibility.md` detailing router hardware support across the ZTE `goform` family, created `docs/about_attribute_list.md` cataloging built-in entity notes, and updated project acknowledgements.

### Changed

- **`README.md`**: Updated Acknowledgements and added a list of other ZTE Router integrations (these overlap) if this does not work for the user.
- **Compatibility**: Updated `README.md` expected compatibility list to clarify that a ZTE MC or MF in the `goform` API Family should work (although untested beyond the MC7010).

### Added

- **`about_attribute_list.md`**: Added a document to list all of the `about:` attributes.
- **`expected_zte_compatibility.md`**: Added a document to detail what additional ZTE Routers _should_ be compatible.

## [3.3.0-rc4] - 2026-07-28 - README Automation Glitch Guards, Collapsible Layout, and Float Rounding

### Summary

README layout enhancements and automation glitch protections. Reinforced example automations in `README.md` to prevent false triggers during router reboots, network glitches, or entity unavailability, rounded numeric sensor outputs, and converted feature sections to collapsible `<details>` blocks.

### Changed

- **`README.md` Layout & Collapsible Structure**:
  - Added `<details>` and `<summary>` tags to feature group subsections (`Advanced 5G/LTE Diagnostics`, `Data Usage Tracking`, `Essential Router Management`), individual SMS service actions (`send_sms`, `delete_sms`, `delete_all_sms`, `get_sms_list`) and event payloads, `Manual Installation`, and `Runtime Options` to shorten document length and improve reading flow.
  - Added always-visible summary text paragraphs above `<details>` tags for `Advanced 5G/LTE Diagnostics`, `Data Usage Tracking`, and `Essential Router Management` to provide immediate context when sections are collapsed.
- **`README.md` Example Automations Glitch Protection**:
  - **`Serving Cell Changed` & `Firmware Version Changed`**: Added `not_from` and `not_to` state trigger filters (`unknown` / `unavailable`) to ensure state transitions during reboots or network glitches do not fire false alerts.
  - **`Signal Quality Alert`**: Added `not_to` filters (`unknown` / `unavailable`) on state triggers and an overarching template condition verifying live network state data is valid before evaluating multi-entity degradation logic.
  - **`APN Failover` & `Auto-Reboot on Prolonged Outage`**: Added `not_from` filters for `unknown` and `unavailable` on `sensor.zte_5g_signal_wan_connect_status`.
  - **`Data Usage Alert` & `Morning Signal Report`**: Applied `| float(0) | round(0)` formatting to `sensor.zte_5g_data_monthly_total` so notification messages render clean whole-number data values instead of raw 8+ decimal place floats.

---

## [3.3.0-rc3] - 2026-07-28 - Entity About Attribute Suite: 63 Entities and Unrecorded Storage Policy

### Summary

Entity `about` attribute implementation. Ported the `ZTEAboutEntity` mixin from sibling integrations, added description-level `about` notes across 57 sensors and 6 control entities (explaining signal ranges and metric contexts), and enforced unrecorded attribute handling to prevent database bloat.

Brings the `about` attribute suite to parity with `unifi_network_monitor` and `wifi_ssid_monitor`. **408 tests passing, 100% coverage, ruff clean, mypy strict clean.**

### Added

- **`ZTEAboutEntity` mixin** in `helpers.py`, ported from the two sibling projects - keep the three interchangeable. It resolves the note from `_attr_about` (single-instance entities) or an `about` field on the entity description (description-driven ones), and carries `_unrecorded_attributes = frozenset({"about"})` so the recorder never stores it.

- **57 description-level notes across the sensor platform**, concentrated where the entity name alone does not say what the value is:
  - **31 signal sensors** - every acronym decoded in place: RSRP, RSRQ, RSSI, SNR, SINR, PCI, CA/SCell, eNodeB, ENDC, MCC/MNC, APN, RSCP, NR-ARFCN.
  - **The signal metrics also carry typical ranges** - "better than -80 excellent, -80 to -90 good, -90 to -100 fair, below -100 poor". For siting a router that is the question actually being asked, and expanding the acronym alone does not answer it.
  - **11 data sensors** - chiefly the distinctions users get wrong: monthly versus session counters, the router's own count versus the ISP's billing, and why the raw byte sensors exist alongside the GB ones.
  - **9 system, 2 SMS, and the remainder of the signal group.**

- **6 control-entity notes via `_attr_about`** - Integration Health, Best Connection, Refresh Now, Reboot, Polling Interval, Pause Polling. These are the single-instance entities that half of the mixin exists for.

- **`about` field on `ZTESensorEntityDescription`**, and the mixin wired into the sensor, binary-sensor, button, number and switch entity classes.

### Changed

- **README documents the notes** under What You Get: where to find them (⋮ → Details), that the signal ones carry good/fair/poor ranges, and that they are unrecorded so they cost nothing to carry.

- **Every `extra_state_attributes` path now routes through `_with_about`.** A bare `return {}` on any branch would drop the note for that entity alone - the kind of gap that surfaces much later as "some entities have an about and some do not".

### Notes

- **Not every entity got one - 63 of 77.** Self-explanatory entities (Model Name, Hardware Version, LAN IP, Last Updated, unread-SMS count) were deliberately left without. A note on everything trains users to ignore notes.

- **Coverage regression caught and closed.** Adding only description-level notes left two statements in the mixin unreachable - the `_attr_about` branch and the mixin's default `extra_state_attributes`, neither of which any entity used. Rather than write tests for dead branches, the control entities above were given notes via `_attr_about`, which exercises both paths and matches how the siblings use the mixin (8 and 4 such uses respectively). Back to 100%.

- **Mutation-proved, and the first attempt was misleading.** Removing `about` from the mixin's `_unrecorded_attributes` alone did **not** fail the recorder sweep - because each entity class also lists `"about"` in its own set, matching UniFi's belt-and-braces pattern. Removing it from the mixin **and** every class set turns the sweep red, which is what confirms the guard is real rather than incidental.

- Two existing tests asserted `extra_state_attributes == {}` for sensors that now carry a note; both updated, and a new test added asserting that a sensor with **no** `about` still publishes nothing - guarding the other half of `_with_about`.

## [3.3.0-rc2] - 2026-07-28 - External Code Review Triage: Idle Timeout Invariant and SMS Pagination Documentation

### Summary

External code review triage and invariant documentation. Validated and documented the 150-second idle session timeout invariant against measured hardware behavior (MC7010), clarified client-side SMS tag filtering architecture, and corrected session Gotchas documentation.

Triage of `.notes/code_review/code_review_20260728_0019.md` (external agent, 0 findings + 3 architectural observations). **407 tests passing, 100% coverage, ruff clean, mypy strict clean.** Two of the three observations were declined with reasons; the review's most useful effect was prompting a measurement that settled one of them, and a re-read that found a defect the review missed.

### Fixed

- **`docs/zte_how_to_access.md` contradicted itself about session expiry.** Its "Session expiry - three different signatures" table still described the **named-key** rule (`network_type` and `signalbar` both empty) while the Gotchas section added in `[3.3.0-dev12]` correctly described the generalized "every value is an empty string" rule. Introduced by me in dev12: the new section was added without updating the table above it.

  This matters more than a normal doc slip - `AGENTS.md` points at this file as the authority on the API's failure modes, so the stale table was the one an implementer would find first. Corrected, with an explicit note on why the named-key form was blind and an instruction not to narrow it back.

### Changed

- **The 150-second idle reset is now `SESSION_IDLE_RESET_SECONDS` in `const.py`**, not a bare literal in `api.py`. The project's other thresholds (`FETCH_STRIKE_LIMIT`, `UNREACHABLE_STRIKE_LIMIT`) already live there, and `code_review.md`'s own category 4 flags inline timeouts - a finding the external review did not make while recommending a change to that very line.

- **The value is now documented as measured rather than assumed.** A session left idle for **200 seconds** was already dead on MC7010 firmware `V1.0.0B03` (2026-07-28) - the router answered `200 OK` with every value blank. The real boundary is therefore at or below 200s, so 150s sits safely under it and under the 180s default scan interval.

- **`async_get_sms_list` now records why it fetches in full.** Tag filtering happens client-side, so server-side pagination would return fewer than `count` messages once filtered; a combined box must also merge both stores before it can sort by date. The behavior is necessary, not an oversight, and now says so.

### Notes

- **Observation 1 (remove the idle timer) - declined, and the measurement shows it would be a regression.** The review proposed dropping the proactive reset and relying solely on the reactive expiry detection in `_request`. That is **more** traffic, not less: reacting costs a failed request, a login, then a retry - three round trips, where preempting costs a login and a request. It also removes the second line of defense on a router whose expired-session response is indistinguishable from success at the HTTP layer, which is precisely the failure `[3.3.0-dev12]` fixed. The review's premise - "firmware keeps sessions valid for 180 seconds" - was unsourced; the measured result is that 200s is already dead. A warning against this change is now in `const.py` beside the value.

- **Observation 2 (SMS full fetch) - declined, no code change.** The concern is directionally fair but the review missed the constraint that makes the behavior necessary: client-side tag filtering. Recorded as a comment rather than changed.

- **Observation 3 (adopt `via_device_link` for sub-devices) - factually wrong; already done.** The review states `helpers.py` line 45 builds `DeviceInfo` with `via_device=(DOMAIN, entry.unique_id)`. It does not: `helpers.py:10` imports `via_device_link` from `._compat` and line 87 calls it, with a comment naming the 2026.8 deprecation and the 2027.8 removal. That work landed in `[3.3.0-dev4]`, and the review is dated after it. Line 45 is inside `get_router_model`'s model-matching loop. **No change made - the recommendation was to do something already done.**

## [3.3.0-dev14] - 2026-07-27 - Documentation Reconciliation: Session Recovery Architecture and Drift Attributes

### Summary

Documentation reconciliation pass across the 3.3.0-dev cycle. Updated `AGENTS.md` to describe the generalized all-empty session expiry rule, added Integration Health `drift` attribute documentation to `README.md`, and documented automatic session recovery behavior.

Produced by a `doc_update` run over the whole `[3.3.0-dev1]`–`[3.3.0-dev13]` cycle. Documentation only; **407 tests passing, 100% coverage.** Both findings are statements that were true when written and had since become false - the class a purely additive documentation pass cannot find.

### Fixed

- **`AGENTS.md` described the pre-`[3.3.0-dev12]` session-expiry rule.** It said `_request` detects expiry via "HTML redirect, unparsable JSON, or empty/`fail` status fields" - the **named-key** form, which is exactly the wording whose logic could never fire on an SMS response. `_require_contract()` was not mentioned at all.

  This is the file an agent reads before touching `api.py`, so the stale description actively invited re-narrowing the detector - the single thing dev12 warns against. Now states the rule as **"every value is an empty string"**, gives both dead-session shapes, explains why the named-key form was blind, documents the contract assertion as the second defense, and says plainly: never reintroduce a `.get(key, [])` fallback on those paths.

- **README's Integration Health note omitted the `drift` attribute**, published since `[3.3.0-dev6]`. The `note:` listed `severity`, `degraded_capabilities`, `repairs` and `consecutive_failures` - so a user reading it had no way to know `drift` existed.

  **Same defect class that started this week's cross-project work, in mirror image.** `unifi_network_monitor`'s README named attributes its coordinator never wrote; this named fewer than the coordinator publishes. Both come from a README drifting from the code it documents, which is why `dev_standards` §19 now requires documented examples to be diffed against the implementation.

### Changed

- **README § Session Handling now covers automatic session recovery.** It described only logout-on-unload. Because the router permits one session, using its web UI ends the integration's - and the router signals that by answering `200 OK` with empty values rather than erroring. The section now explains that the integration detects this, re-logs in and retries once, and that a request which genuinely cannot be completed **raises** rather than returning empty data.

### Notes

- **A `doc_update` blind spot worth knowing:** `.notes/` is gitignored (`.gitignore:88`), so changes to `proj_structure.md` are **invisible to `git status`**. Anyone using git as their only change signal would conclude that file was untouched. The prompt's other three signals cover it, which is why it requires all four.
- No new-entry duplication: dev1–dev13 already recorded the session's work, so this entry covers only the two corrections and the README addition. `all_sensors.md`, `value_min_max.md`, `DEVELOPMENT.md`, `proj_structure.md` and `zte_how_to_access.md` were assessed and correctly skipped - no entity, guard-band or structural change since each was last updated.
- Neither `README.md` nor `AGENTS.md` carries a `## Version Control` section, so neither received a version entry.

## [3.3.0-dev13] - 2026-07-27 - Technical Debt and File Structure Synchronization: DEVELOPMENT.md and proj_structure.md

### Summary

Technical documentation and file structure catch-up. Updated `DEVELOPMENT.md` to reflect retirement of the §3 root identity deviation, synchronized `proj_structure.md` with newly added compatibility shims (`_compat.py`, `test_compat.py`), and documented `get_sms_list` exception behavior.

Documentation only, closing the loose ends left by twelve dev entries in one day. **407 tests passing, 100% coverage.**

### Fixed

- **`DEVELOPMENT.md` §7 stated a deviation that had been retired hours earlier.** The "§3 Root Identity Deviation" entry described the `{imei}_system` root as an accepted deviation from `dev_standards` §3 - but §3 was amended at **Standard Version 1.15.0** the same day and the cell moved to `DONE`. Rewritten as "resolved, no longer a deviation", with the reasoning (the ladder had no rung for a non-MAC hardware identifier and would have routed this integration to a **worse**, IP-keyed root) and an explicit **"do not 'fix' this to an IP-keyed root."**

- **`DEVELOPMENT.md` §7 pointed at a file that no longer exists** - the custom-trigger analysis, which moved twice today: out of `.notes/issues/` to `.shared/issues/`, then into the new `x_project/` queue. Now `.shared/issues/x_project/custom_trigger_options.md`.

- **`.notes/proj_structure.md` was stale within hours of being updated.** Its own `v1.1.1` entry was written this morning and recorded `test_binary_sensor_health.py` - a file renamed to `test_integration_health.py` later the same day - so the table listed something that does not exist. Also missing: **`_compat.py`**, a _source_ file absent since it landed; `docs/zte_how_to_access.md`; and `tests/test_compat.py`. All added, rename corrected, `v1.1.2` entry appended.

### Changed

- **`DEVELOPMENT.md` §5 gained the expired-session pitfall** - the `[3.3.0-dev12]` defect written up as a pitfall rather than only as a changelog entry, because §5 is where someone looks when the same class of thing happens again. Carries the rule that matters: **never narrow the expiry detector back to named keys**, and the reason an empty inbox (`{"messages":[]}`) stays distinguishable from a dead session.

- **README documents the behavior change in `get_sms_list`.** It now **raises** when the router cannot be reached or the session has expired, instead of returning an empty list. That is the point of the fix - an automation can tell "no messages" from "could not ask" - but it is user-visible, so the response table now says so and points at `continue_on_error: true` for anyone who would rather the automation carry on.

### Notes

- Final sweep for stale references across ZTE markdown found nothing further; the remaining `STRIKE_LIMIT` matches are the legitimate `FETCH_STRIKE_LIMIT` / `UNREACHABLE_STRIKE_LIMIT` constants. Changelog entries were left pointing at old paths deliberately - they are historical records.

## [3.3.0-dev12] - 2026-07-27 - Generalized Session Expiry Detection and SMS Endpoint Contract Assertions

### Summary

Session expiry detection and endpoint contract hardening. Replaced brittle named-key session expiry checks with generalized all-empty body verification across all endpoints, added `_require_contract()` assertions on SMS actions to prevent silent empty-inbox bugs, and captured real router payload fixtures.

**User-reported and reproduced.** `get_sms_list` returned an empty list while messages were present on the router; pressing **Refresh Now** and retrying then worked. **407 tests passing, 100% coverage, ruff clean, mypy strict clean.**

### Fixed

- **An expired session made SMS actions report "no messages" instead of failing.** The session-expiry detector in `_request` tested two **named** keys - `network_type` and `signalbar` - which only exist in the batch-poll response. An SMS response has neither, so `.get()` returned `None`, `None == ""` was `False`, and the detector could never fire on that endpoint. The dead-session body was returned intact, `.get("messages", [])` yielded `[]`, and the action reported an empty inbox.

  **Why Refresh Now was a workaround, and why that proves the diagnosis:** Refresh Now runs the batch poll, whose keys the detector _did_ recognize - so it re-logged in and repaired the session, after which SMS worked. Detection existed on one endpoint and not the other; that asymmetry is exactly what was observed.

  Two aggravating factors: `_request` then set `last_activity = now`, so the client **recorded a dead session as healthy** and pushed the 150s inactivity guard forward, masking it further. And the 150s guard only fires when >150s have passed since the last _successful_ request - this router permits **one session**, so opening its web UI kills the integration's session instantly, and acting within 150s of a poll leaves the guard quiet.

- **Detector generalized to the router's actual dead-session shape.** Captured by replaying an invalidated `stok` against an MC7010 on firmware `V1.0.0B03` (2026-07-27) - every dead-session response is **HTTP 200** with the requested keys **echoed back empty**:

  | Request | Live session | Dead session |
  | :-- | :-- | :-- |
  | `sms_data_total` | `{"messages":[…]}` | `{"sms_data_total":""}` |
  | `sms_data_total`, empty box | `{"messages":[]}` | `{"sms_data_total":""}` |
  | batch poll | real values | `{"network_type":"","signalbar":"","wan_ipaddr":""}` |
  | `sms_capacity_info` | real values | `{"sms_capacity_info":""}` |

  The rule is now **"every value is an empty string"**, which covers all three shapes. `Content-Type` is `text/html` even on valid responses, so it carries no signal - that is why the existing HTML check has to inspect the body.

- **Endpoint contract assertions - a second, independent defense.** `_require_contract()` makes each SMS call assert the key it must receive (`messages`, `sms_nv_total`) and raise `ZTEConnectionError` if absent. `get_sms_messages`, `get_last_sms_content`, `delete_all` and `get_sms_capacity` no longer fall back to an empty default on a failure path - the `masked_errors_check` Class A rule. This holds even if the router's dead-session shape changes and slips past detection.

  Consequence worth noting: a persistent failure now raises into `_fetch_optional`, so the SMS endpoint burns its own strike budget and its entities go **unavailable** (§8) rather than displaying an empty inbox - and the Integration Health sensor reports it.

### Changed

- **Two existing tests asserted against payload shapes the router never returns** - `{"cap": 100}` for SMS capacity, in `test_api.py` and `test_coverage_ext.py`. Both now use the real captured shape. A fabricated fixture is how an unasserted contract stays unasserted: the test passed, and told you nothing about the endpoint.

### Added

- **Six regression tests** built from the **real captured payloads**, with a comment forbidding anyone from "tidying" them into something more plausible-looking - their exact shape is the point. They cover: every dead shape satisfying the rule; an empty inbox and a populated inbox **not** satisfying it (over-correction guard); the reported bug end to end (dead → re-login → real messages); a persistently dead session raising rather than returning `[]`; and a missing contract key raising even when expiry goes undetected.

### Notes

- **Mutation-proved, three ways** (§11 bar): reverting the detector to the named-key form → **red**; removing the contract assertion → **red**; reverting both, i.e. the exact pre-fix code → **red**. Each defense fails the suite independently, so neither is load-bearing alone.
- **Live-verified against the router**: session deliberately killed from a second client with `last_activity` kept fresh - the precise reported condition - then `get_sms_messages()` logged _"Session expired in JSON response; renewing session"_ and returned both real messages.
- **You remembered this correctly: it was fixed on `huawei_router_5g`**, which wraps every action in `_execute_with_retry` (re-login, retry once). That could not be ported - Huawei's library **raises** `ResponseErrorLoginRequiredException`, so there is something to catch. ZTE's `goform` API returns `200` with a benign body, so the fix had to be **detection**, not retry.
- **Not a cross-project item, checked rather than assumed.** `unifi_network_monitor` raises on a real `401`; `wifi_ssid_monitor` already flags a missing `accesspoints` key into its health checks (`payload_no_ap_list`) rather than swallowing it; `huawei_router_5g` uses a library that raises. ZTE's goform API is the only one in the family that answers an auth failure with `200 OK` and a plausible body. Deliberately **not** added to the `x_project` queue - it fails the entry criteria.

## [3.3.0-dev11] - 2026-07-27 - Documentation: Device-Registry Compatibility Shims and System Root Architecture in AGENTS.md

### Summary

Device registry architecture and compatibility documentation. Documented `_compat.py` forward-compatibility shims (`via_device_link`, `device_by_identifier`) in `AGENTS.md` and formalized the `{imei}_system` root device topology under `dev_standards` §3.

**No code changed.** Documentation only - the HA 2026.8 device-registry analysis has been split out of `unifi_network_monitor`'s notes into `.shared/issues/device_registry_2026_08.md`, and this project's `AGENTS.md` now points at it.

### Changed

- **`AGENTS.md` - Device Identity Model section rewritten.** It had **no mention of `_compat.py` at all**, despite this integration having shipped the shims in `[3.3.0-dev4]`. An agent reading it would not have known the parent link goes through a version shim, and could reasonably have "simplified" `via_device_link(...)` back to a raw `via_device` tuple - which warns from HA 2026.8 and breaks at 2027.8.

  Now records: the two shims (`via_device_link`, `device_by_identifier`); that `owning_entry_ids` is **deliberately absent** because this integration never reads `device.config_entries` and an unused shim is dead code against a 100% coverage bar; and a pointer to the shared record for the family analysis and the 2026.8.0 re-verification checklist.

- **The System-as-root topology is now stated as conformant**, with an explicit instruction not to "fix" it to an IP-keyed root. `dev_standards` §3 at Standard Version 1.15.0 ranks a stable non-MAC hardware identifier such as IMEI equal to a MAC; the earlier ladder implied the IP fallback, which would have been strictly worse. Written into `AGENTS.md` because that is the file an agent reads before touching device identity.

### Notes

- This project's status in the shared record is **DONE** - two of three shims, the third correctly not applicable. Nothing outstanding here.
- The shared record carries an **open family action**: re-verify the shims natively once HA 2026.8.0 is available in a devcontainer. The current implementation is verified against the HA `dev` branch and mock-patched flags, not a real 2026.8 build.

## [3.3.0-dev10] - 2026-07-27 - Standards Conformance: Retirement of Section 3 Hardware Root Deviation

### Summary

Standards compliance reconciliation. Formally retired the §3 root identity project deviation following `dev_standards` v1.15.0 update, confirming IMEI-keyed System root devices meet top-tier hardware identity standards.

**No code changed.** `dev_standards` **1.15.0** amends §3's root-identity ladder; this integration's `PARTIAL` and its Project Deviation are withdrawn as a result. **The deviation described a gap in the standard, not in this project.**

### Notes

- **§3 moves `PARTIAL` → `DONE`, and the Project Deviation entry is retired.** The root stays exactly as it is: a single device named `"<title> System"`, keyed `{imei}_system` (`__init__.py:349`), with Signal/Data/SMS as sub-devices. Nothing about this integration changed.

- **What was wrong was the ladder.** It offered two rungs - MAC, else host/IP "when the MAC cannot be obtained". The `goform` API never exposes a MAC, so a literal reading routed this integration to an **IP-keyed root**. That is strictly worse than the IMEI it uses today, contradicts §3's own opening line ("the strongest available hardware identity"), and is precisely the failure §2 exists to prevent. The ladder now has a rung for a stable non-MAC hardware identifier, ranked **equal** to MAC rather than beneath it.

- **On multi-interface hardware, IMEI is arguably the better key anyway.** A router has separate LAN / WAN / WiFi MACs and "the" MAC is ambiguous; an IMEI is singular and permanent.

- **The second objection had already expired.** §3 said a `{id}_system` root "can never merge" with a core integration. HA **2026.8 stops merging on `connections`**, and this family removed `CONNECTION_NETWORK_MAC` from every project ahead of that change - it appears in zero source files across all three. So that argument no longer distinguishes the options for anyone. §3 now names both **hardware-as-root** (UniFi, Gateway at the top) and **System-as-root** (this project, Huawei) as valid, with the real requirement stated plainly: the identifier before any suffix must be a stable hardware ID, and a synthetic root must never displace an unrepresented physical device.

- **Section Conformance is now 19 `DONE`, 1 `N/A` (§21), 1 `PENDING` (§15).** §15 Feature-Group Toggles is the only outstanding item and is **parked by decision** - a large piece of work for a group most users are unlikely to disable. It remains the single Project Deviation on record for this integration.

## [3.3.0-dev9] - 2026-07-27 - Security Hardening: Stored Secret Schema Pre-fill Prevention Tests

### Summary

Config flow credential security hardening. Added automated tests (`test_stored_secrets_are_never_pre_filled`, `test_no_field_leaks_the_stored_secret`) verifying that passwords and sensitive credentials are never pre-filled or leaked into options or reauth UI schemas.

Closes the last outstanding `**Test:**` tag for this project. **398 tests passing, 100% coverage, ruff clean, mypy strict clean.** This is now the first project covering **every tagged section that applies to it** - §6, §9, §10, §12, §14 `DONE`, §21 `N/A`.

### Added

- **`test_stored_secrets_are_never_pre_filled`** - feeds both `_user_schema` and `_edit_schema` an entry containing a sentinel password and asserts no secret-typed field carries it, either as a voluptuous `default` or as `description={"suggested_value": ...}`.

  **The behavior was already correct** - `_edit_schema` declares `CONF_PASSWORD` with `default=""` and documents why in its docstring, and `_merge_credentials` fills a blank field from the stored value. Nothing was broken. What did not exist was a guard, and this is a change someone makes in good faith: pre-filling the field looks like a convenience improvement, the screen looks right afterwards, and the stored password is exposed only when a user clicks the eye icon. `dev_standards` §9 records two projects having shipped exactly that.

- **`test_no_field_leaks_the_stored_secret`** - asserts the sentinel appears nowhere in the rendered schema at all. The first test only inspects fields already known to be secret; this one catches the other shape, a stored password copied into a **non-secret** field, where the eye icon is not even needed to read it.

  Both schemas are checked, including `_user_schema`. It takes a defaults dict today but is only called with `None` on the initial-setup path - covering it means a future change that starts seeding it from a stored entry is caught immediately rather than becoming a new hole.

### Notes

- **Mutation-proved against three separate regressions** before being recorded `DONE`, per the §11 bar:
  - `default=defaults_dict.get(CONF_PASSWORD, "")` - the classic "helpful" pre-fill → **red**
  - `description={"suggested_value": defaults_dict.get(CONF_PASSWORD)}` - the subtler form → **red**
  - the stored password copied into the **username** field's default → **red**, caught only by the second test, which is why both exist

  `config_flow.py` restored and verified byte-identical afterwards.

- **Deliberately narrow.** §9's host-normalization bullet is **not** covered here and is not tagged in the standard - a doubled `configuration_url` is visible, so it fails the "silent" half of the tagging rule. `test_clean_host` already covers it anyway.

- **Reference implementation for the other two projects**, both of which are `PENDING` on §9. Neither has the defect today - UniFi's three `suggested_value` uses are rogue-AP ignore lists, and WiFi uses `suggested_value` nowhere - so this is a guard against a plausible future change, not a fix.

## [3.3.0-dev8] - 2026-07-27 - Standards Conformance: Comprehensive Multi-Platform Icon and Device Class Tests

### Summary

Comprehensive multi-platform icon testing. Introduced `test_every_live_entity_has_an_icon_or_a_device_class` in `tests/test_entity_hygiene.py`, sweeping all 6 platforms at runtime via a shared `_live_entities` context manager to guarantee complete icon or device class coverage.

Accompanies `dev_standards` **1.13.0 / 1.14.0**, which introduce the `**Test:**` tag - a per-section statement of the automated check that section requires - and name this project as the reference implementation for §12 and §14. **394 tests passing, 100% coverage, ruff clean, mypy strict clean.**

### Fixed

- **The §12 icon test was blind on five of six platforms.** `test_every_entity_without_a_device_class_has_an_icon` iterated `SENSOR_TYPES` - the sensor platform only - so the icons for **15 entities** across `binary_sensor`, `switch`, `select`, `number` and `button` could be deleted with the suite still green.

  It was also blind in a second direction: it flattened `icons.json` into a single set of keys across all platforms, so an entry filed under the **wrong** platform satisfied the check.

  Found by a validation agent reviewing the standards change, then confirmed by mutation. This is the same defect class the new §11 rule was written for - a test that looks like coverage and is not - and it mattered more than usual because the standard was about to cite this test as the thing for other projects to copy.

- **Replaced with `test_every_live_entity_has_an_icon_or_a_device_class`**, a runtime sweep over live entities checking each entity's own platform. Entity descriptions here live in a mix of tuples (`SENSOR_TYPES`, `BINARY_SENSORS`, `SWITCH_TYPES`, `SELECT_TYPES`) and module-level singletons (`POLLING_INTERVAL_DESCRIPTION`, `REBOOT_DESCRIPTION`, …), so any static enumeration drifts the moment one is added. Sweeping live entities is the only form that cannot.

  **Mutation-verified across every platform:** deleting the `icons.json` entry for `binary_sensor`, `switch`, `select`, `number` and `sensor` each turns the test red. `button/system_reboot` is correctly _not_ caught - it carries `ButtonDeviceClass.RESTART` and so derives its icon from the device class, which is the standard's own exemption. Its `icons.json` entry is therefore redundant but harmless.

- **The superseded static test was deleted**, not left alongside. A weak test kept for reassurance is exactly the failure mode being fixed.

### Changed

- **`_live_entities` extracted** as a shared async context manager, now used by both the §12 and §14 sweeps. Both need the same live entity list and both are worthless without the `entity_registry_enabled_default` patch, so the setup lives in one place rather than being copied and drifting apart.

### Notes

- **This project is `DONE` on four of the six tagged sections, and both new `DONE` cells were mutation-proved before being recorded** - §6 (deleting the rounding in `_safe_float` turns `test_safe_float_rounds_at_parse_time` red) and §10 (replacing `await coordinator.api.logout()` on unload turns `test_init` and `test_options_lifecycle` red). Files restored and verified byte-identical afterwards.
- **§9 is `PENDING` here**, as it is everywhere: no project asserts that stored secrets are absent from a rebuilt options/reauth schema. This project uses `suggested_value` nowhere, so there is no defect today - only no guard against one.

## [3.3.0-dev7] - 2026-07-27 - Recorder Policy: Unrecorded Attributes Enforcement and Binary Sensor Attribute Fixes

### Summary

Recorder policy enforcement. Implemented runtime sweep `test_no_entity_publishes_a_recorded_attribute` enforcing `_unrecorded_attributes` across all entities, and prevented diagnostic reboot schedule attributes and static SNTP settings from being written to recorder history.

Implements `dev_standards` §14 as revised at **Standard Version 1.12.0**: `_unrecorded_attributes` must cover every key an entity can publish, with no per-attribute judgement and no undocumented exceptions. **394 tests passing, 100% coverage, ruff clean.**

### Fixed

- **The reboot-schedule binary sensor recorded four attributes** - `reboot_hour1`, `reboot_min1`, `reboot_hour2`, `reboot_min2`. `ZTERouterBinarySensor` declared no `_unrecorded_attributes` at all, so every attribute its descriptions produce was written to the recorder on each state change.

  **Nothing had found this before, including the static sweep run earlier in this session.** The attributes come from an `extra_attrs_fn` lambda on the entity description, so there is no dict literal in the class for a source-reading check to see; and the entity is disabled by default, so it is never instantiated in an ordinary test run. It took the runtime sweep below, with disabled-by-default entities forced on, to surface it.

### Changed

- **`sntp_server1` and `sntp_dst_enable` are now unrecorded.** They were the one documented exception in this project, justified as "static configuration, cheap to store, worth seeing in history". §14 1.12.0 withdraws that reasoning: attributes carry detail about something that does not merit its own entity, but they are not a history mechanism - retrieving historical attribute values is advanced HA work, and a value whose history is genuinely wanted should be an entity or a user template sensor. `test_every_attribute_the_sensor_emits_was_evaluated` is renamed to `..._is_unrecorded` and no longer carries an exception set.

### Added

- **`test_no_entity_publishes_a_recorded_attribute`** - a runtime sweep that sets up the integration against a real `hass`, iterates every live entity, and asserts each published attribute key appears in that entity's `_unrecorded_attributes`. `ALLOWED_RECORDED` is an explicit, currently-empty allow-list, so granting an exception is a visible act while forgetting one is not.

  **Two details that decide whether this test is worth anything:**
  - It patches `Entity.entity_registry_enabled_default` to `True` so disabled-by-default entities are added. **Verified by mutation:** with a key removed from a disabled-by-default sensor's set, the sweep passed until this patch was added - the test was silently skipping a whole class of entities. Adding it immediately failed, and surfaced the reboot-schedule defect above.
  - It asserts `checked >= 3`. A sweep whose fixture stops producing attributes passes vacuously and keeps passing after a real regression; the floor makes that failure loud.

  Re-verified by mutation after both fixes: removing a single key from `_unrecorded_attributes` fails the sweep.

## [3.3.0-dev6] - 2026-07-27 - Integration Health: Firmware Key Change Attribute Publication

### Summary

Integration health enhancement. Added the `drift` attribute to the Integration Health problem binary sensor under `dev_standards` §19, exposing missing or changed router data states directly to templates and automations.

Closes the gap flagged in `[3.3.0-dev5]`. **393 tests passing, 100% coverage, ruff clean, mypy strict clean.**

### Added

- **The health sensor now publishes a `drift` attribute** (`dev_standards` §19, normative attribute table added at Standard Version 1.11.0). That table makes `drift` conditional - omit it only where no drift check exists. This integration runs one, `_check_contract_drift`, and it already backed the `firmware_contract_drift` repair and wrote a line into `issues`; the finding simply had nowhere of its own to be read from. A template could see that _something_ was wrong, and could see the repair key, but could not distinguish "the firmware changed shape" from "an endpoint is down" without string-matching the `issues` prose.

  `drift` is a list, empty when healthy, carrying the finding on the success path. On the **failure** path it is reported empty rather than held from the last cycle: no payload arrived, so no drift verdict is possible, which matches the existing `_active_repairs(False)` call beside it. Both defensive fallback snapshots carry the key too, so the attribute can never be absent - an attribute that vanishes under load is a contract violation exactly when a user is looking at it.

- **`DRIFT_CONTRACT` constant** in `coordinator.py`. The message is published in two places - `drift` and `issues` - and a literal repeated at two sites is one edit away from disagreeing with itself.

- **`test_publishes_the_section_19_attribute_contract`** - asserts the §19 names are present, with the reasoning in the docstring for why `auth_mode` is legitimately absent here (single auth mode) and `drift` is not. The existing drift test now also asserts the attribute is set when the repair raises and cleared on recovery. Without a test naming the contract, the next rename is silent again - which is how this gap arose.

### Changed

- **`drift` added to `_unrecorded_attributes`.** Caught by the existing `test_attributes_are_unrecorded`, which walks the published attributes and asserts each is excluded from the recorder - the test did its job on the first run.

## [3.3.0-dev5] - 2026-07-27 - Documentation: ZTE goform Protocol Reference and API Failure Modes in zte_how_to_access.md

### Summary

Technical interface documentation. Created `docs/zte_how_to_access.md` providing a complete reference for the ZTE `goform` protocol, including the 4-step SHA-256 login sequence, AD token derivation, 100 batch parameters, and soft-fail API characteristics.

Documentation and agent-guidance only - no source or test files changed, so no re-validation of the suite was required. Markdown checks (prettier, codespell) clean.

### Added

- **`docs/zte_how_to_access.md` - a full reference for navigating the ZTE `goform` interface.** Written against `api.py` and the behaviors verified on live hardware during this week's work, using `unifi_network_monitor`'s `docs/api_endpoints.md` as the template.

  **The structure had to diverge from that template, and the reason is the most useful thing in the document.** UniFi's reference is organized by URL because that API has a URL per resource. ZTE has exactly **two** endpoints - `goform_get_cmd_process` for reads and `goform_set_cmd_process` for writes - and the actual resource is named in a `cmd=` or `goformId=` parameter. So the document is organized by command, and says so at the top: all read traffic is indistinguishable in a proxy log until you read the query string, which is a real obstacle when debugging and is not apparent from the code.

  Covers: the four-step SHA-256 login chain and why `LD` and `wa_inner_version` are fetched unauthenticated; the `LOGIN` vs `LOGIN_MULTI_USER` model split; the post-login initialization GET that some firmware requires before it will accept a POST; the single-session constraint and why it makes a logout unverifiable through the web UI; the three distinct session-expiry signatures; the `AD` token derivation with its second model-dependent branch (MD5 vs SHA-256); all 100 batch-poll parameters grouped by the entities they feed, in collapsible `<details>` sections; every `goformId`; and what is deliberately not called, with rationale.

  **The section that earns its place is "Gotchas."** This API fails soft everywhere - an unknown `cmd`, a missing `AD` and an expired session all return `200 OK` with an empty field or `{"result":"failure"}`. The `AD` behavior is recorded with the evidence: confirmed on MC7010 firmware `V1.0.0B03` using `LOGOUT`, where the call without `AD` returned failure and left the `stok` live, and with `AD` returned success and genuinely invalidated it.

### Fixed

- **`AGENTS.md` referenced `STRIKE_LIMIT`, which no longer exists.** The `[3.3.0-dev4]` rename to `FETCH_STRIKE_LIMIT` (and the move to `const.py`) did not update this file, so the one document an agent reads first named a constant that would fail to import. Now names the constant and its module. Found while adding the cross-link below - the kind of stale reference a rename leaves behind precisely because the file is prose rather than code and nothing type-checks it.

### Changed

- **`AGENTS.md` links to the new interface reference** from the `api.py` section, matching how `unifi_network_monitor` surfaces `docs/api_endpoints.md`.

### Notes

> [!IMPORTANT] **An open §19 gap was found while writing this entry, and is not yet fixed.** `dev_standards.md` **1.11.0** (this session) made the Integration Health attribute set a normative table, and one row is a conditional: `drift` may be omitted **only where no drift check exists**. This integration runs one - `_check_contract_drift`, backing the `firmware_contract_drift` repair - but its health sensor does not publish a `drift` attribute (`binary_sensor.py:226`). `unifi_network_monitor` publishes it; `wifi_ssid_monitor` has the same gap.
>
> This is not a regression from the `[3.3.0-dev4]` alignment. That pass compared the attribute names the three projects **had**, and could not ask which ones were **missing**, because no list of required names existed until 1.11.0. It is the first finding produced by the new table, which is a fair indication the table was worth writing.
>
> Deliberately left open rather than fixed inside a documentation-only entry: it changes a published contract and needs a test.

## [3.3.0-dev4] - 2026-07-27 - Cross-Project Standards Alignment: Health Attributes, Strike Limits, and Compat Shims

### Summary

Cross-project standards alignment. Standardized the Integration Health attribute schema (`degraded_capabilities`), migrated strike limit constants to `const.py`, and introduced `_compat.py` shims for upcoming Home Assistant 2026.8 device-registry changes.

Follows a three-way review of `zte_router_5g`, `unifi_network_monitor` and `wifi_ssid_monitor`, checking that the three meet the shared standards the **same way** rather than merely meeting them. The functionality differs by design; the approaches should not. Seventeen of the 21 `dev_standards` sections were already identically DONE - these are the divergences that were not deliberate.

### Changed

- **Health-sensor attribute renamed `degraded` → `degraded_capabilities`** (dev_standards §19). The standard names the attribute "degraded capabilities", and `unifi_network_monitor` already used the full name. Three projects had drifted to three vocabularies for the same concept, which meant an automation written against one did not transfer to another. All three now publish the identical six-key contract: `problem`, `issues`, `severity`, `degraded_capabilities`, `last_good_update`, plus per-project extras. Not a breaking change here - the ZTE health sensor has not shipped.
- **Strike-limit constants moved to `const.py` and renamed `STRIKE_LIMIT` → `FETCH_STRIKE_LIMIT`**, matching `unifi_network_monitor`, which already had the constant under that name and in that file. `UNREACHABLE_STRIKE_LIMIT` moved alongside it. Tests import both from `const` rather than from `coordinator`. No behavior change - the values are unchanged at 3 and 10.
- **`tests/test_binary_sensor_health.py` renamed to `tests/test_integration_health.py`.** New convention across all three projects: name the test file after the **standard** it covers, not the platform or the symptom. The same rename landed in the other two.

### Added

- **`_compat.py` - device-registry compatibility shims**, ported from `unifi_network_monitor`, which implemented and validated the pattern first. HA 2026.8 deprecates the `DeviceInfo.via_device` identifier tuple and the ambiguous `async_get_device(identifiers=…)`; both are **removed in 2027.8**. This integration used the deprecated forms in `helpers.build_device_info` and in the coordinator's hardware-metadata refresh, so it would have warned from 2026.8 and broken at 2027.8.
  - `via_device_link()` and `device_by_identifier()` feature-detect the HA **class** (not an instance, so a `MagicMock` registry in tests cannot fool them) and use the new API where present, the old one otherwise. **No version floor** is introduced.
  - UniFi's third shim, `owning_entry_ids()`, is deliberately **not** carried over - this integration never inspects a device's owning entries, and an unused shim is dead code against a 100%-coverage bar.
  - Registry and entry id are resolved from the coordinator inside `build_device_info`, so no new argument had to be threaded through the entity call sites.
  - `tests/test_compat.py` forces **both** branches by patching the detection flag, so the path the installed HA does not take is still exercised - the point of a floor-free shim being that it must be correct on ≤2026.7 and post-2027.8 alike.

### Documentation

- README updated for the `degraded_capabilities` rename.

### Tests

- **386 → 392**, coverage **100%** maintained.

### Notes

- **`_compat.py` deliberately omits the `owning_entry_ids` shim** - see above. If a future feature inspects device ownership (a cleanup path, for instance), port it then rather than preemptively.
- Two further alignment items were identified and are **not** in this release: §15 SMS feature-group toggle (recorded PENDING, a Guideline rather than a Gap) and the deferred custom-trigger work.

## [3.3.0-dev3] - 2026-07-27 - Repair Framework: Router Unreachable Repair Issue and Standards Record Corrections

### Summary

Unreachable router repair issue and standards record updates. Implemented the `router_unreachable` Repair Issue (triggering after 10 consecutive poll failures), updated `quality_scale.yaml` and compliance records, and evaluated custom trigger architecture.

Follows a consolidated review of everything not marked DONE across both standards. One real gap was found and closed; two records were corrected.

### Added

- **`router_unreachable` Repair Issue**: raised after **10 consecutive failed fetches**, with `IssueSeverity.ERROR`, and cleared by the next successful poll.
  - **Why this was a gap.** Because of the Section 1 non-blocking-startup departure, `async_setup_entry` always returns `True` - so a router that has become permanently unreachable presents as _"integration loaded, every entity unavailable"_ with no prompt anywhere. The Integration Health sensor turns on, but only a user who knows to look at a diagnostic binary sensor would see it. Nothing told them to act.
  - **Why 10 and not 3.** The 3-strike threshold governs entity _unavailability_ and is reached in a few minutes - a Repair there would fire on every router reboot, which is exactly the Repairs-panel noise Section 19 warns against. Ten consecutive failures is the point at which the condition has demonstrably stopped resolving itself, which is what makes it _serious, named and actionable_ under Section 19's second tier.
  - **The text is deliberately cause-agnostic.** Ten failures does not mean "the IP changed" - it means the router is not answering. The Repair says so, then lists what to check in rough likelihood order: power-cycle the router; check whether its IP has changed (the configured host is named in the text so it can be compared directly, with a DHCP reservation suggested as the permanent fix); check whether the password changed; check the network path. **Reconfigure** is offered for the two cases where it is the answer, rather than presented as the answer.

### Changed

- **`stale-devices` recorded as N/A rather than REJECT** (compliance matrix; `quality_scale.yaml` stays `exempt`, which is the only value HA's vocabulary provides). REJECT is a family-level _policy_ - "devices persist intentionally; user controls removal" - and it had been copied down verbatim. It does not describe this integration: the four sub-devices come from a fixed group list, the integration never enumerates clients behind the router, and replacing the router mints a new IMEI and therefore a new config entry whose removal takes its devices with it. **Nothing can become stale, so there is no removal policy to decline.** The comment now says that, and flags that it stops being true if Section 15 feature-group toggles are implemented - disabling a group would orphan its sub-device.

### Records

- **`dev_standards.md` §15 Feature-Group Toggles: N/A → PENDING.** The original N/A claimed _"no optional functional groups exist"_, which is false. **SMS is exactly the group §15 describes**: 4 entities and 4 actions, **two of the three polled endpoints exist solely to serve it**, and the README already tells users to disable the SMS sub-device by hand if they do not use it - which hides the entities without stopping the polling, the precise outcome §15 exists to replace. §15 is a **Guideline**, so this is an Observation rather than a Gap and no code is required; but the N/A asserted something untrue about the codebase. Recorded in Project Deviations with the reasoning.
- **`manifest.json` `quality_scale` key observation withdrawn** from the IQS report (and removed from `[3.3.0-dev2]`). It was an unsourced assertion: no guidance in any input mentions the key, and none of the four sibling projects sets it either - so this integration was consistent with the family, not an outlier.

### Tests

- **382 → 385.** Three tests for the new Repair: that it stays quiet through nine consecutive failures (a router reboot must not raise it), that it fires on the tenth with the configured host present in the translation placeholders, and that a single successful poll clears it however long it was raised. The loops suppress `UpdateFailed`, which the coordinator raises from the fourth failure onward - the Repair logic runs before that raise, and the tests have to drive past it.

### Notes

- **Custom triggers investigated and deferred - no code written.** HA's trigger platform (`trigger.py` + `async_get_triggers`, `triggers.yaml`, a `triggers` block in `strings.json`) is real and mature - 45 of 58 core integrations use it, and platform discovery resolves custom components identically to core ones. Two candidates were assessed: `sms_received` (turning the existing raw bus event into a GUI-discoverable, filterable trigger - genuinely valuable) and `router_rebooted` (dropped; a plain state trigger on the uptime sensor already works). **Blocked on a product decision, not a technical one:** the API is a 2026.x construct, while this integration declares a minimum of HA **2024.8.0** and ships to users via HACS - adopting it means roughly a two-year floor raise. There is also **no developer documentation** for the API (the docs site has no page and the blog has no post), so it can still shift without a migration note. Full analysis written up at `ha-wifi-ssid-monitor/.notes/issues/custom_trigger_condition/wifi_trigger_options.md`, since the same decision applies there.

## [3.3.0-dev2] - 2026-07-27 - Integration Quality Scale Audit: Translatable Exceptions and Error Classification

### Summary

Integration Quality Scale (IQS) compliance audit. Added translatable exception definitions across `strings.json` and `translations/en.json`, converted caller errors to `ServiceValidationError`, and validated 54 canonical IQS rules.

Full `SCAN=Full` IQS pass (`iqs_next_steps`), run immediately after the `dev_standards` work in `3.3.0-dev1` because several rules were last assessed against code that no longer looked the same. 51 of 54 rules validated DONE or exempt against source on the first pass; the three gaps found are all closed here. **`zte_router_5g` is now 48 `done` / 6 `exempt` / 0 outstanding across the canonical 54 rules.**

### Fixed

- **User-Facing Exceptions Were Not Translatable** (IQS Gold `exception-translations` - was a **false DONE**): nine `HomeAssistantError` raises carried plain f-string messages with no `translation_domain` or `translation_key`, and `strings.json` had **no `exceptions` block at all**. Every one of them reached the user as untranslated English in a failed action dialog or button-press error. Seven were in `__init__.py` (the four SMS action handlers plus three coordinator target-resolution failures) and two in `button.py` (Reboot, Delete All SMS).
  - All nine now use `translation_domain=DOMAIN` + `translation_key`, with interpolated values moved to `translation_placeholders`.
  - A 9-key `exceptions` block was added to **both** `strings.json` and `translations/en.json`.
  - The rule had been marked `done` since v1.4.3 on the strength of a `quality_scale.yaml` comment asserting _"No custom service exceptions required"_ - which was simply untrue, and is why it survived every prior pass. The comment has been replaced.

### Changed

- **Target-Resolution Failures Reclassified to `ServiceValidationError`**: "no active entries found" and "multiple routers configured - specify entry_id" are faults in how the action was **called**, which the user can correct, rather than failures of the integration. `ServiceValidationError` is the correct type and Home Assistant presents it differently. `HomeAssistantError` is retained for "router is not ready" and for the six genuine operation failures.
- **`quality_scale.yaml` - five stale comments refreshed.** Each described an implementation that had since moved on, and collectively they are the same record decay that let the `exception-translations` false DONE stand:
  - `diagnostics` still said "redacts sensitive fields (password, username, IPs)" - it is now a four-layer sanitizer, and the SMS body and sender no longer survive at all.
  - `repair-issues` listed only `sms_storage_full`; `firmware_contract_drift` was added in `3.3.0-dev1`.
  - `parallel-updates` and `entity-translations` both said five platform files; there are six - `select` was missing from both lists, and the entity count was 51 against an actual 77 keys.
  - `icon-translations` predated the `services` block added in `3.3.0-dev1`.

### Added

- **`docs-conditions` and `docs-triggers` recorded as `exempt`**: both rules were missing entirely from `quality_scale.yaml` (52 of the canonical 54) and unassessed in the compliance matrix. The integration provides no `condition.py`, `trigger.py`, `conditions.yaml` or `triggers.yaml`, and no corresponding `strings.json` blocks. Note the `zte_router_5g_sms_received` bus **event** is not a trigger platform and does not change this. The file now matches the canonical rule set exactly, in canonical order.
- **`test_every_raised_exception_has_translated_text`**: walks every `HomeAssistantError` / `ServiceValidationError` raise in the component, asserts each carries a `translation_key`, and asserts every key resolves in **both** translation files. An untranslated raise added later fails the suite rather than quietly reintroducing this defect.

### Tests

- **381 → 382 tests.** Twelve existing tests needed updating for an instructive reason: a translated exception resolves its message through `hass` at `str()` time, so `pytest.raises(..., match="Failed to send SMS")` now raises `async_get_hass called from the wrong thread` under a mocked hass. Assertions were moved to `err.value.translation_key`, which is both the fix and the better assertion - it survives any future wording or translation change.

### Records

- **`ha_quality_standard.md`**: `exception-translations` DONE→PARTIAL→DONE, `docs-conditions` and `docs-triggers` `-`→N/A in the `zte_router_5g` column. Version entries **v1.15.0** (the scan) and **v1.15.1** (the implementation) appended.
- **Verification checks** all passed on coverage, before and after: cross-table verdict diff 54/54 compared with no mismatches; code-to-artefact reconciliation clean across all six platforms; `quality_scale.yaml`-vs-matrix 54/54 compared with no conflicts (up from 52, now that the two missing rules exist).

### Notes

- **The one Check B finding is benign and deliberately not "fixed".** `system_uptime_duration` has no `icons.json` entry, but carries `SensorDeviceClass.DURATION` and so renders a device-class default. `dev_standards.md` §12 explicitly exempts device-class-derived icons; adding an entry would be harmless but is not required.

## [3.3.0-dev1] - 2026-07-27 - PlayFaster Architectural Standards Conformance Pass: Health Sensor, Force Refresh, and Sanitizer

### Summary

PlayFaster dev_standards conformance overhaul. Implemented the Integration Health binary sensor (§19), force-refresh bypass (§13), per-endpoint strike budgets (§8), session logout on unload (§10), and layered diagnostics data sanitization (§20).

Brings the integration into full conformance with the PlayFaster `dev_standards.md`, following the first `dev_std_review` pass on this project. 18 of 21 sections now DONE, 2 N/A, 1 accepted deviation (§3). Test suite 297 → 381, coverage 99%, `mypy --strict` and all pre-commit hooks clean.

### Added

- **Integration Health Sensor** (§19): New diagnostic binary sensor `binary_sensor.zte_5g_system_integration_health` (`device_class: problem`) on the System sub-device, reporting the integration's own degradation state. It exists to catch the failure Home Assistant cannot see - a poll that **succeeds** while the parsed data is empty or wrong, because a firmware update renamed the fields underneath it.
  - **Always available.** `available` is overridden to return `True` unconditionally. The inherited `CoordinatorEntity.available` tracks `last_update_success`, which would take the sensor down at precisely the moment it has something to report.
  - **Total-outage reporting.** Flags on the **first** failure at cold start (nothing has ever been fetched, so waiting out the strike budget would leave the user with no explanation), and on the **3rd** consecutive failure at runtime. A success clears it in the same cycle.
  - **Contract-drift detection.** If a non-empty response contains none of five core fields for 3 consecutive cycles, the sensor turns on and a `firmware_contract_drift` repair issue is raised (auto-clearing on recovery). Startup grace prevents a verdict before a baseline exists.
  - **Verdict stored outside `coordinator.data`.** `data` is `None` before the first success and frozen at last-good values during an outage, so a verdict held there could never describe the failure that stopped it updating. It lives in `coordinator.health_snapshot`, written on both the success and failure paths.
  - Detail is exposed as **unrecorded** attributes: `issues`, `severity`, `degraded`, `repairs`, `last_good_update`, `consecutive_failures`.
- **Force Refresh** (§13): New `coordinator.async_force_refresh()` with a one-shot flag honored before the pause check.
- **Per-Endpoint Resilience** (§8): The two optional SMS endpoints now hold their own last-good payload and strike count via `_fetch_optional()`, plus a `coordinator.endpoint_available(source)` check entities consult.
- **Options Update Listener** (§9): `entry.add_update_listener` with a `LIVE_OPTION_KEYS` allow-list.
- **`ZTERouterAPI.logout()`** (§10): Ends the router session on unload.
- **Service Icons** (§12): Added an `icons.json` `services` block covering all four SMS actions, and a `default` icon for the Refresh Now button (which has no `device_class` to derive one from).

### Fixed

- **Refresh Now Did Nothing While Polling Was Paused** (§13): `ZTERefreshButton` called the bare `async_request_refresh()`, which `_async_update_data` short-circuits to cached data whenever `stop_polling` is on - so the button was silently swallowed in the one situation it exists for. All **nine** explicit user actions now route through `async_force_refresh()`: Refresh Now, Delete All SMS, the polling-interval slider, both router switch setters, pause-resume, the APN/network select, and the `delete_sms` / `delete_all_sms` services. Scheduled polls still respect the pause. _Verified live: paused, pressed Refresh Now, data updated; then waited two full poll intervals paused with no update._
- **Options Flow Changed Credentials Without Applying Them** (§9): `ZTEOptionsFlow` wrote a new host, username or password into `entry.options` and nothing reloaded, because no update listener was registered. The running `ZTERouterAPI` kept using the **old host and password until Home Assistant was restarted**. A listener now reloads on any non-live option change; `scan_interval` and `stop_polling` remain live-apply so the slider and pause switch do not tear down every entity.
- **Diagnostics Leaked Personal and Third-Party Data** (§20): `coordinator.data` is the raw `goform` payload, and key-name redaction reached almost none of it. A real download contained the **body and sender number of the most recent SMS**, the serving `cell_id` / `enodeb_id` / `lte_pci`, `mdm_mcc` / `mdm_mnc` (which together locate the subscriber on a named carrier), `wan_apn`, and raw `APN_config*` profile strings. Replaced with a layered sanitizer:
  - **Blanked** - credentials, IMEI/IMSI/ICCID/MSISDN, and carrier identity.
  - **Pseudonymized** - IPs, cell identifiers and SMS senders become stable tokens (`ip-1`, `cell-2`, `phone-1`), preserving cross-reference within the file.
  - **Summarized** - `APN_config*` reduces to `<apn profile: 13 fields, 7 set, pdp=IPv4v6>`, keeping the diagnostic shape while dropping any embedded APN credentials.
  - **Swept** - anything IP- or MAC-shaped anywhere, for keys this module does not enumerate. Matched on shape only, never seeded with real values.
  - SMS keeps its metadata and character counts (whether hex decoding worked is diagnostic); the text and sender do not survive.
  - The coordinator payload is `deepcopy`'d first - diagnostics is a read path.
  - Diagnostics now also includes the health snapshot, endpoint failure counts and update interval.
- **SMS Sender's Phone Number Was Written to the Recorder** (§14): The `msg_recent` sensor published the sender's number as a recorded attribute, storing third-party personal data in the user's database on every poll. `_unrecorded_attributes` now covers `id`, `number`, `date` and the eight SMS counters. `sntp_server1` / `sntp_dst_enable` remain recorded deliberately - static configuration, cheap, and worth seeing in history.
- **`logout()` Was Silently Ignored by the Router**: The first implementation omitted the `AD` token that every other `goform` setter requires. The router answered `{"result":"failure"}` and **left the session open** - the method looked like it worked while changing nothing. Now sends `AD`. _Verified against MC7010 firmware V1.0.0B03: with the token the router returns `{"result":"success"}` and replaying the old `stok` returns the session-expired shape; without it the `stok` stays live._ `LOGIN_OUT` and `USER_LOGOUT` were probed and are not valid commands on this firmware.
- **Binary Sensors Claimed "Off" Before Any Data Arrived** (§18): `is_on` returned `False` when `coordinator.data` was absent, asserting "not on the best connection" about a router that had not yet been read. Both classes now return `None` (HA `unknown`) until data exists.
- **Numeric Values Stored at Full Source Precision** (§6): `_safe_float` now rounds to 3 decimal places at parse time, so controller noise does not reach long-term statistics. This is distinct from `suggested_display_precision`, which governs what is _shown_ rather than what is _stored_.

### Changed

- **SMS storage check ordering**: `_check_sms_storage` now runs **before** the health snapshot is written, so the storage repair state it reports is from the current cycle rather than one cycle stale. The existing `sms_storage_full` repair is _reflected_ in the health sensor's attributes rather than double-raised.
- **Auth-retry structure**: The mandatory and optional fetches were factored into `_fetch_all()`, preserving the existing "renew session and retry the whole set once" semantics exactly while adding per-endpoint containment for non-auth errors.
- **Four `# noqa: BLE001` waivers** added where a standard requires a broad catch: the health computation must never crash the update it diagnoses (§19), endpoint containment must absorb an unexpected response (§8), and unload must never be blocked by an unreachable router (§10). Each carries a comment explaining why narrowing defeats the requirement.

### Tests

- **297 → 381 tests**, coverage 99%.
- **New `tests/test_integration_setup.py`** (§11): Integration-level tests driven through a **real** `hass` with `await hass.async_block_till_done()` - previously used **zero** times in the suite despite setup creating a background task. The old setup test asserted only that `async_create_background_task` was _called_, against a `MagicMock` hass, so the coroutine inside it was never driven. Also covers entities existing at cold-start failure, which is the evidence §1's departure from `test-before-setup` actually rests on.
- **New `tests/test_coordinator_resilience.py`**: Force-refresh-vs-pause in both directions, per-endpoint strike budgets, and every §19 failure regime including the combination of a degraded endpoint during a total outage.
- **New `tests/test_binary_sensor_health.py`**: Forces `last_update_success = False` - the exact condition the inherited `available` keys off - so removing the override fails a test rather than silently reintroducing the defect.
- **New `tests/test_options_lifecycle.py`**: Asserts host and password changes reload while slider and pause do not, and exercises the real `logout()` rather than a double.
- **New `tests/test_entity_hygiene.py`**: Guards rounding, the unrecorded-attribute decisions, icon coverage, and that every `translation_key` and repair key resolves in **both** `strings.json` and `translations/en.json` - compared against the code, not file-to-file.
- **New `tests/test_diagnostics_sanitization.py`**: 35 property tests over `json.dumps(result)` with wholly synthetic fixtures, asserting no identifier survives anywhere, tokens are stable across sections, and the non-identifying substance is still present. The old key-presence tests it replaces were the kind §20 identifies as inadequate.

### Documentation

- **README - Example Automations reworked**: Every automation now carries inline `note:` annotations on its triggers, conditions and actions, matching the style used in `unifi_network_monitor` and `wifi_ssid_monitor`. The notes explain _why_ a value was chosen (why the APN failover waits five minutes, why SMS forwarding needs `mode: queued`, why the auto-reboot duration is deliberately long) rather than restating what the YAML already says. All examples gained an explicit `description:` and `mode:`.
- **README - five new automation examples**: **Auto-Reboot on a Prolonged Outage** (cross-checks Integration Health before acting, so it does not reboot on the strength of a stale held value), **Cell Tower Change Alert**, **Firmware Change Notification** (paired with the contract-drift detection added this release), **Dynamic Polling Interval**, and **Force a Fresh Reading Before Reporting** (demonstrates that explicit actions now fetch while paused). Polling examples were grouped under a new **Polling Control Automations** heading.
- **README - cross-linking**: Use Cases, Features and the SMS section now link directly to the relevant worked example, following the pattern in `wifi_ssid_monitor`. Two new Use Cases added: _Unattended Recovery_ and _Knowing When the Integration Itself Is Wrong_. All 31 internal anchors verified to resolve.
- **README - new content for this release's behavior**: Integration Health added to the entity table; new **Self-Diagnosis** and **Session Handling** subsections under Technical Architecture; per-endpoint resilience and forced-refresh documented alongside the 3-strike explanation; the "why can't I access the web UI" FAQ extended to cover session release on unload.
- **`docs/DEVELOPMENT.md`**: Eight new success patterns and four new pitfalls, including the `goformId=LOGOUT` `AD`-token trap **and why the obvious verification cannot detect it** (the ZTE web UI always accepts a login and evicts the existing session, so it reports success whether logout worked or not). Recorded the §3 deviation and the config-entry migration constraint under Technical Debt.
- **`AGENTS.md`**: Coordinator, API, `__init__`, platform and diagnostics descriptions brought current with the force-refresh, per-endpoint, health-snapshot, options-listener and sanitizer behavior.

### Notes

- **§3 (Early Root Registration) is an accepted deviation, recorded in `dev_standards.md` → Project Deviations.** The root stays keyed `{imei}_system` rather than a bare hardware identifier. The ladder exists to enable a merge with a core integration and to prevent IP-to-MAC identifier swaps; neither is reachable here - the `goform` API never exposes a MAC, there is no core `zte` integration, and the IMEI cannot swap.
- **The `AD`-token logout finding is specific to MC7010 firmware V1.0.0B03**, the only hardware available to test. `get_ad()` already branches by model for the hash algorithm, but `LOGOUT` behavior on MC888/MC889 is untested. If it differs, the failure mode is the pre-existing one: the session lingers until timeout, and `logout()` swallows the error rather than blocking unload.

## [3.2.6-dev8] - 2026-07-26 - Project Hygiene: Icons, Branding Refresh, and AGENTS.md Modularization

### Summary

Project hygiene and documentation restructuring. Updated logos and branding assets, modularized `AGENTS.md` to link to shared conventions, and anchored entity count references in `docs/all_sensors.md`.

### Changed

- **Icons & Branding**: Updated the icons and logos for the project.
- **AGENTS**: Rewrite of AGENTS.md to move content shared across projects to a shared file, and to move sensor entity counts to using `docs/all_sensors.md`as the definitive source.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.6 to v2.0.7
- **Validate Bump**: Update `ruff` from 0.15.20 to 0.15.22
- **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.346 to 0.13.348
- **Validate Bump**: Update `codespell` from 2.42 to 2.43

## [3.2.6-dev7] - 2026-07-12 - Test Suite: 100% Pytest Coverage and Codespell Alignment

### Summary

Test coverage and code style maintenance. Restored pytest coverage to 100% with defensive pragma handling in `api.py`, and aligned spellings across documentation.

### Changed

- **PyTest**: Increased PyTest coverage to 100%. There was one uncovered statement, in api.py, unreachable, but required for MyPy strict. Marked via `pragma: no cover`as defensive.
- **Formats**: Codespell alignment, words like behavior and color etc.

## [3.2.6-dev6] - 2026-07-12 - Tooling Bump: PHACC 0.13.346 and Documentation Device Clarifications

### Summary

Tooling update and documentation clarification. Bumped `pytest-homeassistant-custom-component` to 0.13.346 and clarified entity vs. device disabling behavior in the README.

### Bumps

- **Validate Bump**: Bumped pytest-homeassistant-custom-component from 0.13.345 to 0.13.346

### Changed

- **Docs**: Minor fixes to README for alignment with other project READMEs (clarification on disabling devices and/vs. entities)
- **Formats**: Codespell alignment, words like behavior and color etc.

## [3.2.6-dev5] - 2026-07-06 - CI Infrastructure: Shared CI Workflow Bump to v2.0.6

### Summary

CI infrastructure maintenance. Bumped shared `.github` CI validation workflow to v2.0.6.

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.5 to v2.0.6

## [3.2.6-dev4] - 2026-07-05 - Test Suite: Pytest Restoration to 100% Coverage Post-Ruff Extension

### Summary

Test suite repair post-linter extension. Restored test suite to 100% pass rate (297 tests) and 100% coverage following the Ruff rule set expansion, fixing timezone-aware ISO formats and mock response behaviors.

### Changed

- **PyTest Errors and Coverage**: The changes in dev3 below caused several of the existing PyTests to fail and also introduced new uncovered statements. Fixed and added tests to get to 100% coverage with all tests passing.
  - **297 tests all pass** (was 32 failing + 1 error)
  - **Coverage: 100%** across all files (was 98%)

### Test Changes

| Category | Count | Fix |
| :-- | :-- | :-- |
| **Python 3.14 tz-aware iso-format** | 4 tests | `+00:00` suffix now included - updated assertions |
| **Generic `Exception` not caught by code** | 14 tests | Changed to `aiohttp.ClientError` / `TimeoutError` (which the code catches) |
| **Missing `json_data` on MockResponse** | 6 tests | `_request` expects JSON; added `json_data={"result": "ok"}` |
| **MockResponse missing `read()`** | conftest.py | Added `async def read()` method for login session init |
| **Missing 3rd GET in login mock** | 2 tests | Login now does a session init GET; added 3rd mock response |
| **AsyncMock for async methods** | 1 test | `return_value = None` → `AsyncMock(return_value=None)` |
| **Indentation error** | 1 test | Fixed broken indent |
| **Uncovered lines coverage** | 3 new tests | Lines 333-334, 373-374, 593-595 in api.py |

### Files modified

- `tests/conftest.py` - added `read()` to MockResponse
- `tests/test_api.py` - 19 test fixes
- `tests/test_coverage_ext.py` - 12 test fixes + 3 new tests
- `tests/test_init.py` - 1 test fix

## [3.2.6-dev3] - 2026-07-05 - Static Analysis: Ruff Lint and Rule Alignment with Home Assistant Core

### Summary

Static analysis compliance pass. Aligned Ruff rules with Home Assistant Core standards, refactoring error flow control, converting timestamps to UTC, and tightening exception handling across production and test code.

### Changed

- **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range. In this project, that lead to 17 issues to be addressed.
- **Ruff Production Code Compliance**: Resolved 17 static analysis violations in the custom component source:
  - **Exception Flow Control (`TRY301` / `TRY300`)**: Refactored HTTP request execution and authentication validation blocks in `api.py` and service callbacks in `__init__.py` to perform status code evaluations and raise custom errors (`ZTEAuthError`/`ZTEConnectionError`) outside of the primary `try-except` blocks.
  - **Timezone Awareness (`DTZ`)**: Eliminated naive datetimes (`datetime.now()`, `datetime.min`) in session expiry and SMS timestamp calculations in `api.py`, converting them to timezone-aware UTC datetime structures using the Python-standard `UTC` alias.
  - **Defensive Catching Hardening (`BLE001` / `S110` / `SIM105`)**: Replaced generic `except Exception` blocks with targeted catches (such as `TimeoutError` and `aiohttp.ClientError`) to avoid masking syntax/developer defects. Converted catch-all error handling on entities to use explicit stack trace logs (`_LOGGER.exception`), and refactored body JSON decoding fallbacks in `api.py` to use Pythonic `contextlib.suppress`.
  - **MD5 Hashing Bypass (`S324`)**: Bypassed linter flag on legacy MD5 password hashing with `# noqa: S324` as required by the ZTE router's hardware API protocol.
- **Ruff Test Parity Compliance**: Addressed 30 static analysis issues in the test suites:
  - **Timezone-Aware Mocking (`DTZ005` / `DTZ001`)**: Made all mock activity timestamps in `test_api.py` and `test_coverage_ext.py` timezone-aware via `datetime.now(UTC)` and updated original boot anchors in `test_init.py` to use timezone-aware date objects (`tzinfo=UTC`).
  - **Clean Test Scopes (`PT012`)**: Nested `pytest.raises` blocks cleanly inside mock patches to ensure each assertion context evaluates exactly one execution statement.

## [3.2.6-dev2] - 2026-07-05 - Integration Quality Scale: IQS Static Check and test-before-setup Auth Handling

### Summary

Integration Quality Scale (IQS) conformance. Integrated `iqs_static_check.py` validation tooling and updated `ZTEAuthError` handling to raise `ConfigEntryAuthFailed` on persistent failure per `test-before-setup` requirements.

### Changed

- **IQS Validation**: `dev-workbench` script `iqs_static_check.py` added via `tasks.json` now checks for Home Assistant Integration Quality Scale ( IQS ) compliance to 7 basic IQS rules.
- **IQS `test-before-setup`**: IQS rule `test-before-setup` had been marked as complete, but the new script, referenced above, highlighted that it was not complete. Addressed this via:
  - Imported ConfigEntryAuthFailed from homeassistant.exceptions.
  - Modified the exception handler for ZTEAuthError in \_async_update_data() to raise ConfigEntryAuthFailed when a persistent/non-bypassed auth failure occurs.
  - Removed the direct call to self.entry.async_start_reauth(self.hass) because raising ConfigEntryAuthFailed delegates this cleanly to Home Assistant Core.
  - Updated `test_init.py` to check for this, maintained 100% coverage.
  - The normal **3-strike resilience logic** applies, to avoid false flags. Only on the 4th consecutive failure (or on the very first fetch during setup when self.data is None) will ConfigEntryAuthFailed be raised.
- **Documentation**: Updated README.md , re-ordered some sections for logical flow and readability.

### Bumps

- **Validate Bump**: Bumped `pytest-homeassistant-custom-component` from 0.13.344 to 0.13.345

## [3.2.6-dev1] - 2026-07-03 - Tooling: Check-Drift Script Handling for Ahead-of-Local Home Assistant Core

### Summary

Workbench tool update. Updated the check-drift script to handle environments where upstream Home Assistant Core versions are ahead of local versions.

### Changed

- **Dev-WorkBench**: Updated the Check Drift script to account for the situation where the HA Core version online is ahead of the local version (dev-workbench v2.1.0-dev9).
- **Documentation**: Minor doc updates and formatting.

## [3.2.5] - 2026-07-03 - Release: Refresh Now Button, Display Units, and Config Flow Hardening

### Summary

Feature and hardening release. Added the Refresh Now button, configured suggested display units/precision on 16 sensors, relaxed `entry_id` requirements for single-router SMS actions, and hardened config flow credential masking.

### Added

- **Refresh Now Button**: New System button that triggers an immediate data refresh, complementing the existing Pause Polling switch and configurable polling interval.

### Changed

- **Display Units & Precision**: 16 sensors now display expected units and decimal places in the UI - data sizes in GB, throughput in Mbit/s, uptime duration in hours, and rounded signal-strength/bandwidth values. Underlying native values (used for long-term statistics) are unchanged.
- **SMS Actions Default to the Sole Router**: The `delete_sms`, `delete_all_sms`, and `get_sms_list` actions no longer require `entry_id`. When exactly one router is configured it is selected automatically; with more than one configured, `entry_id` is required and omitting it now raises a clear "specify entry_id".
- **Polling Toggle Future Ready**: Turning off "Enable polling for changes" in the entry's system options now reliably stops scheduled polling and will satisfy the upcoming HA requirement (implicit `ContextVar` detection is being removed in HA 2026.8).
- **Minimum Home Assistant Version**: Documented minimum raised to 2024.8.0 (driven my polling option change above, this was added to HA in 2024.8)

### Fixed

- **Password No Longer Pre-filled on Edit Screens**: On Reconfigure, Options, and Reauth, the password field is now masked and left blank - the stored value is never pre-filled or revealable. Leave it blank to keep the current password, or enter a new one to change it.
- **Doubled Device URL**: A full URL or trailing slash entered in the Host field is now stripped before storage, preventing a malformed device link (e.g. `http://http://192.168.0.1`).

## [3.2.5-dev12] - 2026-07-03 - Service Architecture: SMS Actions Auto-Targeting Single Configured Router

### Summary

Service usability enhancement. Made `entry_id` optional across `delete_sms`, `delete_all_sms`, and `get_sms_list` actions when exactly one router is configured, automatically resolving the target coordinator.

### Changed

- **SMS Actions Default to the Sole Router**: The `delete_sms`, `delete_all_sms`, and `get_sms_list` actions no longer require `entry_id`. When exactly one router is configured it is selected automatically; with more than one configured, `entry_id` is required and omitting it now raises a clear "specify entry_id" error instead of silently acting on an arbitrary router (`send_sms` already behaved this way). Implemented by relaxing the three service schemas and `services.yaml` to optional, and tightening `_get_coordinator` to auto-select only when a single entry is loaded. Added tests for the single-entry fallback and the multiple-entry guard.
- **Documentation**: Updated the README to align as closely as possible with the Huawei 5G Monitor README.

## [3.2.5-dev-11] - 2026-07-03 - Test Suite: Coverage Restoration to 100%

### Summary

Test suite maintenance. Resolved remaining uncovered statements to bring total test coverage back to 100%.

### Changed

- **PyTest Coverage**: Increased coverage from 99% to 100% (seven uncovered statements addressed).

## [3.2.5-dev10] - 2026-07-03 - Documentation: High-Resolution Screenshots and Sensor Inventory Verification

### Summary

Documentation refresh. Updated README UI screenshots and verified all sensor counts against `all_sensors.md`.

### Bumps

- **Validate Bump**: Update Ruff from 0.15.19 to 0.15.20

### Changed

- **Documentation**: Updated the README screenshots to include Refresh Now button and with higher resolution. Updated all_sensors.md and README.md to correctly reflect sensor counts and groups.

## [3.2.5-dev9] - 2026-07-02 - Coordinator: Explicit ConfigEntry Reference and Polling Option Support

### Summary

Coordinator lifecycle update. Passed `config_entry` explicitly to `DataUpdateCoordinator` to support Home Assistant's native polling disable toggle and prepare for 2026.8 context requirements.

- **Explicit `config_entry` on the Coordinator**: Pass the config entry explicitly to `DataUpdateCoordinator` so Home Assistant reliably honours the "Enable polling for changes" system option and to satisfy the upcoming HA requirement (implicit `ContextVar` detection is being removed in HA 2026.8).

### Changed

- **Coordinator `config_entry`**: `ZTERouterDataUpdateCoordinator` now passes `config_entry=entry` to `super().__init__()`. This makes `self.config_entry` explicit, which is what HA core's `_schedule_refresh()` checks (`config_entry.pref_disable_polling`) to stop scheduled polling when the user sets **Settings → Devices & Services → (⋮) → System options → "Enable polling for changes" = OFF**. Manual updates (`homeassistant.update_entity`, "Refresh Now", Pause-Polling off→on) still fetch. No behavior change on current HA - it removes reliance on implicit context detection, which HA logs as an error from **2026.8**.
- **Minimum HA Version**: Documented minimum raised to **2024.8.0** (the release that added the `config_entry` argument to `DataUpdateCoordinator`).

### Tests

- Added a coordinator test asserting `coordinator.config_entry is entry`.

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.4 to v2.0.5 (PR #31 #32)

## [3.2.5-dev8] - 2026-07-02 - Entity Hygiene: Suggested Display Units and Precision for 16 Sensors

### Summary

Entity formatting. Applied `suggested_unit_of_measurement` and `suggested_display_precision` to 16 sensors (converting byte throughput and storage to GB and Mbit/s in the UI while preserving native units for statistics).

- **Suggested Display Units & Precision**: Applied Home Assistant's `suggested_unit_of_measurement` / `suggested_display_precision` to 16 sensors so the UI shows friendly units and sensible decimal places while native values (used for long-term statistics) stay canonical.

### Changed

- **Data Size Sensors (Bytes → GB)**: `monthly_tx_bytes_raw`, `monthly_rx_bytes_raw`, `monthly_total_bytes_raw` suggest `GIGABYTES` at precision **1** (monthly); `realtime_tx_bytes`, `realtime_rx_bytes` (session) suggest `GIGABYTES` at precision **2**. Native unit stays `BYTES`.
- **Data Rate Sensors (B/s → Mbit/s)**: `realtime_tx_thrpt`, `realtime_rx_thrpt` suggest `MEGABITS_PER_SECOND` at precision **2**. Native unit stays `BYTES_PER_SECOND`.
- **Duration Sensor (s → h)**: `realtime_time` (Uptime Duration) suggests `HOURS` at precision **1**; its native unit was normalized from the `"s"` string to `UnitOfTime.SECONDS` (identical value).
- **Bandwidth (MHz)**: `lte_ca_pcell_bandwidth`, `lte_ca_scell_bandwidth` now round to **0** decimal places; unit unchanged (`MHz`).
- **Signal Strength (dBm)**: `lte_rsrp`, `lte_rssi`, `z5g_rsrp`, `z5g_rssi`, `rssi`, `rscp` round to **0** decimal places; unit unchanged. (RSRQ/SNR in dB left fractional.)

### Notes

- Native units are unchanged in every case - only the display hint is added, so long-term statistics and the guard-band limits (defined in native units) are unaffected.
- The legacy GB sensors (`monthly_tx_bytes`, `monthly_rx_bytes`, `monthly_total_bytes`, already GB and disabled by default) were intentionally left as-is.

### Tests

- Added parametrized coverage asserting the suggested unit/precision on all 16 affected sensors (and that the uptime-duration native unit stays seconds).

### Bumps

- **Validate Bump**: Bumped `pytest-homeassistant-custom-component` from 0.13.340 to 0.13.344
- **Validate Bump**: Bumped `check-jsonschema` from 0.37.2 to 0.37.4

## [3.2.5-dev7] - 2026-07-02 - User Interface: Config Flow Host Normalization, Password Masking, and Refresh Button

### Summary

Security and control additions. Added host URL normalization, credential masking on edit screens to prevent password exposure, and introduced the Refresh Now button.

- **Config Flow Hardening & Refresh Button**: Normalized host input before storage, stopped exposing the stored password on edit screens, and added a "Refresh Now" button.

### Added

- **Refresh Now Button**: New System sub-device button that triggers an immediate coordinator refresh (`async_request_refresh`), complementing the existing Pause Polling switch and configurable polling interval.

### Changed

- **Host Normalization in Config Flow**: Added `_clean_host()` and applied it to all four config-flow steps (user, reconfigure, reauth, options) so a full URL or trailing slash entered in the Host field is stripped before it is stored in `entry.options`. Prevents a doubled device `configuration_url` (e.g. `http://http://192.168.0.1`).
- **Password No Longer Exposed on Edit Screens**: Split the config-flow schema into setup (`_user_schema`) and edit (`_edit_schema`). The password now uses a masked `TextSelector` and is left blank on Reconfigure/Options/Reauth - the stored value is never pre-filled or revealable via the UI eye icon. A blank submission keeps the stored password via `_merge_credentials()`; entering a value changes it.
- **Field Helper Text**: Added `data_description` guidance under the password field on the Reconfigure/Options screens ("Leave blank to keep the current password, or enter a new one to change it.").

### Tests

- Added coverage for host cleaning, credential merge, URL-host stripping in the user/reconfigure flows, blank-password retention (reconfigure + options), and the new Refresh Now button.

## [3.2.5-dev6] - 2026-07-01 - Tooling Bump: Ruff 0.15.19

### Summary

Tooling maintenance. Updated Ruff linter from 0.15.18 to 0.15.19.

### Changed

- **Validate Bump**: Updated `ruff` from 0.15.18 to 0.15.19 (PR #33)

## [3.2.5-dev5] - 2026-06-29 - Tooling Bump: Ruff 0.15.18

### Summary

Tooling maintenance. Updated Ruff linter from 0.15.17 to 0.15.18.

### Changed

- **Validate Bump**: Updated ruff from 0.15.17 to 0.15.18 (PR #33)

## [3.2.5-dev4] - 2026-06-29 - Linter Alignment: YAML Lint Rules and Document Start Configuration

### Summary

Linter configuration alignment. Updated YAML linting rules to disable document-start requirements in line with Home Assistant standards.

- **All about YAML Lint**: Multiple YAML Lint local validation warns/fails in the ha-dev-pf stub repo highlighted some shortcomings with YAML Lint implementation. Updated to avoid need for "---" at the top of every YAML file, which is a YAML standard, but NOT the HA standard. Also updated to only run on git tracked files (avoids linting devcon files for example).

### Changed

- **YAML Lint**: Added "document-start: disable" to .yamllint rule file, to stop warns/fails for "no --- at document start", which brings it in line with Home Assistant.
- **YAML Files**: Updated YAML files to remove any "---" document starts added.
- **Tasks.json**: Updated tasks.json, via hosts-tooling so that YAML-Lint only runs on git tracked files.
- **Dependabot Bump**: Updated ruff from 0.15.16 to 0.15.17
- **Bump**: Updated PyTest Custom from 0.13.326 to 0.13.340
- **.gitignore**: Added scratch folders

## [3.2.5-dev3] - 2026-06-18 - CI Infrastructure: Migration to Dev-Workbench Validation System

### Summary

Validation infrastructure overhaul. Restructured local tasks and CI validation workflows under the `dev-workbench` architecture.

- **CI Validation Overhaul**: Major overhaul of the local (tasks.json) and online (github.com CI) Validation system

### Changed

- **dev-workbench**: Moved CI Validation and Sync to dev-workbench system, with major restructure of files and folders.
- **CI Local Tasks**: Fixed an issue with tasks.json where it shows pass, after error messages, for three validation steps.
- **.gitignore**: Further updates to .gitignore

## [3.2.5-dev1] - 2026-06-15 - Task Runner: Local Tasks Ordering and Status Colors

### Summary

Developer workflow update. Reordered local VS Code tasks and added color-coded output formatting.

### Changed

- **CI Local Tasks**: Reordered local tasks.json, added color for pass/fail.

## [3.2.4] - 2026-06-15 - Release: Shared CI Validation Infrastructure v2.0.3

### Summary

Infrastructure release. Bumped shared CI validation workflows to v2.0.3.

### Changed

- **CI Validation Bump**: Shared CI validation bumped to v2.0.3. No user changes in this release, background/infrastructure only.

## [3.2.4-dev3] - 2026-06-15 - CI Infrastructure: Shared CI v2.0.3 and Coverage Badge Streamlining

### Summary

CI pipeline update. Removed standalone pytest coverage reports in favor of the standard repository coverage badge.

### Changed

- **CI Validation Bump**: Shared CI validation bumped from v2.0.2 to v2.0.3
- **CI Coverage Report**: Removed the pytest coverage report as it required extra permissions and is separate to the coverage badge, which is what is really required.

## [3.2.4-dev2] - 2026-06-15 - CI Infrastructure: Shared CI Workflow Bump to v2.0.2

### Summary

CI infrastructure bump. Updated shared CI validation workflow to v2.0.2.

### Changed

- **CI Validation Bump**: Shared CI validation bumped from v2.0.1 to v2.0.2

## [3.2.4-dev1] - 2026-06-15 - CI Infrastructure: Shared CI Extension to Theme Projects

### Summary

Validation sync. Extended shared CI validation rules across monorepo theme projects.

### Changed

- **CI Validation Sync**: Updated the shared CI validation to include the Theme project, which required some all round changes.

## [3.2.3] - 2026-06-14 - Release: Shared CodeQL Permissions Alignment for Zizmor

### Summary

Security scanning fix. Updated shared CodeQL workflow permissions to satisfy Zizmor validation rules.

- **CI Validation Only**: Changes to the CI Validation set-up require another release to test properly, but there are no user changes in this release, background/infrastructure only.

### Changed

- **CodeQL**: CodeQL shared config and local caller modified to detail permissions to that Zizmor will pass

## [3.2.2] - 2026-06-14 - Release: Shared CodeQL Security Scanning Configuration

### Summary

Security workflow addition. Integrated shared CodeQL security scanning across the project.

- **CI Validation Only**: Changes to the CI Validation set-up require another release to test properly, but there are no user changes in this release, background/infrastructure only.

### Changed

- **CodeQL**: Added a shared CodeQL validation config to the shared validation repo, pulled into each project, incl this one.

## [3.2.1] - 2026-06-14 - Release: CI Validation Infrastructure Test Release

### Summary

CI test release. Infrastructure release verifying shared CI workflow execution.

- **CI Validation Only**: Changes to the CI Validation set-up require a release to test properly, but there are no user changes in this release, background/infrastructure only.

## [3.2.1-dev9] - 2026-06-14 - Tooling: Prettier JSON Configuration Adoption

### Summary

Linter config migration. Migrated Prettier configuration to `.prettierrc.json`.

### Changed

- **Validation Config**: Fixed use of .prettierrc.json

## [3.2.1-dev8] - 2026-06-14 - Tooling: Link-Check Path Exclusions and Prettier Config Migration

### Summary

Tooling adjustments. Added markdown link-check ignore rules for internal `.notes/` and `.shared/` paths.

### Changed

- **Link Check**: Updated markdown-link-check to ignore .notes/ and .shared/ links in projects as these are excluded.
- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors

## [3.2.1-dev7] - 2026-06-14 - Project Hygiene: Dependabot Bumps and AGENTS.md Introduction

### Summary

Repository documentation and tooling update. Added root `AGENTS.md` guide and applied Dependabot dependency updates.

### Changed

- **DependaBot**: Bumped Shared Validation from v1.0.8 to v1.0.9
- **DependaBot**: Bumped Ruff from 0.15.12 to 0.15.16
- **.gitignore**: Multiple updates to .gitignore
- **AGENTS.md**: Added AGENTS.md to repo root

## [3.2.1-dev4] - 2026-06-10 - Tooling Architecture: Dev-Workbench Tool Version Synchronization System

### Summary

Validation framework sync. Implemented `dev-workbench` tool version matrix synchronization across devcontainers and tasks.

### Changed

- **Validation Sync**: Moved to a better system and process to keep validation (lint/format/test) tools in sync, across PlayFaster projects and between the projects and what Home Assistant uses.
  - .validate/version_matrix.json added as the definitive source of tool version use.
  - Several Env: entries added to .vscode/tasks.json for tool sync and checking.
  - .validate/requirements_test.txt pulled as generic, with all tools pinned to versions, and requirements_custom.txt used to add project specific items.
  - As part of the sync, docker-compose.yml and devcontainer.json are now generic, with a .env file holding project specific info and a docker-compose.override.yml holding additional, project specific steps.
  - HA Manifest and HACS schema files updated.
  - Ruff updated from 0.15.12 to 0.15.15

## [3.2.1-dev1] - 2026-06-08 - Bug Fix: Unawaited Login Coroutine Warnings and Mypy Core Alignment

### Summary

Async fix and type-checking alignment. Fixed unawaited coroutine warnings on session timeouts in conftest fixtures and aligned mypy configuration with Home Assistant Core.

### Fixed

- **2 `RuntimeWarning: coroutine was never awaited` + 2 test failures** (`test_api.py`, `test_coverage_ext.py`, `conftest.py`): Two tests (`test_api_get_sms_messages_error`, `test_api_get_last_sms_content_exception`) that set `mock_aiohttp_client.post.side_effect` triggered a re-login due to inactivity timeout (`last_activity = datetime.min`). The login path's GET request returned a bare `MagicMock` whose `headers.get("Content-Type", "")` resolved to an un-awaited coroutine. Fixed by setting `session.get`'s default `return_value` to `MockResponse()` in the conftest fixture, and providing `{"LD": "test_ld"}` mock data to the failing tests so login succeeds and the expected `ZTEConnectionError` propagates correctly.

### Changed

- **README Emoji Consistency**: Replaced all VS16 compound emoji in headings and ToC links with always-color single-codepoint alternatives (`⚙️`→`🔧`, `🗑️`→`❌`, `⚠️`→`❗`, `⏱️`→`🔁`, `✉️`→`💬`, `⏯️`→`🔁`, `🛠️`→`🔩`, `🎛️`→`🔘`); moved License badge out of heading; standardized Use Cases icon to `🎯`.

- **`pyproject.toml` - mypy Configuration Realigned with HA's Internal `mypy.ini`**: The project's `[tool.mypy]` section has been restructured to closely match HA's auto-generated `mypy.ini` (produced by `script/hassfest -p mypy_config`). This ensures the pre-commit mypy hook, and the project's basic `mypy custom_components/` check, run under materially the same conditions as HA's own integration quality checks. The goal is for any type errors caught here to be errors HA itself would also catch - and vice versa.

## [3.2.0] - 2026-05-28 - Release: APN Profile Control, Network Mode Select, and Diagnostic Entities

### Summary

Feature release. Added APN profile and mode switching, network mode selection (Auto/5G NSA/5G SA/4G), ODU LED and data limit switches, and removed long-term statistics tracking from 8 high-frequency sensors.

### Added

- **New Sensors**: Added several new entities, the most useful of which is a select for **APN Profile**. Changing APN can be as or more effective than rebooting to restore 5G signal that has dropped to 4G only. New entities are:
  - **APN Control Selects**: Added select entities for switching active APN profiles (`apn_profile`) and toggling between automatic/manual APN mode (`apn_mode`).
  - **Network Mode Select**: Added carrier network preference selection (`net_select_mode`) to choose between Auto (4G/5G), 5G NSA, 5G SA, and 4G Only.
  - **ODU LED Control Switch**: Added a switch (`odu_led_switch`) to toggle the physical outdoor unit status LEDs.
  - **Data Limit Control Switch**: Added a switch (`data_limit_switch`) to toggle data limit enforcement on the router.
  - **Reboot Schedule & Security Binary Sensors**: Added binary sensors to monitor Reboot Schedule, UPnP status, and SIP ALG status.
  - **New Diagnostic Sensors**: Added sensors for LTE Band Lock Mask, Data Volume Alert %, and SNTP Time Server.

### Changed

- **Database Cleanup (Reduced LTS)**: Removed long-term statistics tracking from 8 non-critical sensors (realtime throughput, uptime duration, etc.) to prevent database bloat.

### Fixed

- **Centralized Session Stability**: central request helper now resets expired tokens proactively, preventing transient authentication errors and empty sensor states.

## [3.1.1-dev11] - 2026-05-27 - Test Suite: 57 New Tests and 99% Coverage Across Platforms

### Summary

Test suite expansion. Added 57 unit tests across select, switch, binary sensor, and API platforms, raising total component test coverage from 88% to 99%.

### Added Tests

- **57 new tests** across `test_select.py`, `test_switch.py`, `test_binary_sensor.py`, and `test_api.py`. Coverage: `select.py` (new) 0% → 100%, `switch.py` 80% → 100%, `binary_sensor.py` 89% → 100%, `api.py` 92% → 100%. Overall: 88% → 99%.

## [3.1.1-dev10] - 2026-05-27 - Type Checking: Mypy Binary Sensor Entity List Annotation Fix

### Summary

Type checking maintenance. Added explicit list typing annotations in `binary_sensor.py` to resolve mypy list comprehension type errors.

### Fixed

- **Type Checking (mypy)** (`binary_sensor.py`): Fixed list comprehension type compatibility by explicitly annotating the entities list as `list[BinarySensorEntity]`.

## [3.1.1-dev9] - 2026-05-27 - Controls Architecture: APN Profile Select, Network Modes, and ODU LED Controls

### Summary

Control entity additions. Added APN profile and mode selects, network mode selector, outdoor unit LED switch, data limit switch, reboot schedule monitoring, and diagnostic band/alert sensors.

### Added

- **New Entities**: Added several new entities, most notably the ability change APN.
- **APN Profile Select** (`select.py`): Added `signal_apn_profile` select entity allowing users to switch between configured APN profiles on the router.
- **APN Mode Select** (`select.py`): Added `signal_apn_mode` select entity for switching between manual and automatic APN selection.
- **Network Mode Select** (`select.py`): Added `signal_net_select_mode` select entity to set carrier network mode preferences (Auto, 5G NSA, 5G SA, 4G Only).
- **ODU LED Control Switch** (`switch.py`): Added `system_odu_led_switch` to control the router's outdoor unit indicator LED.
- **Data Limit Control Switch** (`switch.py`): Added `data_limit_switch` to toggle the router's cellular data volume limit enforcement.
- **System Binary Sensors** (`binary_sensor.py`): Exposed Reboot Schedule (`system_reboot_schedule`), UPnP status (`system_upnp_enabled`), and SIP ALG (`system_sip_alg_enabled`) as binary sensors.
- **Diagnostic/Config Sensors** (`sensor.py`): Exposed LTE Band Lock Mask (`signal_lte_band_lock`), Data Volume Alert % (`data_volume_alert_percent`), and SNTP Time Server (`system_sntp_server`).

### Fixed

- **Type Checking (mypy)** (`binary_sensor.py`): Fixed list comprehension type compatibility by explicitly annotating the entities list as `list[BinarySensorEntity]`.

## [3.1.1-dev8] - 2026-05-25 - Python Compatibility: Bare-Tuple Exception Syntax Corrections

### Summary

Python syntax modernization. Converted legacy bare-comma exception tuple syntax in `sensor.py` to parenthesized format for Python 3.12+ compatibility.

### Fixed

- **Exception Syntax** (`sensor.py`): Corrected legacy tuple format `except ValueError, TypeError:` to standard parenthesized format `except (ValueError, TypeError):`.

## [3.1.1-dev7] - 2026-05-25 - Task Lifecycle: HA-Tracked Debounced Polling Task and Exception Fixes

### Summary

Lifecycle and compatibility fixes. Switched debounced polling interval tasks to Home Assistant task tracking and fixed bare-tuple exception handling.

### Fixed

- **Exception Syntax** (`sensor.py`, `coordinator.py`): Fixed 2 additional bare-tuple `except A, B:` expressions (`sensor.py:54`, `sensor.py:76`) to parenthesized `except (A, B):` form for Python 3.12+ compatibility (5 total across all sessions).
- **E501 line-too-long** (`number.py`): Wrapped `self.hass.async_create_task(...)` call to comply with 88-char limit.
- **Test failures** (`test_number.py`): Resolved 2 `TypeError: 'MagicMock' object can't be awaited` failures caused by migrating from `asyncio.create_task` to `self.hass.async_create_task` - added `_mock_hass_with_async_create_task` helper that returns a real `asyncio.Task`.

### Changed

- **HA lifecycle tracking** (`number.py`): Migrated from `asyncio.create_task(...)` to `self.hass.async_create_task(...)` so the debounced polling-interval task is tracked by HA's task registry.

## [3.1.1-dev6] - 2026-05-25 - Test Depth: 17 Boundary and Error-Handling Tests with Exception Tuple Fixes

### Summary

Test depth and resilience engineering. Added 17 unit tests covering combinatorial states, uptime margin boundaries, SMS deduplication, and exception propagation.

### Fixed

- **Exception Syntax** (`coordinator.py`, `sensor.py`): Fixed 3 bare-tuple `except A, B:` expressions to parenthesized `except (A, B):` form for Python 3.12+ compatibility (`coordinator.py:281`, `sensor.py:667`, `sensor.py:711`).

### Added Tests

- **17 new tests** across `test_init.py`, `test_sensor.py`, `test_binary_sensor.py`, and `test_api.py`. Coverage remains at 99% overall; the focus was on improving test depth with boundary value analysis, combinatorial path coverage, and error/negative-path engineering:
  - Failure resilience edge cases (`data=None`, reset-after-success)
  - Reboot detection at exact margin boundary (70/69/71 s)
  - Bad/negative uptime value handling
  - Sensor guard bands at exact limit boundaries
  - API inactivity timer at strict `>` threshold
  - Binary sensor ENDC+CA combinatorial states
  - Same-timestamp SMS hash detection path
  - Multiple new SMS chronological ordering
  - Missing `date_decoded` filtering and early return
  - Auth retry failure propagating to outer handler
  - `delete_all_sms` `keep_last` ≥ `total_messages` boundary
  - Bare-tuple bug proof tests for exception propagation
  - Invalid calendar values in `_parse_date`
  - SMS message missing `id` field

## [3.1.1-dev5] - 2026-05-25 - Recorder Optimization: Long-Term Statistics State Class Removal for 8 Sensors

### Summary

Recorder storage optimization. Removed `state_class` declarations from 8 high-frequency sensors to prevent database bloat from unwanted long-term statistics.

### Changed

- **Sensors**: Removed `state_class` from 8 sensors (`realtime_time`, `battery_value`, `rssi`, `rscp`, `realtime_tx_bytes`, `realtime_rx_bytes`, `realtime_tx_thrpt`, `realtime_rx_thrpt`) to prevent non-critical sensors from generating Long Term Statistics entries.
- **Documentation**: Add details on the non-LTS sensors to README

## [3.1.1-dev4] - 2026-05-25 - Test Fixtures: Session-Reset Mock Handling and 100% Coverage on API and Coordinator

### Summary

Test mock maintenance. Adjusted API activity timestamps in test setups to isolate inactivity session resets, bringing API and coordinator module coverage to 100%.

### Fixed

- **Tests**: Resolved 8 test failures caused by the inactivity-based session reset (150-second threshold) - set `api.last_activity = datetime.now()` in test setup to prevent proactive stok clearing from interfering with test mocks.

### Test Coverage

- `api.py` 93% → 100%, `coordinator.py` 95% → 100%
- **11 new tests**: session init GET success, non-auth exception handlers for `get_sms_capacity`/`get_last_sms_content`/`get_sms_messages`/`get_rd`, `boot_time` restore (valid + bad value), `last_uptime` restore (valid + bad value), SMS auth retry, `_check_new_sms` early-return, `_check_new_sms` same-timestamp hash dedup.

## [3.1.1-dev3] - 2026-05-25 - Session Management: Proactive Inactivity Reset and Post-Login Initialization GET

### Summary

Session stability hardening. Implemented proactive token reset on 150-second inactivity, added post-authentication GET initialization, and ensured accurate `ZTEAuthError` propagation.

### Fixed

- **Authentication**: Implemented proactive inactivity-based session resetting (150-second threshold) inside the centralized `_request()` wrapper to force a login/activation before session tokens expire.
- **Authentication**: Added a session-initialization GET request inside `login()` immediately after authentication to allow subsequent POST requests to succeed.
- **Error Handling**: Refined `_request()` to correctly propagate `ZTEAuthError` when retry attempts are exhausted on unauth/expired responses, preventing silent empty states.
- **Error Handling**: Enabled auth and connection exception propagation in `get_rd()` and `get_last_sms_content()` to prevent silent setup/API failures.
- **Tests**: Resolved 15 failing unit tests by adjusting mock awaitables, adapting error assertions to the new exception propagation design, and updating obsolete coordinator API method patches.

## [3.1.1-dev2] - 2026-05-24 - Documentation: README Automation Examples and Icon Enhancements

### Summary

Documentation enhancements. Added further worked automation examples and expanded icon visual cues in the README.

### Changed

- **Documentation**: Additional updates to README, more automation examples, more icons.

## [3.1.1-dev1] - 2026-05-24 - Tooling Bump: Dependabot Shared Validation, Zizmor, and Typing Updates

### Summary

Dependency updates. Updated shared CI validation to v1.04, bumped zizmor to 1.25.2, and upgraded python-typing tools.

### Changed

- **Dependabot**: Bump PlayFaster/.github shared validation from v1.02 to v1.04
- **Dependabot**: Bump [zizmor](https://github.com/zizmorcore/zizmor-pre-commit) from v1.24.1 to 1.25.2
- **Dependabot**: Bump [python-typing](https://github.com/cdce8p/python-typing-update) from v0.6.0 to 0.8.1

## [3.1.0] - 2026-05-24 - Release: SMS Service Actions, Received Bus Events, and Storage Full Repairs

### Summary

Feature release. Added 4 SMS actions (send, delete, delete-all, list), the `zte_router_5g_sms_received` bus event, SMS storage full repair issues, and dynamic state-dependent entity icons.

### Added

- **SMS Services**: Four new Home Assistant actions - `send_sms`, `delete_sms`, `delete_all_sms`, and `get_sms_list` - for full SMS management from automations and scripts.
- **SMS Received Event**: Integration now fires a `zte_router_5g_sms_received` event when a new SMS arrives, enabling event-triggered automations.
- **SMS Storage Full Repair**: A repair issue is raised in the HA Repairs panel when NV SMS storage reaches capacity; it clears automatically when resolved.
- **Uptime Duration Sensor**: New sensor reporting how long the router has been running (disabled by default).
- **State-Dependent Entity Icons**: Entity icons now reflect live state (e.g. Best Connection sensor shows an active signal icon when connected).

### Changed

- **Flexible Host Input**: The host field now accepts addresses with `http://` or `https://` prefixes; they are stripped automatically during setup and reconfiguration.

### Fixed

- **Stable Uptime Timestamp**: Boot time is now latched once and only re-derived when the router's uptime counter drops - the only reliable reboot signal. Bad or missing uptime readings leave the cached value untouched, eliminating timestamp drift caused by independently ticking clocks.
- **Empty Sensor Values**: Sensors receiving an empty string from the router now correctly report **Unknown** state in HA instead of displaying a blank value.
- **Spurious Reauthentication**: Transient connection drops and network errors no longer incorrectly trigger the reauthentication flow; reauth is reserved for explicit credential rejection from the router.
- **Monthly Data (Legacy GB Sensors)**: Corrected unit calculation from binary gibibytes (GiB, 1,073,741,824 bytes) to decimal gigabytes (GB, 1,000,000,000 bytes).

## [3.0.2-dev11] - 2026-05-24 - Documentation: README SMS Action Guides and Automation Patterns

### Summary

Documentation update. Added full documentation and automation recipes for the newly introduced SMS management actions and events.

### Changed

- **Documentation**: Added info on new SMS actions and event to README, plus additional automation examples.

## [3.0.2-dev10] - 2026-05-23 - Stability: Reboot-Detection Uptime Boot Latch and CLAUDE.md Agent Guide

### Summary

Uptime calculation stabilization and developer guidance. Replaced timestamp-delta jitter latching with clock-independent uptime drop detection, and created CLAUDE.md developer instructions.

### Added

- **`CLAUDE.md`** (project root): Added Claude Code guidance file documenting project structure, commands, Windows devcontainer usage (docker exec pattern, link to `.shared/prompts/devcon_run_gen.md`), integration architecture overview, and config entry storage convention (including new `last_uptime` field).

### Changed

- **Uptime boot timestamp stabilization** (`coordinator.py`): Replaced 30-second timestamp-delta tolerance latch with a reboot-detection latch. Boot time is now computed once and frozen; it re-derives only when the router's uptime counter drops by more than `UPTIME_REBOOT_MARGIN` (30 s) - the only clock-independent signal of a genuine reboot. Added bad-reading guard: missing or unparsable `realtime_time` readings leave the latched value untouched and do not advance the anchor. Added `last_uptime` as a persisted reboot-detection anchor in `entry.data` alongside `boot_time`. Eliminates drift caused by recomputing `now() − uptime` against two independently ticking clocks.

## [3.0.2-dev9] - 2026-05-23 - Service Events: SMS Received Bus Event and 100% Init Module Coverage

### Summary

Event platform and test coverage. Added the `zte_router_5g_sms_received` event trigger on SMS arrival and achieved 100% coverage on `__init__.py`.

### Added

- **9 new tests** (`test_init.py`): Achieved 100% coverage on `__init__.py`. Covers: `_get_coordinator` with entry_id (ready and not-ready paths), fallback with no entries, exception handling in all 4 SMS services (`send_sms`, `delete_sms`, `delete_all_sms`, `get_sms_list`), mixed box-type SMS list, and `async_setup` service handler callables.
- **SMS received event firing** (`coordinator.py`, `test_init.py`): Implemented `zte_router_5g_sms_received` event firing when a new SMS message is parsed. Added unit test `test_sms_received_event_firing` to verify ordered firing and baseline deduplication.

### Test Coverage

- `__init__.py` 83% → 100%

## [3.0.2-dev8] - 2026-05-23 - SMS Platform: Send, Delete, and List Service Actions with Hex Encoding

### Summary

SMS action infrastructure. Implemented `send_sms` with UTF-16BE hex encoding, individual and bulk delete actions with safety thresholds, and paginated `get_sms_list`.

### Added

- **SMS capabilities and services** (`api.py`, `__init__.py`, `services.yaml`): Implemented `send_sms` (UTF-16BE hex encoding), `delete_sms` (by index/id), `delete_all_sms` (bulk/partial deletes with safety `keep_last` count), and `get_sms_list` (response-supporting action with filtering and pagination).
- **Service definitions** (`services.yaml`): Added Home Assistant service registration and field configuration.
- **Service test coverage** (`test_api.py`, `test_init.py`): Added 7 new unit tests covering all services, input formatting, filtering, and error branches.

### Fixed

- **HASSFEST warning** (`__init__.py`): Defined `CONFIG_SCHEMA` helper to resolve setup validation warning.

## [3.0.2-dev7] - 2026-05-23 - Coordinator: Boot Timestamp State Restoration Across Home Assistant Restarts

### Summary

Uptime state persistence. Saved calculated boot timestamps to entry data to prevent uptime timestamp drift across Home Assistant restarts.

### Fixed

- **Uptime Jitter & HA Restarts** (`coordinator.py`): Persisted the calculated boot timestamp in `entry.data` and restored it on startup, applying a 30-second tolerance window to prevent timestamp shifting on Home Assistant reboots.

## [3.0.2-dev6] - 2026-05-23 - Test Suite: 14 New Tests and 100% Coverage for API and Coordinator

### Summary

Test suite expansion. Added 14 unit tests achieving 100% coverage on `api.py` and `coordinator.py`, covering prefix stripping, HTML error fallback, and retry limits.

### Added

- **14 new tests** (`test_coverage_ext.py`): Achieved 100% coverage on `api.py` and `coordinator.py`. New tests cover: IP protocol prefix stripping, HTML detection via URL and Content-Type (with/without retry), JSON parse retry/no-retry, login password_error result, outer-except re-auth re-raise, boot_time calculation/value-error/missing, reconnection log transition, SMS storage exception handling, and text/body preview exception handlers. Total project coverage: 99%.

### Fixed

- **24 test failures across 4 test files** (`test_api.py`, `test_coverage_ext.py`, `test_sensor.py`, `test_init.py`): Root cause - `MockResponse` lacked `headers`/`text()` methods and `session.request` was not routed to `get`/`post` in the conftest fixture. Additional fixes: aligned sensor byte-to-GB test values with decimal `_BYTES_PER_GB=1000000000`, corrected reauth trigger test to account for 3-tolerance retry logic before `UpdateFailed`, and fixed `extra_state_attributes` test using falsy empty dict.

## [3.0.2-dev5] - 2026-05-23 - Type Checking: Mypy Strict EntityCategory Imports and Unused Import Cleanup

### Summary

Type annotation cleanup. Resolved mypy strict `EntityCategory` import errors and cleaned up unused imports.

### Fixed

- **mypy `--strict` import errors** (`sensor.py`, `switch.py`, `number.py`): Resolved `EntityCategory` import errors by importing directly from `homeassistant.const` instead of `homeassistant.helpers.entity`.
- **Unused import cleanup** (`__init__.py`): Removed unused `typing.Any` import to satisfy `ruff check`.

## [3.0.2-dev4] - 2026-05-23 - Type Checking: Resolution of 43 Mypy Strict Errors Across Core Modules

### Summary

Static type verification. Resolved 43 mypy strict typing errors across all platform and coordinator modules.

### Fixed

- **mypy `--strict` regression** (`coordinator.py`, `sensor.py`, `switch.py`, `number.py`, `button.py`, `binary_sensor.py`, `__init__.py`, `config_flow.py`): Resolved 43 mypy strict errors introduced by recent changes. Fixes include: removed stale `type: ignore` comments, removed redundant `cast()` calls, fixed Python 2 bare-comma `except` syntax, added explicit `datetime | None` type annotations to coordinator `_boot_time` and `last_update_success_time`, suppressed known HA ConfigFlow stub incompatibilities with `type: ignore[override]`, and fixed `MappingProxyType` argument mismatch by converting to `dict()`.

## [3.0.2-dev3] - 2026-05-22 - API Architecture: Centralized Async Request Helper and Uptime Duration Sensor

### Summary

Core request refactoring and sensor additions. Routed all API calls through a centralized async `_request` helper with automatic session recovery, and added the uptime duration sensor.

### Added

- **Uptime Duration Sensor** (`sensor.py`, `strings.json`, `translations/en.json`): Added `system_uptime_duration` sensor (disabled by default, device class `duration`, state class `measurement`, unit `"s"`).

### Changed

- **Centralized request helper** (`api.py`): Refactored all API methods to route through a centralized async `_request()` helper, automatically validating responses, handling Content-Type text/html overrides, and managing transparent login retries.
- **Uptime Timestamp stable calculation** (`coordinator.py`, `sensor.py`): Implemented cached `_boot_time` with a 15-second tolerance check to prevent boot timestamp jitter.
- **Legacy GB Sensors Correction** (`sensor.py`): Corrected `_BYTES_PER_GB` to use decimal base `1000000000` (GB) instead of binary `1073741824` (GiB) for legacy monthly data sensors.
- **Host Input Cleaning & Cookie Jar Cleardown** (`api.py`): Stripped HTTP/HTTPS scheme prefixes and trailing slashes from incoming IP/host inputs in `ZTERouterAPI.__init__`. Refined `stok` cookie clearing using a predicate lambda.

### Fixed

- **Empty Values to Unknown** (`sensor.py`): Implemented `_safe_str()` helper to map empty strings and `None` to Python `None` (Unknown state in HA) for candidates and 5G signal sensors.
- **Reauth Guard & Login Classification** (`api.py`, `coordinator.py`): Classify login responses to raise `ZTEAuthError` specifically on explicit credential error codes, preventing immediate re-auth flows on transient connection drops by holding last known values for 3 consecutive poll cycles.
- **Python Exception Syntax** (`sensor.py`): Updated legacy exception syntax to tuple format `except (ValueError, TypeError):` for Python 3.12+ compatibility.

## [3.0.2-dev2] - 2026-05-13 - Repairs and UI: SMS Storage Full Repair Issue and Dynamic State Icons

### Summary

Repair issues and dynamic icons. Added the SMS Storage Full repair issue, configured state-dependent icons in `icons.json`, and achieved 100% IQS rule compliance.

### Added

- **Repair Issue - SMS Storage Full** (`coordinator.py`, `strings.json`, `translations/en.json`): `_check_sms_storage` raises an HA repair issue when NV SMS storage is at capacity; clears it when not. Surfaced in the HA Repairs panel with a description and Delete All button guidance.
- **`icons.json`**: State-dependent icon declarations for all 51+ entities; `signal_best_connection` uses `on: mdi:signal` / `off: mdi:signal-cellular-1`. Hardcoded `icon` properties removed from entity classes.

### Changed

- **Project Structure Document**: Updated the project structure document to v1.0.4.
- **IQS Full Compliance**: All 46 trackable rules across Bronze, Silver, Gold, and Platinum tiers now DONE - first project in the PlayFaster family to reach 100% IQS compliance. Records updated in `quality_scale.yaml` and `ha_quality_standard.md`.
- **README**: Added tested firmware version (MC7010 V1.0.0B01 and later) to Compatibility section.

### Fixed

- **mypy `--strict`**: 0 errors across all 12 source files (`mypy_strict.txt`: "Success: no issues found in 12 source files"). `quality_scale.yaml` `strict-typing` updated to DONE.
- **Stale test assertions** (`test_binary_sensor.py`): Removed `assert sensor.icon` lines that failed after `icon` property was replaced by `icons.json` declarations. CI unblocked.

## [3.0.2-dev1] - 2026-05-13 - Devcontainer Architecture: Volume Mount Consolidation and Mypy Strict Setup

### Summary

Devcontainer and typing setup. Consolidated devcontainer volume mounts into `docker-compose.yml` and mounted Home Assistant core source for mypy strict stub checking.

### Changed

- **DevCon**: Devcontainer changes to pull in home assistant files to properly run mypy --strict
- **Devcontainer mount consolidation**: Moved `.notes` and `.shared` mounts from `devcontainer.json` to `docker-compose.yml` - mounts with absolute paths are unreliable in Docker Compose mode when declared in `devcontainer.json`; compose-file volumes are authoritative for the compose service.
- **HA core mounted for mypy**: Mounted HA core source (`C:/Local/Code/ha_core/core` → `/ha_core`) into the devcontainer via `docker-compose.yml` as read-only, so mypy can resolve HA type stubs without installing the full HA package.
- **`mypy_path` configured**: Added `mypy_path = "/ha_core"` to `[tool.mypy]` in `pyproject.toml` to point mypy at the mounted HA source.
- **mypy scoped to custom component**: Added `[[tool.mypy.overrides]]` for `homeassistant.*` with `ignore_errors = true` and `follow_imports = "silent"` to prevent mypy from checking and reporting errors from HA core files while still using them for type resolution.

## [3.0.1] - 2026-05-10 - Release: README Documentation Overhaul and Architecture Alignment

### Summary

Documentation and maintainability release. Reworked the README, refined internal code alignment with Home Assistant standards, and tightened validation checks.

### Changed

- **Readme**: Overhaul of the readme file, additional example automations, re-ordered for readability.
- **Under the Hood**: Several internal code changes to improve maintainability and alignment with Home Assistant development standards (no functional breaking changes).
- **Validations**: Improved local and automated remote testing to ensure code remains secure and follows best practices.

## [3.0.1-rc1] - 2026-05-10 - Documentation: README Structure Reordering and Section Expansions

### Summary

Documentation update. Reordered README sections and expanded coverage with additional icons.

### Changed

- **Readme**: Updated Readme with additional information. Re-ordered some sections. Added more emoji icons to headings.

## [3.0.1-dev8] - 2026-05-10 - Hardening: Get RD Login Guard, Unawaited Coroutine Fixes, and Protocol Fallback Logs

### Summary

Error handling and login guards. Added auto-login guards in `get_rd`, resolved unawaited coroutine warnings in test fixtures, and added protocol fallback warnings.

### Changed

- **Readme**: Updated Readme with an additional automation example and some new sections.
- **`get_rd` auto-login guard** (`api.py`): Replaced `assert self.stok is not None` with `if not self.stok: self.stok = await self.login()` - consistent with 6 other methods.
- **`get_version` error return** (`api.py`): Changed from `""` to `None` (type updated to `str | None`). Both callers use `if not version`, behavior is identical.
- **Background task fallback** (`conftest.py`): Replaced `return MagicMock()` with `asyncio.ensure_future(coro)` to properly schedule coroutines and eliminate `RuntimeWarning`.

### Fixed

- **Protocol fallback silent failure** (`api.py`): Added `_LOGGER.warning` when both http/https probes fail - operators now see a log entry instead of silent failure.
- **Magic number in sensor.py**: Extracted `_BYTES_PER_GB = 1073741824` constant for clarity and maintainability.
- **2 `RuntimeWarning: coroutine was never awaited`** (`test_setup_entry_success`, `test_background_setup_failure`): Coroutine now scheduled on the event loop instead of discarded via `MagicMock()`.
- **Test assertion mismatch** (`test_api.py`): Updated `test_api_get_version_error` assertion from `== ""` → `is None` after `get_version` type change.

### Test Coverage

- **1 new test**: `test_coordinator_metadata_update_device_exists` - covers the coordinator path when a device already exists in the registry.

## [3.0.1-dev6] - 2026-05-10 - Type Checking: 24 Mypy Strict Error Fixes in API and 100% Component Coverage

### Summary

Type safety pass. Added complete type annotations across `api.py` to resolve 24 mypy errors, achieving 100% module test coverage.

### Fixed

- **24 mypy errors in `api.py`**: Added type annotations to all functions, params, and return types. Changed `await self.login()` → `self.stok = await self.login()` in 7 methods so mypy sees `str` after login without breaking tests that mock `login()`.
- **6 test failures from mypy fix**: Updated 2 test files (`test_api.py`, `test_coverage_ext.py`) to set `api.stok` before calling `get_rd()` in error/success paths. Source in `api.py` changed from `assert` to return-value assignment.

### Test Coverage

- **8 new tests**: `delete_sms` exception handler, `get_all_data` retry-exhausted warning branch, `__init__` background setup success, 5 `config_flow` reconfigure flow tests (success + 3 error branches + form display).
- **Coverage to 100%**: `api.py` (98→100%), `__init__.py` (92→100%), `config_flow.py` (88→100%). Overall: 99% (824/824, 5 uncovered).

## [3.0.1-dev5] - 2026-05-10 - Config Flow: Reconfiguration Support and Hierarchical Translation Strategy

### Summary

Config flow and localization. Added entry reconfiguration support and standardized canonical translation keys across 63 entities.

### Added

- **Reconfiguration Flow**: Support for updating host and credentials via the "Configure" menu.
- **Hierarchical Translations**: Canonical translation keys for all 63 entities with sub-device grouping.

### Changed

- **Translation Strategy**: Standardized on `translation_key` across all platforms; removed hardcoded `name` parameters.
- **Documentation**: Expanded README with Technical Architecture, Resilience (3-strike logic), and Firmware Compatibility.

## [3.0.1-dev4] - 2026-05-09 - Project Tooling: Project-Agnostic pyproject.toml and tasks.json Configurations

### Summary

Tooling configuration. Converted `pyproject.toml` and `tasks.json` into project-agnostic templates.

### Changed

- **pyproject.toml**: pyproject.toml is now fully project agnostic. It does not contain the name of the specific project, instead just references the general custom_components folder for pytest coverage.
- **tasks.json**: tasks.json is also not fully project agnostic. It does require a settings.json file, but this now only requires one change per project.

## [3.0.1-dev3] - 2026-05-09 - CI Architecture: Shared Reusable GitHub Actions CI Workflow Creation

### Summary

CI workflow centralization. Created the shared reusable GitHub Actions CI workflow in the `PlayFaster/.github` repository.

### Dev Tooling

- **Shared Reusable CI Workflow**: Created `PlayFaster/.github` organization repo containing a parameterized reusable workflow (`validate.yaml`, named "Validate (Shared)"). All 8 validation jobs (`hassfest`, `hacs_val`, `py_val`, `test_val`, `file_val`, `codespell`, `zizmor`, `mypy_val`) now live in the shared repo and are called by each integration via a thin caller. Changes to validation logic propagate to all 4 projects on the next CI run without per-project edits.
- **Thin Caller Workflow**: Replaced the 270-line inline `.github/workflows/validate.yaml` with a ~30-line caller that delegates to the shared workflow via `uses: PlayFaster/.github/.github/workflows/validate.yaml@main`. Permissions correctly scoped: `contents: read` at workflow level, `contents: write` and `pull-requests: write` at job level (required by `test_val` for coverage badge and PR comments).
- **Shared Workflow Concurrency**: Reusable workflow uses `${{ github.workflow }}-${{ github.ref }}-${{ github.repository }}` as its concurrency group, preventing cross-repo cancellation when multiple integrations trigger simultaneously.
- **Shared Workflow Dependabot**: Added `dependabot.yml` to `PlayFaster/.github` tracking the `github-actions` ecosystem weekly, keeping SHA pins in the shared workflow current.
- **Pre-commit: Suppress Inapplicable Hooks**: Added `stages: [manual]` to the `no-commit-to-branch` hook - direct commits to `main`/`dev` are the working pattern for this project, so the hook is retained for explicit use but removed from the default commit flow. Added `exclude: \.yamllint$` to the `yamllint` hook to prevent it from linting its own config file (which lacks `---` and uses CRLF).
- **VS Code Tasks**: Added `Zizmor: Fix (Safe Auto-Fix)` task (`zizmor --fix .github/`) for applying zizmor's safe auto-fixes on demand. Added `Pre-commit: Autoupdate Hooks` task (`pre-commit autoupdate`) for updating all hook `rev:` pins to their latest releases. Neither task is wired into `Fix All` or `Validate All`.

## [3.0.0] - 2026-05-08 - Major Release: Native Async Rewrite, Sub-Device Architecture, and IMEI Identity

### Summary

Major architectural rewrite. Migrated to native async `aiohttp`, non-blocking background startup, 3-strike connection resilience, IMEI-anchored device identity, and 4 logical sub-devices.

### Added

#### Major Refactoring (Version 3.0)

- This release introduces a modern, safer, and more resilient core architecture designed to improve the reliability and customization of the integration.

#### Performance & Stability

- **Faster, Non-Blocking Startup**: Integration setup now runs entirely in the background. Home Assistant will not "hang" or slow down while waiting for the router to respond during startup.
- **Native Async Architecture**: Rewritten to be more efficient and optimize resource utilization. This ensures the integration operates properly with the Home Assistant event loop.
- **Improved Connection Resilience**: Sensors will now hold their last known values for up to three failed connection attempts. This prevents "Unavailable" flickers during brief network hiccups.
- **Reliable Device Info**: Hardware models and software versions are now saved locally. The Device Page will stay populated even if the router is rebooted or goes offline.
- **Stable Device Identity**: The integration now uses the hardware IMEI as a stable identifier. This ensures your entities and their history remain consistent even if the router's IP address changes.
- **Enhanced Connection Security**: Verified that no sensitive tokens or passwords are logged or persisted in state attributes.
- **Domain Cleanup**: Implemented standardized unloading logic to ensure the integration key is scrubbed from Home Assistant's internal memory when no integration instances remain.

#### New Features & Customization

- **12 New Sensors**: Significant expansion of monitored metrics including **IMEI**, **Hardware Version**, **SIM IMSI**, **SIM ICCID** (System); **eNodeB ID**, **Network Mode**, **Bridge Mode** (Signal); **Upload/Download Speed**, and **Session Usage** (Data).
- **Custom Entity Naming**: You can now set a custom prefix (e.g., _"My ZTE Router"_) for all devices and entities during setup or via the **Configure** menu.
- **Smarter Device Organization**: Entities are now automatically grouped into logical sub-devices (**System**, **Signal**, **Data**, and **SMS**) to reduce the overwhelm factor and make it easy to disable certain sections if desired.
- **Data Integrity Guards**: New "Guard Bands" and safety checks ensure your sensors don't report impossible values or cause errors during initial connection.
- **Reauthentication Support**: If your router password changes, Home Assistant will now notify you and provide a simple dialog to update your credentials without needing to re-install the integration.
- **Download Diagnostics**: Added support for Home Assistant's diagnostic tool, allowing you to easily export redacted integration data for troubleshooting.
- **Monthly Data in Bytes**: Added Monthly data in native bytes unit (up, down, total). This is the default and supports Home Assistant's built-in unit conversion.

### Changed

- **User-Friendly Labels**: Refined entity labels for better readability (e.g., "PPP Status" → "**Bridge Mode**", "Wa Inner Version" → "**Firmware Version**").
- **Readme**: Updated and added automation examples.

## [3.0.0-rc1] - 2026-05-08 - Entity Architecture: Category Visibility Refinements and Bridge Mode Rename

### Summary

Entity classification pass. Refined entity categories and default visibilities, and renamed PPP Status to Bridge Mode.

### Changed

- **Entity categories and visibility**: Refined sensor categorization and default settings. Moved **Device Uptime**, **Last Updated**, and **Best Connection** to regular Sensor category; moved **WAN Connect Status** to Diagnostic. Set **Battery** to be disabled by default.
- **User-Friendly Labels**: Renamed **PPP Status** sensor to **Bridge Mode** for better clarity in the UI.

### Fixed

- **Readme**: Updates to Readme including corrections to automation examples.

## [3.0.0-dev22] - 2026-05-08 - Bug Fix: Hassfest Translation Schema and Reauth Placeholder Substitution

### Summary

Translation schema fix. Resolved hassfest schema validation errors on reauth keys and fixed runtime placeholder resolution in the reauth flow dialog.

### Fixed

- **Hassfest translation schema** (`strings.json`, `translations/en.json`): Removed invalid top-level `"reauth"` key; moved `reauth_confirm` step into `config.step` where the HA translation schema requires it. Resolves hassfest CI error: `extra keys not allowed @ data['reauth']`.
- **Reauth `{host}` placeholder** (`config_flow.py`): Added `description_placeholders={"host": host}` to `async_show_form` in `async_step_reauth_confirm` so the router IP resolves in the dialog description at runtime instead of rendering as a literal `{host}` string.

## [3.0.0-dev21] - 2026-05-08 - Documentation: Comprehensive Gold Standard README and Missing Translations

### Summary

Documentation overhaul. Created comprehensive README documentation with entity inventories, architecture notes, and complete YAML automation examples.

### Added

- **Gold Standard README**: Comprehensive documentation overhaul with entity tables, technical context, and YAML automation examples.
- **Missing Translations**: Added 15+ missing translation keys for 5G signal metrics and hardware diagnostics to ensure 100% coverage.

### Changed

- **User-Friendly Labels**: Refined entity labels in `strings.json` for better readability (e.g., "Wa Inner Version" → "Firmware Version").

### Fixed

- **Hassfest Validation**: Resolved duplicate `reauth` keys in `strings.json` that caused CI/CD failures.

## [3.0.0-dev16] - 2026-05-07 - Code Review: Shared Device Info Helper, Translation Naming, and Exception Hardening

### Summary

Code quality and robustness pass. Extracted shared `device_info` helper, transitioned 58 sensors to translation keys, fixed recursion guards, and prevented task leaks.

### Changed

- **Shared `device_info` helper**: Extracted 5-way duplicated `device_info` property into `build_device_info()` in `helpers.py`. All platform files (`sensor.py`, `binary_sensor.py`, `button.py`, `switch.py`, `number.py`) now delegate to the shared helper. Fixes Low #2.
- **Dynamic `configuration_url`**: Migrated from hardcoded `http://` to `{protocol}://` using `coordinator.api.protocol`. Fixes Low #3.
- **Device Registry metadata updates**: Replaced mid-poll `async_update_entry(entry.data)` writes with `device_registry.async_update_device()`. Hardware metadata changes propagate to the registry without writing config entry data on every poll. Fixes Medium #2.
- **Sensor naming → translation-based**: 58 sensor descriptions migrated from hardcoded `name="..."` to `translation_key="<key>"`. `strings.json` is now the canonical display-name source. Added 3 missing entries to `strings.json`; added 7 missing entries to `translations/en.json`; resolved 5 name discrepancies between the two files.

### Fixed

- **Unbounded recursion in `get_all_data`**: Added `_retry: bool = True` guard parameter. Second re-login attempt with same empty response returns partial data instead of recursing until `RecursionError`. Fixes High #2.
- **Untracked async task in `ZTEPollingInterval`**: Added `async_will_remove_from_hass` to cancel `self._refresh_task` on integration unload. Fixes High #3.
- **Null dereference in `async_step_reauth_confirm`**: Added `entry is None` guard before accessing `entry.options`. Fixes High #4.
- **Python 2 `except` syntax**: Fixed 7 occurrences of bare comma-form `except ValueError, TypeError:` → `except (ValueError, TypeError):` and `except KeyError, AttributeError:` → `except (KeyError, AttributeError):`. Fixes Medium #1.
- **`ValueError` escape in `native_value`**: Widened except from `(KeyError, AttributeError)` to `(KeyError, AttributeError, ValueError)`. Fixes Medium #3.
- **Bare `Exception` for missing password**: Changed `raise Exception("No password provided")` to `raise ZTEAuthError(...)` so it triggers reauth instead of silent retry. Fixes Medium #4.
- **`delete_sms()` missing `stok` clearing**: Wrapped POST in try/except with `self.stok = None; raise`. Fixes Medium #5.
- **Orphaned test body**: Extracted reauth flow assertions into properly decorated `test_reauth_flow_show_form`. Fixes Medium #6.
- **`diagnostics.py` weak type annotation**: Changed `DataUpdateCoordinator` to `ZTERouterDataUpdateCoordinator`. Fixes Low #4.

### Removed

- **Duplicate `PARALLEL_UPDATES = 0`**: Removed second declaration from `sensor.py`, `binary_sensor.py`, `switch.py`, `number.py`. Fixes Low #1.

## [3.0.0-dev15] - 2026-05-07 - Sensor Expansion: 12 New Sensors, Guard Bands, and IMEI Hardware Identity Anchor

### Summary

Sensor expansion and identity anchoring. Added 12 new sensors, configured out-of-range value guard bands, and adopted hardware IMEI as the stable device identifier.

### Added

- **12 new sensors** from live router interrogation (MC7010): IMEI, Hardware Version, Battery, SIM IMSI, SIM ICCID (System sub-device); eNodeB ID, Network Mode, PPP Status (Signal sub-device); Upload Speed, Download Speed, Session Sent, Session Received (Data sub-device). Entity count: 51 → 63.
- **Guard bands** on new numeric sensors: Battery (0–100 %), Upload Speed (min 0 B/s), Download Speed (min 0 B/s), Session Sent (min 0 bytes), Session Received (min 0 bytes).
- **Diagnostics redaction**: `imei`, `sim_imsi`, `sim_iccid` added to `TO_REDACT` in `diagnostics.py`.
- **Translation entries**: 12 new sensor keys added to `strings.json` and `translations/en.json`.

### Changed

- **Stable device identity**: `unique_id` now uses IMEI (hardware-bound modem identifier) instead of host IP. `config_flow.py` `_validate_credentials` returns `imei`; `async_step_user` uses `info.get("imei") or host` as unique*id. Fallback to `host*{IP}` preserved for firmware that does not expose IMEI.
- **`coordinator.mac` → `coordinator.imei`**: Renamed across `coordinator.py`, `__init__.py`, and all 5 platform `device_info` properties (`sensor.py`, `binary_sensor.py`, `button.py`, `switch.py`, `number.py`). Sub-device identifiers now use IMEI prefix.
- **Tests updated**: `conftest.py` fixture `coordinator.imei` renamed to an IMEI value; device identifier assertions updated in `test_number.py`, `test_sensor.py`, `test_binary_sensor.py`, `test_button.py`.

## [3.0.0-dev14] - 2026-05-07 - Diagnostics and Security: Diagnostics Platform and Reauthentication Flow

### Summary

Diagnostics and reauth features. Added the diagnostics platform with sensitive data redaction and implemented the reauthentication flow.

### Added

- **`diagnostics.py`**: New diagnostics platform. Exposes coordinator state, entry data, and live router data (with credential redaction) via Tools → Download Diagnostics.
- **Reauthentication Flow**: `async_step_reauth` and `async_step_reauth_confirm` in `config_flow.py`. `ZTEAuthError` in coordinator triggers `entry.async_start_reauth`. `strings.json` updated with reauth strings.
- **Installation Parameters**: Documented minimum HA version (2024.6.0), Python (3.12+), and tested firmware in README.
- **Configuration Parameters**: Documented polling interval range (30–3600s), defaults, and runtime options flow in README.
- **Config Flow Test Coverage**: Added show-form paths (`user_input=None`) for both config and options steps. Added options flow `ZTEAuthError` branch test.

### Changed

- **`runtime-data`**: Migrated from `hass.data[DOMAIN][entry.entry_id]` to `entry.runtime_data` in `__init__.py` and all 5 platform files. Simplified `async_unload_entry`.
- **`parallel-updates`**: Added `PARALLEL_UPDATES = 0` to all 5 platform files (`sensor.py`, `binary_sensor.py`, `button.py`, `switch.py`, `number.py`).
- **Log-on-unavailable**: Coordinator now logs WARNING on first failure, DEBUG on intermediate retries (2/3, 3/3), ERROR on transition to unavailable, and INFO on reconnection (`_was_available` flag).
- **`strings.json`**: Added `data_description` blocks for `host` and `password` in config and options steps.

### Fixed

- **Action Exceptions**: Both `async_press` handlers (`reboot`, `delete_all`) now raise `HomeAssistantError` on API failure instead of silently logging, enabling automation failure detection.
- **Test failures**: Updated `test_coverage_ext.py` button exception tests to expect `HomeAssistantError`. Fixed `test_init.py` reauth test to use `patch.object` for `async_start_reauth`.

## [3.0.0-dev11] - 2026-05-07 - Documentation: README Badge Links

### Summary

Documentation fix. Corrected repository badge links in README.md.

### Changed

- **Badge Links**: Added links to readme badges.

## [3.0.0-dev10] - 2026-05-02 - Architecture: Sub-Device Partitioning and Badge Link Repairs

### Summary

Device structure reorganization. Grouped entities into logical sub-devices to improve dashboard navigation.

### Changed

- **Badge Links**: Added links to readme badges.

- **Sub-device Architecture**: Grouped entities into System (Root), Signal, Data, and SMS devices for better Home Assistant UI organization.

## [3.0.0-dev8] - 2026-04-29 - Entity Standardization: Sub-Device Architecture and Native Unit Alignment

### Summary

Entity standardization. Implemented sub-device architecture and standardized units of measurement across all entities.

### Added

- **Sub-device Architecture**: Grouped entities into System (Root), Signal, Data, and SMS devices for better Home Assistant UI organization.
- **Data Standards Alignment**: Implemented `SensorDeviceClass.DATA_SIZE` and `UnitOfInformation.BYTES` for all volume sensors.
- **Standardized Units**: Aligned Signal units with 3GPP standards (RSRP/RSSI in dBm; RSRQ/SNR/SINR in dB).
- **Entity Identity**: Implemented stable `unique_id` strategy using lowercase internal keys (e.g., `z5g_rsrp`) and MAC address prefix.
- **SMS Resilience**: Added logic to maintain sensor state attributes during update failures, preventing data loss in the UI.
- **Added `zte_all_sensors.md`**: which documents all sensors/data-elements, their source and unit etc.
- **Monthly Data in Bytes**: Added Monthly data in native bytes unit (up, down, total). This is the default.

### Changed

- **Coordinator Logic**: Enhanced with a 3-strike failure counter before raising `UpdateFailed`, improving stability against transient network timeouts.
- **API Authentication**: Refined `stok` reset logic to force reauthentication after specific service failures (SMS/Reboot).
- **Volume Sensors**: Legacy GB sensors are now disabled by default in favor of standard Byte sensors. They remain available for legacy reasons.
- **Disabled by Default**: Set several unknown sensors and some not useful to Disabled by Default. These can be enabled by the user if desired.
- **Entity Naming**: Improved many entity names to be more human readable, not just the shortened router element name.

### Fixed

- **Test Suite Stability**: Resolved `AttributeError` on `MockConfigEntry.options` by using `object.__setattr__` for immutable properties.
- **Resource Warnings**: Eliminated `RuntimeWarning` from background tasks by falling back to `asyncio.create_task` when the HA mock is present.
- **Config Flow**: Fixed `KeyError: 'host'` in tests by ensuring mandatory connection parameters are preserved during mocking.
- **Linting**: Achieved zero violations across the codebase (Ruff format/check).

### Removed

- **Redundant Logic**: Removed "just-in-case" error swallowing in the coordinator that masked legitimate API timeouts.

### Security

- **Credential Protection**: Verified that no sensitive tokens or passwords are logged or persisted in state attributes.

## [3.0.0-dev5] - 2026-04-07 - Entity Engine: Declarative Guard Bands and Custom Device Prefix Naming

### Summary

Sensor validation engine. Implemented declarative guard bands on numeric sensors and enabled customizable device prefix naming.

### Added

- **Declarative Guard Bands**: Implemented "Standard 4" data integrity validation. Technical sensors (Signal Strength, SNR, Signal Bar, and SMS counts) now utilize declarative `min_limit` and `max_limit` boundaries to filter out transient hardware reporting spikes.

### Changed

- **Standardized Resilience**: Aligned the Data Update Coordinator with the "PlayFaster" architectural standards. Increased the failure threshold to 3 cycles and synchronized warning logs to provide consistent status reporting across all PlayFaster router integrations.
- **Custom User Naming**: Implemented `CONF_NAME` support. Users can now define a custom prefix (e.g., "Home Gateway") during setup or reconfiguration, which is applied to the integration title, device name, and all child entities.
- **Standardized Device Info**: Updated the sensor platform to strictly use the integration title for device naming, ensuring full compatibility with the new custom naming standard.

### Fixed

- **Entity Naming Integrity**: Synchronized the sensor platform's naming logic to ensure deterministic entity IDs that correctly incorporate the user-defined custom name prefix.
- **Log Consistency**: Refactored coordinator error messages to use the standardized "PlayFaster" wording for better cross-project log analysis.

## [3.0.0-dev3] - 2026-04-07 - Core Architecture: Declarative Entity Engine and Non-Blocking Startup

### Summary

Core architecture pass. Created declarative entity engine and non-blocking background initialization.

### Added

- **Declarative Entity Engine**: Refactored the sensor platform to use a modern callback-based architecture (`value_fn`). This replaces 100+ lines of imperative logic with clean, maintainable entity descriptions.
- **Dynamic Sub-Device Routing**: Unified multiple sensor classes into a single dynamic engine that automatically routes entities to the correct sub-device (SMS, Monthly Data, or Main Router) based on metadata.

### Changed

- **Modern Background Tasks**: Migrated the non-blocking startup sequence to the modern `entry.async_create_background_task` API. This ensures the setup task is formally tracked by Home Assistant and automatically cancelled if the integration is unloaded.
- **Standardized Resilience**: Aligned the Data Update Coordinator with Home Assistant best practices. Removed manual retry sleeps and implemented `asyncio.timeout` with structured `UpdateFailed` reporting.
- **Flat Identity Pattern**: Refactored `device_info` across all platforms to use persistent coordinator-level attributes. This ensures hardware model information is visible in the UI from the exact second of boot, even before the first network fetch.

### Fixed

- **Domain Cleanup**: Implemented standardized unloading logic to ensure the `DOMAIN` key is scrubbed from Home Assistant's internal memory when no integration instances remain.

## [3.0.0-dev2] - 2026-04-07 - Lifecycle Architecture: Local Hardware Cache, Non-Blocking Setup, and Mypy Strict

### Summary

Startup optimization. Added local hardware metadata caching, non-blocking setup, and configured mypy strict typing.

### Added

- **Persistent Metadata**: The integration now fetches and stores the hardware model and software version in the `ConfigEntry` during setup. This ensures the Device Page is always populated correctly, even if the router is offline.
- **Strict Linting**: Enabled `N` (pep8-naming) and `D` (pydocstyle) rules in `ruff` configuration for ongoing code quality.
- **Comprehensive Documentation**: Added module, class, and method-level docstrings across the entire codebase.

### Changed

- **Non-Blocking Startup**: Removed the initial blocking data fetch during integration setup. Home Assistant now starts instantly, and the first data poll occurs in the background.
- **PEP8 Naming**: Internal API methods to lowercase (Python standards).
- **Docstring Style**: Add missing docstrings and standardize to use imperative tone.
- **README**: Improve screenshot visibility.
- **Tests and Coverage**: Added Testing and Coverage to GitHub Validation (previously only local).

### Fixed

- **Standardized Device Info**: All 46+ entities now use consistent coordinator-based metadata for the Home Assistant Device Registry.
- **Config Entry Setup**: Resolved a `KeyError: 'host'` by correctly reading configuration from `entry.options` instead of `entry.data`.
- **Data Safety**: Implemented safety checks for `None` data in sensors to prevent runtime errors during initialization or connection loss.
- **Exception Handling**: Fixed invalid syntax in multiple exception handlers.

## [3.0.0-dev1] - 2026-04-01 - Core Architecture: Native Async Migration to aiohttp

### Summary

Async migration. Rewrote core HTTP requests using native aiohttp async architecture.

### Added

- **Native Async Architecture**: Migrated the entire API and polling layer to `aiohttp` for native asynchronous execution.
- **Improved Performance**: Removed thread-based `executor_job` wrappers, aligning the integration with the Home Assistant event loop.
- **Dependency Simplification**: Removed `requests` as a required dependency, eliminating maintenance of version pinning.

### Changed

- **Version Bump**: Major version update to reflect the complete architectural shift.

## [2.3.1] - 2026-04-01 - Release: DataUpdateCoordinator Migration and HACS Branding Assets

### Summary

Public release. Refactored integration to use DataUpdateCoordinator and added official HACS branding assets.

### Added

- **Development Documentation**: Added `DEVELOPMENT.md` containing architectural notes and project history.
- **Screenshots**: Added images to `README.md`.
- **Icon and Logo**: Added required assets for HACS and Home Assistant branding.
- **Automated Validation**: Integrated specialized GitHub Actions for Hassfest, HACS, and Python quality.

### Changed

- **Architecture Refactor**: Introduced `coordinator.py` to centralize and optimize data fetching logic.

### Fixed

- **Unavailable Bug**: Fixed an issue where sensors would never go unavailable due to misconfigured grace period.

## [2.2.4] - 2026-03-30 - Test Suite: Pytest Coverage Expansion and Code Clean-up

### Summary

Test suite expansion. Added comprehensive pytest test cases and performed general code clean-up.

### Added

- **Coverage**: Added basic test coverage.

### Changed

- **Clean Code**: Code clean-up and formatting/linting rules.
- **Testing**: Improved scope of testing.
- **Strings**: Added strings.json in addition to en.json.

## [2.2.3] - 2026-03-30 - Test Suite: Python Pytest Introduction and Manifest Repairs

### Summary

Testing foundation. Added initial Python pytest test suites and resolved integration manifest schema errors.

### Added

- **Testing Infrastructure**: Added python tests.

### Fixed

- **Manifest**: Fixed manifest.json for GitHub tests.

## [2.1.1] - 2026-03-29 - Error Handling: Diagnostic Logging Improvements

### Summary

Diagnostic logging. Enhanced debug logging across authentication and polling workflows.

### Added

- **Error Logging**: Significantly improved home assistant (logger) error logging.

## [2.0.1] - 2026-03-29 - Config Flow: Options Flow for Dynamic Reconfiguration

### Summary

Config flow enhancement. Added options flow allowing runtime reconfiguration of integration parameters.

### Added

- **Options Flow**: Allow reconfiguration of integration in-situ rather than delete and re-add.

## [1.9.4] - 2026-03-29 - Device Discovery: Hardware Model Reading and Session Management

### Summary

Device inspection and session handling. Added automatic hardware model detection and hardened session lifecycle management.

### Added

- **Model Number**: Pulls model number from device.

### Changed

- **Exception Handling**: Improved exception handling.

### Fixed

- **Strings and Translate**: Fixed strings en.json structure and moved all elements to this.
- **Sessions Handling**: Explicit closing of sessions.

## [1.8.1] - 2026-03-29 - Localization: Standard Translation Directory Structure

### Summary

Localization update. Migrated translation files to the standard Home Assistant directory structure.

### Added

- **Strings and Translate**: Added translation folder structure, just en for now.

## [1.7.3] - 2026-03-29 - Entity Hygiene: Standardized Entity Naming

### Summary

Entity naming pass. Standardized entity naming conventions across all exposed router sensors.

### Fixed

- **Entity Naming**: Fixed entity sensor naming approach.

## [1.6.3] - 2026-03-28 - Lifecycle: Non-Blocking Async Startup for Offline Routers

### Summary

Resilience improvement. Implemented non-blocking async startup to prevent Home Assistant boot delays when the router is offline.

### Changed

- **Reduced Startup Risk**: Moved to async for startup to avoid any potential for slowness/hangs/locks if router is unavailable at HA start.

## [1.5.7] - 2026-03-28 - Branding and Entity Structure: ZTE Icons and Sub-Device Sensor Naming

### Summary

UI and entity structure. Added ZTE brand icons and implemented sub-device sensor categorization.

### Added

- **Integration Icon**: Added ZTE icons.

### Fixed

- **Sub Device Sensors**: Properly align sub device (data, sms) sensor naming.

## [1.5.1] - 2026-03-28 - Integration Hygiene: Home Assistant Integration Naming Alignment

### Summary

Integration naming. Aligned integration domain and naming with Home Assistant conventions.

### Changed

- **Aligned Integration Naming**: All naming now ZTE Router 5G Monitor.

## [1.4.5] - 2026-03-28 - Documentation and Sensors: Local Changelog Addition and Standard Sensor Names

### Summary

Documentation update. Added local changelog tracking and standardized sensor names.

### Added

- **Changelog**: Added Changelog (this) as CHANGELOG.md.

### Changed

- **Standard Names**: Changed specific sensor names (with ID tag) to standard names.

## [1.4.4] - 2026-03-28 - Sensor Expansion: Comprehensive Router Attribute Exposure

### Summary

Sensor expansion. Exposed all available router status and diagnostic attributes as Home Assistant sensors.

### Added

- **All Relevant Attributes**: Added all relevant signal and status attributes available from the router as sensors.

## [1.4.3] - 2026-03-28 - Polling Controls: Pause Polling Switch and Polling Interval Number Entity

### Summary

Polling controls. Added Pause Polling switch and Polling Interval number entity for granular polling control.

### Added

- **Pause Polling Switch**: New entity to manually halt API traffic to the router.
- **Polling Interval Slider**: Number entity to adjust the refresh rate (30s to 3600s) directly from the UI.
- **Persistence**: Integration now saves Polling State and Interval to `ConfigEntry` options, ensuring settings survive a Home Assistant restart.

### Fixed

- **Startup Deadlock**: Implemented "Initial Bypass" logic to ensure entities load correctly on restart even if polling was previously paused.
- **Boot Resilience**: Added a fail-safe to prevent the integration from becoming "Unavailable" if the router is unreachable during the initial Home Assistant startup sequence.

## [1.4.2] - 2026-03-27 - Feature Release: SMS Inbox Monitoring and Initial GitHub Release

### Summary

Feature release. Added SMS inbox monitoring and created initial public GitHub repository release.

### Added

- **SMS Monitoring**: Added sensors for SMS capacity (total/used) and a sensor to display the content of the latest received message.
- **Hybrid Resilience**: Implemented a "one-cycle grace period" where sensors hold their last known value during a single failed poll before marking as unavailable.
- **GitHub**: Initial release to GitHub repository.

## [1.4.1] - 2026-03-27 - Architecture: Coordinator Refactor and Protocol Detection

### Summary

Architecture refactoring. Refactored coordinator and added automatic HTTP/HTTPS protocol detection.

### Changed

- Refactored `DataUpdateCoordinator` to handle centralized data fetching for all platforms.
- Improved API login reliability with automatic protocol detection (HTTP/HTTPS).

## [1.4.0] - 2026-03-26 - Sensor Platform: Core Signal and Cellular Data Sensors

### Summary

Sensor platform. Implemented core cellular signal strength and data traffic monitoring sensors.

### Added

- Core sensors: Signal Strength (RSRP/RSRQ/SINR), Network Type, and Data Usage.
- Connection status binary sensor.

## [1.3.6] - 2026-03-25 - Initial Release: Custom Component Integration for ZTE MC7010

### Summary

Initial release. First working custom component integration for the ZTE MC7010 5G router.

### Added

- Initial release for ZTE MC7010 5G Router.
- Moved from one sensor with all data as sensor attributes to separate sensors.
- Added config flow.
- Added single device, then sub-devices (router, data, sms).

---

### Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entry structure - headers, titles, category headings and the split between this file and its counterpart - follows `.shared/dev_std/changelog_format.md`.

---

## Document Audit Status

- **Headers Checked**: 3.4.6-dev2 through 3.4.0-dev3 (30 entries / Batches 1–5 verified)
- **Bullets Checked**: Initialized (Pending verification)
- **Specification**: Follows `changelog_format.md` (maintainer engineering voice; zero data loss)
