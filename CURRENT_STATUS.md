# SPKM — Current Development Status

## Checkpoint 15 Disember 2026 — 3D Clay PWA v1.0.5 LIVE

- PWA `shafielegacy/SPKM` diterbitkan pada commit `e7f0971804703e957dad0691b6173f98762be5f3`, versi `v1.0.5`, cache `spkm-v17`. Kod portal GAS dan salinan PWA dalam repo sumber direkodkan pada commit `7c28c85949dfed74c580258201d9be06f271adb8`.
- Tema 3D Clay meliputi 10 panel PWA. Kemas kini termasuk transisi panel, popup login dan notifikasi di tengah skrin, indikator loading dashboard, serta animasi kiraan murid dan kutipan yuran. Animasi menghormati tetapan Reduce Motion.
- eSemak memaparkan kad loading dan spinner dalam Hasil Carian. Selepas 20 saat tanpa respons, UI memaparkan mesej untuk cuba semula. Respons lapuk diabaikan apabila carian lebih baharu dimulakan.
- Chrome lokal mengesahkan versi `v1.0.5` pada Pages. Loader eSemak disahkan pada paparan live dan pemilik mengesahkan UI dan animasi. Login Guru/Admin, penghantaran bayaran dan penjanaan resit tidak diuji dalam rollout ini.
- Portal Apps Script kekal pada deployment live versi 196. Fail `portal.html` telah dikemas kini dalam repo sumber. Project History menunjukkan `Code.gs` editor berbeza daripada versi live, jadi tiada versi GAS baharu diterbitkan dalam sesi ini.

## Checkpoint â€” 3 November 2026: Native eBayar preserves selected payment month (LIVE)

- **Issue:** When parents selected a prior payment month (for example October 2026) and searched/selected a child, the `Bayaran Untuk` dropdown could jump back to the current month (November 2026). The 30-second eBayar stats auto-refresh calls `initEbayar()`, which rebuilt the Native eBayar month options and reselected `serverMonthKey`.
- **Fix:** `index.html` stores `selectedPaymentMonth` before rebuilding the month options and restores it if the month remains available and not payment-blocked; otherwise the existing current-month fallback applies. This preserves an explicitly selected September/October month while allowing manual month changes.
- **Scope:** Native eBayar frontend only. Legacy Google Forms for Januaryâ€“August 2026, `portal.html`, `Code.js`, Google Sheets, GAS deployment, and payment submission logic were **not changed**. No Service Worker cache version bump was required for this patch; the existing network-first strategy remains.
- **Source:** `BurnDVS/SPKM-SyafieLegacy`, `main` commit `1c5f3b1` (`fix: preserve selected month in native eBayar`).
- **Production Pages/PWA:** `shafielegacy/SPKM`, `main` commit `d8655bb` (cherry-picked onto prior Pages checkpoint `69c368a`, not a cross-repository force push).
- **Validation:** `git diff --check` passed; only `index.html` changed (8 insertions, 1 deletion). Localhost browser and installed-phone PWA manual checks confirmed that October 2026 stayed selected after choosing **Muhammad Ayreel Aduka**, including the original no-month-jump scenario. The owner reported success on the phone PWA after release.
- **Validation boundary:** No live payment submission, duplicate-payment write, receipt generation, or full Septemberâ€“November regression suite was performed in this fix. No claim is made that individual payment records were reconciled. Dates and other previously documented checkpoints remain historical.
- **Operational note:** `origin` points to the BurnDVS source repository; `pages` points to the shafielegacy production Pages repository. Their histories diverge. Publish a minimal fix on top of current `pages/main` (as done using a detached release worktree); never `git push --force` or overwrite Pages with source `main`.

> **LAST VERIFIED: 1 Oktober 2026, Asia/Kuala_Lumpur**
>
> **START HERE when resuming development.**

This file is the primary continuity handoff. Historical plans and staging logs remain useful, but this checkpoint controls whenever they conflict with an older note.

## Production Checkpoint — 1 Oktober 2026: Native eBayar v1.0.1

- `Bayaran Untuk` dipindahkan ke atas `Pilih Murid / Anak`.
- Oktober 2026 kekal dipilih selepas ibu bapa memilih murid; bulan semasa lalai menggunakan `config.serverDate`, dengan tarikh Malaysia sebagai fallback.
- App production: **v1.0.1**. Cache Service Worker: `spkm-v13`.
- Repo production PWA: `shafielegacy/SPKM`; release commits `fb12ee6` (`fix native ebayar current month and refresh pwa cache`) dan `9483088` (`bump app version to 1.0.1`).
- Repo source/development: `BurnDVS/SPKM-SyafieLegacy`. Push source sahaja tidak mengemas kini production Pages; perubahan Pages mesti sampai ke `shafielegacy/SPKM` selepas semakan divergence dan history.
- Preflight PWA production disahkan secara manual dengan **2 murid dan RM40 sehingga confirmation screen**: Oktober 2026 kekal dipilih, kedua-dua murid, tarikh `2026-10-01` dan RM40.00 dipaparkan dengan betul.
- Verifikasi ini terhad kepada preflight/confirmation; tiada dakwaan submission bayaran selesai. Rekod ini berdasarkan handoff, bukan ujian production baharu dalam audit dokumentasi ini.

Checkpoint 2 September dan snapshot repo di bawah dikekalkan sebagai sejarah. Checkpoint 1 Oktober 2026 menggantikan status release PWA terdahulu; ia tidak merekodkan deployment Apps Script baharu atau perubahan Portal Mode `AUTO`.

### Topologi dan rekod release — 1 Oktober 2026

| Workspace | Repo dan remote | Kegunaan |
|---|---|---|
| `C:\Users\burnk\OneDrive\Documents-assets\SPKM` | `BurnDVS/SPKM-SyafieLegacy`; `origin` → `https://github.com/BurnDVS/SPKM-SyafieLegacy.git`; `pages` → `https://github.com/shafielegacy/SPKM.git` | Source/development utama |
| `C:\Users\burnk\OneDrive\Documents-assets\SPKM_LIVE_FIX` | `shafielegacy/SPKM`; `origin` → `https://github.com/shafielegacy/SPKM.git` | Clone production Pages bersih dan berasingan |

Push ke source `BurnDVS/SPKM-SyafieLegacy` sahaja **tidak** mengemas kini production Pages. Perubahan Pages mesti sampai ke `shafielegacy/SPKM`. Sehingga isu metadata/ACL source diselesaikan, utamakan `SPKM_LIVE_FIX` untuk publication/verification Pages secara langsung. Nama `origin` mempunyai tujuan berbeza dalam kedua-dua workspace; semak workspace, remote, status dan divergence sebelum publication, tanpa force push.

- Production Pages: `fb12ee6` — `fix native ebayar current month and refresh pwa cache`; `9483088` — `bump app version to 1.0.1`; `69c368a` — `docs: update SPKM v1.0.1 production checkpoint`.
- Dokumentasi source: `e956c62` — `docs: update SPKM v1.0.1 production checkpoint`.

### Cleanup workspace dan isu OneDrive/Git — 1 Oktober 2026

- Fail kerja sementara/untracked telah dipindahkan keluar repo ke `C:\Users\burnk\OneDrive\SPKM_ARCHIVE_20261001`. `Code.js.bak` dan `portal.html.bak` kekal kerana tracked oleh Git; jangan anggap kedua-duanya fail sementara untuk dibuang.
- Parent `C:\Users\burnk\OneDrive\Documents-assets` mempunyai inherited ACL `Everyone:(I)(CI)(DENY)(DC)`, yang menyekat sesetengah operasi rename/delete. `SPKM_LIVE_FIX` tidak dapat dinamakan semula kepada `SPKM_PAGES`; terus gunakan nama sedia ada. Jangan cadangkan perubahan parent ACL secara kasual.
- Source repo kadangkala melaporkan cleanup failures di `.git/refs/remotes/origin/wip`, `.git/refs/remotes/origin/security`, `.git/refs/heads/wip`, `.git/refs/codex/...` dan `.git/worktrees/SPKM`. Ini isu permission/metadata OneDrive; commit dan push masih boleh berjaya. Semak hasil operasi sebenar sebelum menganggap ia gagal; jangan terus menganggap blob corrupt atau memadam metadata.

Checkpoint 1 Oktober 2026 ini berkuat kuasa untuk PWA dan topologi repo. Checkpoint, angka verifikasi dan arahan deployment terdahulu dikekalkan sebagai sejarah apabila bercanggah. Handoff ini tidak menetapkan versi backend baharu atau mengesahkan semula deployment Apps Script; jangan anggap @185 yang direkod pada 2 September sebagai versi live terkini tanpa semakan berasingan.

## Production Checkpoint — 2 September 2026: Staff Auth V2 LIVE

- Source feature `98e585c` (`feat: harden staff auth with OTP v2`) merged through PR #1 with the same title. Current `main` merge commit: `1d07e8f` (`Merge pull request #1 from BurnDVS/security/auth-v2`).
- Backend rollout complete in the existing SPKM production Apps Script project: **Version 185 (@185)**, description `SPKM Staff Auth V2 - Email OTP Security Hardening`. Deployment ID and production URL are unchanged; see section 2.
- PWA rollout complete at [SPKM](https://shafielegacy.github.io/SPKM/) through `shafielegacy/SPKM`, commit `de0d608` (`feat: publish staff auth otp v2 to pwa`). Only `index.html` auth frontend was published in that Pages commit. Backend and PWA rollout were intentionally separate.
- Staff email OTP replaces legacy email + last-six-phone login, which now fails closed. Session V2, live staff/role revalidation, backend logout and central authorization are live. Desktop/header and mobile login store canonical backend identity/role; session restore uses renewed canonical state. Timing and technical details: [REFERENCE.md](REFERENCE.md#staff-auth-v2--technical-reference-2-september-2026); operator flow: [INTERNAL_OPERATIONS.md](INTERNAL_OPERATIONS.md#login-guruadmin--staff-auth-v2).
- Existing Native eBayar guards remain protected; Portal Mode remains `AUTO`. Public eSemak privacy/authentication was explicitly deferred to **security Phase 2** and remains unchanged.

Completed validation from the rollout handoff (not rerun by this documentation checkpoint):

- Automated before production: focused Staff Auth V2 suite **22/22 PASS**; full Node suite **80/80 PASS**; `git diff --check` clean apart from expected Windows LF→CRLF warnings.
- Isolated live sandbox pentest PASS: unknown-account anti-enumeration; wrong-OTP lockout; correct OTP rejected after lockout; OTP single-use; Session V2 login and renewal; live `ADMIN → GURU` role revalidation; staff role removal/revocation; backend logout invalidating the old session; desktop/header and mobile OTP end-to-end login.
- Production smoke test **PASS**: PWA showed **Hantar OTP**; OTP request and confirmation succeeded; real production staff identity loaded correctly; portal opened successfully after authentication.
- Pentest used a separate standalone Apps Script project with synthetic staff/attendance data. Pentest-only IDs, helpers and endpoint overrides were verified absent from the production security branch before merge. Temporary pentest/security/pages-auth worktrees and the merged local `security/auth-v2` branch were removed after rollout. The temporary pages-hotfix worktree was also removed after confirming no unique changes. Final worktree list contains only the main SPKM workspace.

Next recommended security work, **pending**: define the eSemak Phase 2 privacy/authentication scope, assess public lookup/receipt exposure and parent–student access rules, then agree controlled tests before any implementation. Staff Auth V2 completion does not imply parent authentication or ownership controls are implemented.

> **Snapshot sejarah 2 September 2026:** seksyen 1–3 dan 12–15 di bawah mengekalkan checkpoint repo, backend, dirty worktree serta checklist ketika itu. Gunakan topologi/commit 1 Oktober di atas untuk operasi repo semasa; semak deployment backend secara berasingan.

## 1. Repository and Deployment State

- Workspace: `C:\Users\burnk\OneDrive\Documents-assets\SPKM`
- Branch: `main`
- HEAD: `1d07e8f` (`Merge pull request #1 from BurnDVS/security/auth-v2`)
- Native Slides receipt implementation: `15d7991` (`feat: generate native ebayar receipts from slides template`)
- Previous documentation checkpoint: `6f01f13` (`docs: record resolved June duplicate repair`); earlier production-readiness checkpoint: `fd3203c`.
- Auto Sync hardening: `391f164` (`fix: harden ebayar v2 auto sync`)
- Development/source remote: `origin` → `https://github.com/BurnDVS/SPKM-SyafieLegacy.git`
- Production Pages remote: `pages` → `https://github.com/shafielegacy/SPKM.git`
- Public PWA: `https://shafielegacy.github.io/SPKM/`
- `origin/main` is aligned at `1d07e8f`.
- Production `pages/main` is at `de0d608` (`feat: publish staff auth otp v2 to pwa`).
- Earlier Native routing publication `7b5476e` used a separate detached Pages worktree. Temporary rollout worktrees are now cleaned up; only the main workspace remains.

Pushing `origin` does not update GitHub Pages. Before any future Pages push, fetch both remotes and inspect the commits on each side. Use an explicit `git push pages main:main` only after confirming a safe fast-forward.

## 2. Google Apps Script State

- Apps Script owner: `shafielegacykelasmengaji@gmail.com`.
- `.clasp` tracks exactly `appsscript.json`, `Code.js`, `portal.html` and `TestWA.js`; `.claspignore` must continue to exclude `tests/**`.
- The completed backend rollout published Staff Auth V2 source as @185; this documentation checkpoint does not push or re-read Apps Script editor state.
- During the first hardening source push, `tests/ebayar-v2-auto-sync.test.js` was accidentally included because `tests/**` was missing from `.claspignore`. The exclusion was added, the test file was removed manually from Apps Script, and a fresh clone confirmed that only the four intended source files remained. This deployment-hygiene incident is resolved.
- The existing production Web App deployment is now **Version 185 (@185)**, description `SPKM Staff Auth V2 - Email OTP Security Hardening`, in the same SPKM production project.
- Deployment ID remains `AKfycbxd0jFmZw00kGbx4ykSwRSIsGXXbZNTqxHDJWM9ZyAimbOn9Xie_irhm2TRfn0qWEJ1`; its `/exec` URL and deployment identity were preserved.
- The Web App executes as `USER_DEPLOYING`; deployment owner is `shafielegacykelasmengaji@gmail.com`.
- Production progression on 1 September: Version 180 eSemak hybrid, Version 181 legacy Form readiness hardening, Version 182 Admin Yuran hybrid dashboard, Version 183 Form sync observability/verification, and Version 184 Google Forms OAuth scope.

## 3. Public Safety State

- Production GitHub Pages auth is published at `de0d608`; temporary Pages worktrees have been removed.
- Apps Script production is Version 185 and includes Staff Auth V2 alongside Native eBayar, hybrid readers, Form sync hardening and the Slides-template receipt implementation.
- Portal Mode is `AUTO`.
- `AUTO` resolves to `LEGACY` before 1 September 2026 and to `NATIVE` from 1 September 2026 onward in Malaysia time.
- Production Version 185 is active on the preserved `/exec` URL. Portal Mode is `AUTO`; it resolves to `NATIVE` from 1 September in Malaysia time.
- Native eBayar is live and embedded in the PWA. Parents use public eSemak without login; Guru/Admin login remains separate.
- September production verification: 15 paid, 171 unpaid, 186 active students and RM600 collection. Names and HTTPS receipt links display correctly.
- Ogos production status is fully reconciled: 70 response/payment groups, 109 distinct paid students, 77 unpaid, 186 active students and RM3,760 collection.

## 4. eBayar V2 Migration and Reconciliation

January–August 2026 legacy history remains authoritative. The corresponding V2 shadow migration and validation are complete.

- January–July: legacy and V2 matched exactly with zero differences, including paid-name sets.
- July catch-up: 39 source groups, 60 child payment rows, RM1,870 appended. Final July preview: 71 scanned, 71 unchanged existing, 0 changed existing and 0 genuinely new.
- The 16 August checkpoint covered 46 source groups, 69 child rows and RM2,520 through source row 47. This is retained as a superseded intermediate snapshot.
- Before the final 29 August sync, `OGOS2026` contained 66 source groups: 46 existing, 20 genuinely new, 0 manual review, 34 projected child rows and RM1,060 projected amount.
- The guarded Auto Sync was authorized and executed once. The browser reported an uncertain connection outcome, but a fresh authoritative status confirmed that the backend write completed. No retry was performed.
- The 29 August result above remains a historical checkpoint. On 30 August, one additional real August legacy payment group containing 2 child rows and RM60.00 was synced once. The browser transport response was uncertain, so no retry was made; refresh confirmed the write.
- The 30 August state of 67 groups, 104 paid and RM3,640 is a superseded historical checkpoint.
- On 1 September, canonical `Payments` was found to stop at Ogos source row 68. Missing groups `PG-2026-OGOS2026-69`, `-70` and `-71` represented 3 groups, 5 child rows and RM120.
- A one-time guarded editor-only backfill delegated to `syncCurrentMonthEbayarV2Core_(meta, true, paymentGroupIds)`. It appended exactly 3 groups, 5 child rows and RM120; post-write verification found 70 existing, 0 new, 0 changed-existing, all selected groups present and source groups unchanged.
- Final preview: 70 unchanged existing groups, 0 changed/new groups, 0 projected child rows, RM0 projected and highest existing source row 71. The temporary helper and its dedicated test were removed after verification; they are not permanent production behavior.
- Final Legacy and V2 metrics both equal 109 paid, 77 unpaid, 186 total and RM3,760. All numeric diffs are zero; `onlyLegacy` and `onlyV2` are empty. Ogos Legacy and canonical V2 are fully reconciled.
- `OGOS2026` contains 70 response/payment groups and 110 child-name occurrences representing 109 distinct paid names. PADILLAH appears twice because of two genuine submissions/receipts; both amounts remain in collection totals.
- `CalculationOgos2026` may show a larger registered spill because it includes currently inactive records; the production dashboard uses the 186-member active roster.
- Resolved 2 September: `PG-2026-JUN2026-112` was the same payment appended twice after legacy `JUN2026!G112` changed representation from text `RM10.00` to numeric `10`; the historical importer deduplicated by source hash only. This was not a second payment or normal multi-child behavior. The repair dynamically resolved and cleared obsolete row 749 without structural row deletion, removed hash `e8ada66407f1b7873e4adacc6cf510dbcfd823007ff0663b9acccb3fad144b59`, and preserved current-source-matching row 1571 with hash `c15975677b4b9c18beb1d63a6f4c83806c77a42e59e8c1874a8e050e79b7e930`.
- Post-repair June canonical state is 174 payment rows, 111 distinct groups, 172 distinct paid names and RM5,780. Legacy/V2 paid diff is `0`, total diff is `RM0`, `onlyLegacy=[]` and `onlyV2=[]`. Safety verification returned `nativeOrSeptemberIdentityCount=0`; September/Native data was not touched. The temporary editor-only helper and dedicated test were removed after verification in cleanup source commit `2add115`.

Canonical `Payments` schema:

`PAYMENT_ID`, `PAYMENT_GROUP_ID`, `TIMESTAMP`, `TAHUN`, `BULAN`, `BULAN_KEY`, `NAMA_MURID_RAW`, `NAMA_MURID_NORM`, `STUDENT_ID`, `NO_MYKID_MYKAD`, `STUDENT_TYPE`, `JUMLAH`, `AMOUNT_TOTAL`, `AMOUNT_ALLOCATED`, `STATUS`, `KAEDAH`, `RESIT_URL`, `SOURCE_YEAR`, `SOURCE_SHEET`, `SOURCE_ROW`, `SOURCE_ROW_HASH`, `MATCH_STATUS`, `MATCH_CONFIDENCE`, `NOTE`, `CREATED_AT`, `UPDATED_AT`.

## 5. eBayar V2 Maintenance

The maintenance panel is available inside the authenticated Yuran admin area. UI access is admin-only and backend authorization remains authoritative.

The published PWA Dashboard Yuran now includes an `eBayar V2 Maintenance` shortcut for authenticated `ADMIN` users only. It opens the production Apps Script `/exec` portal in a protected new tab. Non-admin users do not see it, and direct backend Admin authorization remains authoritative. The complete maintenance interface remains in the Apps Script portal; duplicating that full interface in the PWA is optional future scope.

The generic current-month sync engine:

- defaults to read-only preview;
- considers only genuinely new source groups;
- limits each batch to 25 groups;
- validates group ID, source location, source hash and secondary content fingerprint;
- uses ScriptLock, post-lock source reread and TOCTOU comparison;
- performs one bulk `setValues()` append with no partial-write loop;
- rechecks staging before write and verifies after write;
- must not be retried automatically after an uncertain write outcome.
- binds a confirmed write to an immutable copy of the exact preview `paymentGroupIds`;
- requires 1–25 non-empty, unique IDs and rejects IDs that are no longer genuinely new;
- uses a 120-second frontend settlement timeout, always clears loading state and blocks duplicate confirmation clicks.

The original `/dev` defect combined a lost preview-ID handoff with an unbounded Promise wait. Action naming and backend routing were already correct. Commit `391f164` corrected the request contract and loading cleanup; `tests/ebayar-v2-auto-sync.test.js` passed 7 tests with 0 failures.

The 29 and 30 August uncertain browser responses demonstrated the intended no-retry procedure: inspect fresh authoritative staging/status first, and never repeat a potentially completed write merely because the browser response was uncertain.

Legacy Form synchronization is now hardened:

- `onEbayarSubmit` no longer relies only on fixed `sleep(3000)`; it retries Calculation readiness for approximately 15 seconds maximum.
- Every submitted normalized paid name must appear in the relevant Calculation source before Form choices are rebuilt. If readiness never arrives, sync fails closed without rebuilding from stale data.
- Manual Admin sync surfaces backend and transport messages rather than silently reporting success.
- After `setChoiceValues()`, choices are read back and verified for count and absence of paid names.
- Diagnostics record `action`, `month`, `formId`, `calculationTab`, `paidCount`, `generatedChoiceCount`, `readBackChoiceCount`, `paidNamesPresentCount` and `verificationResult`.
- The initial 1 September production failure was an owner OAuth issue, not an algorithm failure. Manifest scope `https://www.googleapis.com/auth/forms` is explicit in Version 184. A one-time read-only editor check under the deployment owner returned `authorizationStatus=NOT_REQUIRED`, Form title `eBAYAR MENGAJI OGOS 2026`, and 6 items. Production `Kemas Form (Tolak Dah Bayar)` then updated the Ogos Form successfully. The temporary authorization helper is not a permanent production feature.

## 6. Portal Mode

Allowed modes are `AUTO`, `LEGACY`, `NATIVE` and `BOTH`.

- Script Property: `EBAYAR_PORTAL_MODE`
- Missing or invalid value falls back to `AUTO`.
- Audit properties: `EBAYAR_PORTAL_MODE_UPDATED_AT` and `EBAYAR_PORTAL_MODE_UPDATED_BY`.
- Cutoff: `2026-09-01` in Malaysia time.
- Current configured mode: `AUTO`.
- `BOTH` was tested through `/dev` and then restored to `AUTO`.
- Legacy future-month cards remain visible but their payment buttons are disabled until the month becomes current.

## 7. Native eBayar Boundary and User Flow

- January–August 2026: legacy Google Form only.
- September–December 2026: Native eBayar, enabled only when the selected month is current or past under the server rule.
- The published GitHub Pages PWA preserves the original January–August Google Form routes unchanged. September–December route to the approved production Apps Script `/exec` URL; no public route uses `/dev`.
- Native month availability is gated by Malaysia time: September opens 1 September, October 1 October, November 1 November and December 1 December. Later months remain disabled until their first day.
- No physical legacy future-month tabs are required for Native operation.
- One submission supports 1–5 students sharing one month, payment date, total amount, optional transaction reference and bank slip.
- One `PAYMENT_GROUP_ID` is written across one child row per selected student.
- If any selected student is duplicate or invalid, the entire group is rejected.
- The unpaid-only lookup is a UX filter; backend preflight and locked duplicate checks remain authoritative.
- Future-month submission remains blocked.
- Do not introduce or use a testing bypass merely to submit before September.

Public payment readers use a deliberate hybrid boundary:

- Public frontend action remains `getYuranParent`; no parent authentication is required.
- January–August 2026 read the existing legacy monthly payment sources unchanged.
- September–December 2026 read canonical `Payments`, accepting only exact `STATUS=SELESAI` rows.
- Valid canonical HTTPS receipt URLs are returned and rendered safely; September names and receipt links are production-verified.
- Admin frontend action remains `getYuranStats`. January–August dispatch to existing legacy `getYuranStats()`, while September–December dispatch to canonical `getYuranStatsV2()`.
- September Admin verification matches eSemak: 15 paid, 171 unpaid, 186 active students and RM600.

## 8. Native Student Identity

- Stable identities: `KANAK:<BIL>` and `DEWASA:<BIL>`.
- MyKid/MyKad is never used as the public selector value and must not be exposed to the browser.
- Students with identical names remain distinct because selection and resolution use `studentKey`.
- Native duplicate detection uses `STUDENT_ID`.
- Historical V2 rows with blank `STUDENT_ID` use conservative normalized-name fallback.
- If multiple official records make that fallback ambiguous, the submission is blocked for review.

## 9. Native Phase 2A — Payment Persistence

Checkpoint commit: `d171e8c`.

The submission endpoint preserves these guarantees:

- Portal Mode must resolve to `NATIVE` or `BOTH`.
- September lower boundary and future-month/date rules remain server-authoritative.
- Exactly 1–5 unique, current official `studentKey` values are required.
- Per-student duplicate validation occurs before and again under ScriptLock.
- One shared slip is limited to 3 MB raw data.
- Base64 length and whitespace are capped before decode; MIME, extension and file signature are validated after decode.
- Slip is uploaded privately, payment rows are appended in one `setValues()` call, and orphan files are cleaned up when safe.
- Post-write verification distinguishes confirmed success from uncertain outcomes; uncertain writes must not be retried without staging inspection.
- Native rows use `STATUS=SELESAI`, `KAEDAH=NATIVE_EBAYAR`, `SOURCE_SHEET=NATIVE_EBAYAR`, Native source metadata and stable `STUDENT_ID`.
- `MATCH_STATUS` and `MATCH_CONFIDENCE` are left blank because direct Native resolution is not a legacy migration match.
- `NOTE` stores compact structured JSON for group context.
- `AMOUNT_TOTAL` may repeat on child rows for schema compatibility, but all reports must deduplicate totals by `PAYMENT_GROUP_ID`.

At the original Phase 2A checkpoint, no real Native write or slip upload had been executed. This historical boundary was superseded by the verified September production payments and receipts described in sections 3 and 10.

## 10. Native Phase 2B — Receipt Generation

Original receipt checkpoint: `612128e`. Slides-template implementation: `15d7991`; preview finalisation: `0b1d10b`.

Implemented functions validate the payment group, create a canonical snapshot, populate receipt fields and generate the receipt. Operational guarantees:

- Payment persistence finishes and releases its payment lock before receipt work begins.
- Receipt generation uses its own lock.
- Exactly one final PDF is created per payment group.
- Receipt rendering copies the approved one-slide Google Slides template (`1xKvt6wNlHtv71fsfsLSX6TobCOaK073pTdEQgbFfAoQ`), replaces all five placeholders, exports the copy to PDF and trashes the temporary presentation in a `finally` cleanup path. The original template is never modified.
- The template retains its 576 × 288 pt landscape design. Multiple child names use balanced wrapping with local font reduction.
- The final PDF is stored in the receipt folder and only that file is changed to anyone-with-link/view.
- Every child row in the group receives the same `RESIT_URL`.
- Repeated generation is idempotent when the group already has one consistent URL.
- Mixed or inconsistent receipt URLs return a review state rather than creating another receipt.
- Payment success remains independent: receipt failure never causes payment re-submission.
- Post-write uncertainty is reported explicitly and must not trigger an automatic second attempt.
- Receipts exclude MyKid/MyKad, phone, email, address, slip URL and internal hashes.
- Production receipts do not include the preview watermark.

Frontend handling:

- `receiptReady: true` shows a receipt message and opens the receipt link with a new-window target and `noopener` protection.
- `receiptReady: false` reports that payment succeeded but the receipt is unavailable.
- Neither path retries the payment.

The earlier synthetic September preview generated successfully through the real Slides-to-PDF path using two sample children and RM100.00, with an obvious `CONTOH / TIDAK SAH` indication. It created no payment row or production receipt record. Since then, the Slides renderer has been production-verified through Native September payments: eSemak displays the correct names and receipt links. Payment and receipt failure handling remain independent and no-retry rules still apply.

## 11. Drive Folder Configuration

Slip folder:

- Script Property: `NATIVE_EBAYAR_SLIP_FOLDER_ID`
- Name: `SPKM - Native eBayar Slips`
- Must remain private/restricted and must never be link-shared.
- Verify the configured folder ID in Apps Script Script Properties; do not copy the value into tracked documentation.

Receipt template and preview:

- Script Property: `NATIVE_EBAYAR_RECEIPT_TEMPLATE_ID`; configured template ID is `1xKvt6wNlHtv71fsfsLSX6TobCOaK073pTdEQgbFfAoQ`.
- Synthetic preview helper: `testCreateNativeEbayarReceiptSlidesPreviewV2`.
- Script Property: `NATIVE_EBAYAR_RECEIPT_PREVIEW_FOLDER_ID`; its folder must differ from the production receipt folder.
- The preview helper uses synthetic data only and must not write `Payments` or `RESIT_URL`.

Receipt folder:

- Script Property: `NATIVE_EBAYAR_RECEIPT_FOLDER_ID`
- Name: `SPKM - Native eBayar Receipts`
- Folder should remain Restricted; only the final receipt PDF receives anyone-with-link/view.
- Verify the configured folder ID in Apps Script Script Properties; do not copy the value into tracked documentation.

## 12. Git Checkpoints

- `f0af240` — completed July migration validation.
- `acfaafa` — added eBayar V2 maintenance panel.
- `da0b6df` — added guarded current-month Auto Sync.
- `d171e8c` — Native eBayar Phase 2A payment persistence.
- `612128e` — Native eBayar Phase 2B receipt generation.
- `db87448` — initial current-status documentation checkpoint.
- `391f164` — hardened eBayar V2 Auto Sync confirmation and timeout handling.
- `01e8634` — excluded `tests/**` from clasp source pushes.
- `fd3203c` — previous production-readiness documentation checkpoint.
- `15d7991` — replaced Native generic-Doc receipt rendering with the existing Slides template.
- `0b1d10b` — finalised the safe synthetic Slides receipt preview.
- `cf6c8b8` — showed Maybank QR instructions in Native eBayar.
- `e21e37d` — recorded Native receipt readiness and August reconciliation.
- `076f68a` — historical checkpoint that prepared Native PWA monthly routing and the Admin maintenance shortcut.
- Pages `7b5476e` — published Native routing to the production GitHub Pages repository.
- `7ac6bab` — showed Native payments and receipts in hybrid public eSemak.
- `cf9c299` — hardened legacy eBayar Form Calculation readiness.
- `7c84438` — routed Admin Yuran dashboard to canonical Native payments from September.
- `b158952` — added Form sync observability and read-back verification.
- `ba996fa` — made Admin sync alerts visible.
- `d363c07` — added explicit Google Forms OAuth scope.
- `410de7e` / `ba1c1cc` — temporary guarded Ogos backfill and stable anomaly assertion.
- `0c3a355` — removed the completed one-time Ogos backfill helper and dedicated test.
- `2add115` — removed the completed June repair helper.
- `6f01f13` — documented the resolved June duplicate repair.
- `98e585c` — Staff Auth V2 security feature; merged through PR #1.
- `1d07e8f` — current `main` merge checkpoint for PR #1.
- Pages `de0d608` — published Staff Auth V2 in PWA `index.html` only.

The application commits are present on `origin`; `origin/main` is aligned at `1d07e8f`. Production `pages/main` remains a separately managed deployment branch at `de0d608`.

## 13. Preserved Dirty Worktree

Recorded dirty/untracked state at the start of this documentation task, 2 September 2026:

```text
 M sw.js
?? .claude/
?? MASTER PROMPT SPDK — POST COURSE SECURITY HARDENING.txt
?? documentation-checkpoint.diff.txt
?? native-ebayar-phase1.diff.txt
?? native-ebayar-phase2a.diff.txt
?? native-ebayar-phase2b.diff.txt
?? output/
?? tmp/
```

The three `native-ebayar-*.diff.txt` files are local audit artifacts and must not be committed. Preserve the existing `sw.js` modification and every untracked artifact above. Earlier snapshots listed modified `TestWA.js` and a separate Pages worktree; these are not part of the current dirty/worktree state. This task changes documentation only: no code/config/tests edits, staging, commit, push or deployment.

## 14. Next Session Checklist

Production Version 185 with Staff Auth V2, Native September routing, hybrid eSemak/dashboard readers and hardened Form sync is live. For the next operational session:

1. Read this file, `REFERENCE.md` and `INTERNAL_OPERATIONS.md`.
2. Verify `git status --short`, current branch and `origin/main` at `1d07e8f`; inspect the separately managed Pages branch (`de0d608` checkpoint) before any Pages push.
3. Confirm `EBAYAR_PORTAL_MODE` remains `AUTO` and resolves to `NATIVE`.
4. Confirm production remains Version 185 on the existing deployment ID and `/exec` URL and executes as `USER_DEPLOYING`.
5. Check `NATIVE_EBAYAR_SLIP_FOLDER_ID`, `NATIVE_EBAYAR_RECEIPT_FOLDER_ID` and `NATIVE_EBAYAR_RECEIPT_TEMPLATE_ID` in Script Properties. Verify both folders remain Restricted, slip files private, only final receipt PDFs link-view, and the configured template is approved.
6. Monitor September dashboard/eSemak consistency and verify only exact `STATUS=SELESAI` canonical rows are counted.
7. On uncertain writes, do not retry; refresh authoritative `Payments`/Drive state first.
8. Preserve the resolved June anomaly audit record; no one-time June repair helper remains in source.
9. Keep Portal Mode `AUTO` and continue using the existing production deployment URL.
10. Use Staff Auth V2 email OTP for Guru/Admin; verify identity/role from backend renewal. Treat eSemak privacy/authentication Phase 2 as separate pending work, scoped before implementation.

## 15. Current Completion Boundary

Implemented, reconciled and published: V2 historical migration, guarded maintenance Auto Sync, Portal Mode, Native Phase 2A/2B with Slides receipts, PWA Native routing, public hybrid eSemak, Admin hybrid dashboard and hardened/verified legacy Form synchronization; Staff Auth V2 security Phase 1 is now live in production Version 185 and the published PWA.

Native September payments, names and receipt links are production-verified. Parent Google login from the original V2 plan is not part of the current public architecture: parents use unauthenticated eSemak, while Guru/Admin login remains separate. Historical anomaly `PG-2026-JUN2026-112` was repaired, reconciled and closed on 2 September 2026 without touching September/Native data.

Public eSemak privacy/authentication security Phase 2 remains pending and was intentionally unchanged in the Staff Auth V2 rollout. Security Phase 1/2 labels are separate from Native payment/receipt Phase 2A/2B milestones.
