# Kavanah 1.0 · external beta · 30 December 2026

**Held before external distribution.** No upload, submission, invitation or production change. The approved private iPhone 1.0 (35) is unchanged. Private QA builds reuse 1.0 (35). No distribution number has been assigned.

## Source and evidence

- Isolated release branch `codex/kavanah-beta-1.0-20261229`, source `93b2a8679927f304b34a792ed8bd20bfa5d8c745`. This status also accompanies the separate September Documents branch.
- Reviewed patch `f01c12c911787147d0094a296321c9dae3c4ba574964397b37cf6f3ef14cd8a2` applied once at `9380e59` after checking all 15 preimages. All postimages and app/src matched. Lock SHA-256 `ca2404357b7497ac731ed148f13c6e0b3a90a46f7cd90869a4021cbed4c2d459`.
- Clean macOS install matched 1,433 packages, with 102 optional entries absent. The original candidate passed 425 unit and 127 mocked UI tests. Follow-up client passed typecheck, 470 unit, 131 mocked UI, 30 Node checks including the 10 regressions and a separate catalog check. The two Apple backend suites passed 46 and 19 synthetic checks. None establishes real provider revocation.
- Xcode 27.3 clean arm64 Release simulator build opened the sign-in screen. Pod versions matched Build 35. Only two path-derived checksums differed. No Metro server or port. iPhone and iPad support retained.
- Target today is Kavanah Staging, QA only, us-east-2. Read-only verification found nine migrations, RLS on three public tables and no storage buckets. No Development fallback. The owner selected a conversion plan only. A separate approval is needed for any live conversion after QA, encrypted backup, restore and isolation checks.
- Staging accepted Apple sign-in, followed by immediate logout. The new simulator build skips an unsupported credential-state query on simulators only. Hardware checks remain enabled. Verified the new build opens with the matching installed bundle. Earlier cold starts sometimes timed out. The signed-out screen can now appear during reminder cleanup. Account access still waits for cleanup. A persistent Apple session remains unproven.
- Google QA only. Created one web client in an unbilled project in Testing mode. Verified the Staging diff, Apple and Google enabled, and a real HTTP 302 to Google with the exact Staging callback, basic sign-in scopes and no offline access. No Gmail access, SMS or invites.
- Verified Release simulator signature, permissions, transport settings and installed bundle SHA-256 `6db755c7b5c40bdef93344d837b7598957271bd2917393f8d19d3d38c4702427`. Both providers and the disclosure were checked with live settings in light and dark appearances and with extra-large text on the preceding build. No visual override or startup trace remains.
- Verified Google login, current terms and a live Staging session using boolean-only checks. The old build stalled during native reminder cleanup. The new build cancels app-owned iOS reminders in bulk, bounds status reads and avoids unnecessary permission queries. The saved Google session opened Finish setup after simulator reboot and again after terminating and reopening the app, without another login.
- After setup, Staging confirmed both preferences were saved without returning their values. Relaunching the verified iOS 27 simulator build opened Today directly without a login, retry or repeated setup. Search found Shema and its tefillin step. Cancelling cleared the query. Friends showed Add friends and Find a friend. No invitations or sharing. Location was unavailable for local times. Hardware reminder delivery and two-account interaction remain unverified.

The installed app omits 18 unused icon fonts and includes updated offline notices. All 2,541 spoken rows have three text formats. Shema matches across both readers. These checks cover presence and consistency only.

## December 30 checks

- Private proposal and tests through `cab7afffaee98c97a633c6179db1d0a4e0337c08`. The application code is unchanged. A regression reproduced a missing account suspension check. The offline proposal now rejects suspended users and expired sessions before Apple revocation and again at deletion. All 30 Node checks passed, including synthetic deletion and replay, removal of the target profile, session and dummy credential, and preservation of the other profile and credential. No hosted changes.
- Reran 55 account tests and 19 mocked UI checks, all passed. Support, privacy and terms returned HTTPS 200 and linked to the feedback address. Delivery is unverified. The private review worksheet contains proposed corrections for synchronized preferences and private completion records.
- The arm64 iPhoneOS Release build succeeded with local development signing, using application source `93b2a86` and the same QA settings. App and widget signatures, team match to approved Build 35, profiles, shared group, Apple sign-in entitlement, transport and permission checks passed. Both are 1.0 (35), minimum iOS 16.4, iPhone and iPad. The 21 manifests declared no tracking. Device JavaScript SHA-256 `d69b3b94ad520a3ba97b8aa6efdec3c253d0b6a15905b520aa0c0e4fd8a1f994` contains the QA host and neither the Development nor remote translation hosts. This is a package inspection only. No installation, hardware acceptance or distribution signing yet.

## Next action

Open Kavanah in App Store Connect with the existing developer account. The TestFlight page redirected to sign-in. Verify the team, bundle, agreements, uploaded builds and external eligibility before choosing a distribution number. No new account is needed for this step.

The owner paused the simulator sign-in attempt. The separate simulator is shut down with data preserved. Resume the live deletion test only with a consenting, isolated test identity on a suitable test device. Never use personal or Google sessions for destructive checks.

Keep Google out of distribution pending cancellation, sign-out, linked-account isolation, deletion and privacy checks. The public policy still describes Apple-only sign-in and Development. The updated drafts remain private.

Remaining gates include live Apple exchange, revocation, deletion, renewed consent and two-account Friends, approved backend and policies, content rights, moderation, authenticated App Store Connect team and build checks, distribution signing, physical-device and iPad acceptance, five independent walks, reviewer access, final screenshots and owner authorization. External Beta App Review and link verification must precede sharing. Start with five known adults, cap 25. A public link can be forwarded. No public App Store submission.
