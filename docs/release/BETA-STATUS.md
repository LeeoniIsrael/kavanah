# Kavanah 1.0 · external beta · 29 December 2026

**Held before external distribution.** No upload, submission, invitation or production change. The approved private iPhone 1.0 (35) is unchanged. The simulator uses the same version number for QA. No distribution number has been assigned.

## Source and evidence

- Isolated release branch `codex/kavanah-beta-1.0-20261229`, source `39405279751f69ebd4a098b79dfacc295e56dee2`. This status also accompanies the separate September Documents branch.
- Reviewed patch `f01c12c911787147d0094a296321c9dae3c4ba574964397b37cf6f3ef14cd8a2` applied once at `9380e59` after checking all 15 preimages. All postimages and app/src matched. Lock SHA-256 `ca2404357b7497ac731ed148f13c6e0b3a90a46f7cd90869a4021cbed4c2d459`.
- Clean macOS install matched 1,433 packages, with 102 optional entries absent. The original candidate passed 425 unit and 127 mocked UI tests. Follow-up client passed typecheck, 463 unit, 131 mocked UI, 30 Node checks including the 10 regressions and a separate catalog check. The two Apple backend suites passed 46 and 19 synthetic checks. None establishes real provider revocation.
- Xcode 27.3 clean arm64 Release simulator build opened the sign-in screen. Pod versions matched Build 35. Only two path-derived checksums differed. No Metro server or port. iPhone and iPad support retained.
- Target today is Kavanah Staging, QA only, us-east-2. Read-only verification found nine migrations, RLS on three public tables and no storage buckets. No Development fallback. The owner selected a conversion plan only. A separate approval is needed for any live conversion after QA, encrypted backup, restore and isolation checks.
- Staging accepted Apple sign-in, followed by immediate logout. The new simulator build skips an unsupported credential-state query on simulators only. Hardware checks remain enabled. Verified the new build opens with the matching installed bundle. Earlier cold starts sometimes timed out. The signed-out screen can now appear during reminder cleanup. Account access still waits for cleanup. The latest cold launch reached sign-in without retry. A persistent session remains unproven.
- Google QA only. Created one web client in an unbilled project in Testing mode. Verified the Staging diff, Apple and Google enabled, and a real HTTP 302 to Google with the exact Staging callback, basic sign-in scopes and no offline access. No Gmail access, SMS or invites.
- Verified Release simulator signature, permissions, transport settings and installed bundle SHA-256 `46566c18fb2f4a364da6b0e0e8df3f93b5093e45ca72a8a623dcf557c054d7b4`. Both choices and the Google privacy notice appeared with real provider settings. Checked light and dark appearance and extra-large text with scrolling. No visual override.

The installed app omits 18 unused icon fonts and includes updated offline notices. All 2,541 spoken rows have three text formats. Shema matches across both readers. These checks cover presence and consistency only.

## Next action

On the QA simulator, review the terms and choose Continue with Google using a consenting account. Complete the real provider round trip. Verify a fresh Staging session, persistence, cancellation, sign-out and linked-account isolation. Keep Google out of distribution pending deletion and privacy checks. The public policy still describes Apple-only sign-in and Development. Private drafts have changed. No public deployment.

Apple lifecycle testing separately needs a consenting test Apple Account on the disposable simulator. Never revoke a personal account. Verify fresh Apple and staging session evidence before any activation. Keep secrets and codes out of chat.

Remaining gates include live Apple exchange, revocation, deletion, renewed consent and two-account Friends, approved backend and policies, content rights, moderation, authenticated App Store Connect team and build checks, distribution signing, physical-device and iPad acceptance, five independent walks, reviewer access, final screenshots and owner authorization. External Beta App Review and link verification must precede sharing. Start with five known adults, cap 25. A public link can be forwarded. No public App Store submission.
