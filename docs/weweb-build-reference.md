# UMakan — WeWeb build reference

WeWeb project: "My project" (id 901dc3cf-9d0f-4b0e-ac87-1a353f94e0c7), personal workspace.
Backend: WeWeb built-in (PostgreSQL + WeWeb Auth + storage), region Asia Pacific (Singapore).
Design source: Figma file u0GgYHY1zri3XBHEIzga9v, page "03 Screens 2".

## Roles
- student = any signed-in UM account with no role
- organiser = approved by an admin (role `organiser`, org name saved on the user as `org_name`)
- admin = sustainability office (role `admin`)

## Tables
| Table | Purpose |
|---|---|
| listings | surplus food posts; `portions_left` only changes through the reserve/cancel endpoints |
| reservations | one row per reserved portion; `active_key` (student:listing) is unique → one portion per student per listing |
| close_outs | per-listing close record: offered, collected, reported left, verified kg, estimated kg |
| organiser_requests | requests to become an organiser; admins approve/decline |

## Backend endpoints (backend workflows)
| Name | Path | Who | Id |
|---|---|---|---|
| Allow only UM emails at sign up | before-sign-up hook | — | 5f048627-bdd5-4a74-bbf7-ec554e68910d |
| Reserve a portion | POST /reserve | signed in | 9db3bf38-6a89-4c87-9914-077ad689a040 |
| Cancel reservation | POST /cancel-reservation | signed in | 78353dd8-0cc9-41d2-93fe-cd40754b355c |
| Verify pickup code | POST /verify-pickup | organiser, admin | 9f9757ad-735a-452d-843f-95f4ec57bf45 |
| Close listing | POST /close-listing | organiser, admin | 649d18b6-0891-45ee-9809-bdceb6321e6b |
| Create listing | POST /create-listing | organiser, admin | 13086e38-90c4-41b0-8416-19bb21ed0099 |
| Request organiser access | POST /request-organiser | signed in | b58cb088-7d5d-4236-b7d2-2a520aaa27e4 |
| Review organiser request | POST /review-organiser-request | admin | 2696a733-01cb-49ce-9f33-2c542bc26765 |
| Remove listing | POST /remove-listing | admin | 5d404638-5c10-45c7-af29-beb487ff5316 |
| My listings | GET /my-listings | organiser, admin | 451d5fa3-8375-43e6-b4ee-dd219decdd8b |
| Listing reservations | GET /listing-reservations | organiser, admin | b870843a-43fb-4a19-8c38-14076c619470 |
| Impact summary | GET /impact | organiser (own), admin (all) | cf9980b1-5cf2-4dcb-b76a-e41285b0fe9b |
| Export impact CSV | GET /impact-csv | admin | 2857aa55-ad19-4d8e-9cfd-7c812b300f67 |

Why SQL in some endpoints: reserve, cancel, verify, close-out and remove each need a check and a write to happen in one statement (so two students can never both get the last portion), and the listing/impact reads need counts and sums. The no-code table actions can't do either.

Estimated kg = portions collected × 0.3 kg (placeholder sample weight; replace with the team's measured average portion weight). Verified kg is only what organisers weigh.

## Table views
| Name | Id |
|---|---|
| live_listings | 102ae157-82b3-48a8-80e1-72772bb514da |
| listing_detail (param id) | 9bb287ed-0729-4515-9f9d-870ff8cc9400 |
| my_reservations | 826434c7-9207-4beb-9956-6acabf95866b |
| organiser_requests_admin (param status, admin) | 41d00d7e-aa67-4f39-b81c-8b6c15a942d5 |
| my_organiser_request | 60ae2e01-c8a8-4339-ade1-775ba0b298df |

## Backend tests run (2026-11-24, editor database)
- Last portion: Student A reserved (code UMK-1331); Student B refused "Sorry, the last portion was just taken"; portions_left stayed at 0.
- Same student twice on one listing: refused "You already have a portion from this listing."
- Pickup code reused: refused "This code was already used."
- Cancel: portion returned (24 → 25).
- Organiser request → admin approve: role `organiser` added, org_name saved.
- Sign-up with a gmail address: rejected; @siswa.um.edu.my (any letter case): allowed.
- Still to do: the real two-phone concurrency test from the proposal (10 repeats) once the pages exist.

## Pages
| Page | Path | Id |
|---|---|---|
| Sign in (home) | /sign-in | 21b9aef2-04ee-4804-84e1-b8fea8ef2be6 |
| Browse | /browse | 2514a5f7-a37c-45b3-8d19-45075cecfeb2 |
| Listing detail | /listing/{id} | a07ef3f7-3d07-481b-8438-94773a243a5d |
| Your pickup | /pickup/{id} (reservation id) | 5980f315-957f-4046-b1b2-e2f11b6d991d |
| Reservations | /reservations | 1113e851-2cff-4976-9996-eb20110246e9 |
| Profile | /profile | 49982b3c-2279-4b74-a228-e836c4afa4a0 |
| My listings | /organiser | 988ee5d8-dd55-4c2c-8eaa-e825da23c1be |
| New listing | /organiser/new | 1b229323-d5bb-44c9-9d88-aafb94e468b1 |
| Listing control | /organiser/listing/{id} | 8a49c0b4-0791-4973-8d7f-a0e48ae0eb48 |
| Our impact | /organiser/impact | 155c4139-b863-43d8-9054-0214df7bd261 |
| Organiser requests | /admin/requests | 6d78aa5c-e50d-4096-aa23-4a78794661e1 |
| Impact (admin) | /admin/impact | 8864ba3f-9bef-48a6-a1de-487bf2b315a2 |

Logo: public storage `brand/umakan-logo.jpg` (160px copy of assets/umakan-logo.png), bound with `wwFormulas.getStorageUrl('brand/umakan-logo.jpg','public')`.

## Design tokens (folder umakan/…)
Colors: brand-primary #2F6F2E, brand-primary-hover #255A24, brand-primary-soft #E6F0DA, ink-900 #1E2420, ink-600 #5B6358, ink-400 #6B7368, surface-sunken #F3F6F1, border-default #E3E8E0, border-strong #8B9487, accents pandan #E6F0DA / turmeric #FDF0CC / sambal #FBE3DA, danger #C62828, warning #9C5A00.
Type (Figtree): display 44/52, h1 24/32, h2 20/28, h3 16/24, body 15/22, body-strong 600 15/22, caption 500 13/18, label 600 12/16.
53 classes in umakan/text, button, input, layout, media, accent.

## Status (end of build session, 2026-11-24)
- All 12 core pages built with workflows; student/organiser/admin bottom navs are reused sections.
- Not yet tested end to end in Preview with a signed-in test account (sign in yourself with an account from docs/test-accounts.md).
- In the editor, data that needs a real student/organiser/admin account shows empty (the editor previews as the builder account).
- Leftover: empty default 'Home' page can be deleted.

## Browse-first change (2026-11-25)
- Home page is now Browse. live_listings and listing_detail views are public (read-only, no personal data); every other view and endpoint still needs sign-in.
- Sign in popup (component 1bc869b7-fbe1-4628-b55a-bd63e40f1901, prop 'reason' bb167ea0-6de9-4d03-af8e-f547e3dc4132) returns true when signed in.
- 'Require sign-in' function now opens the popup: signing in reloads the page, closing it goes to Browse. Used by Reservations, Pickup, Profile, organiser and admin pages.
- Listing detail shows 'Sign in to reserve' to visitors; after signing in in the popup the reservation continues automatically.
- Browse header shows a 'Sign in' button to visitors and the mascot avatar (link to Profile) when signed in.
- Logo: transparent 144px PNG (assets/umakan-logo-transparent-144.png) stored in the brandLogo variable; white circles/borders behind it removed.

## Signed-in student test (2026-11-26, Preview, Student A)
- Visitor on Nasi lemak → Sign in to reserve → signed in in the popup → reservation made automatically → Your pickup opened with code UMK-3623. PASS
- QR was blank: the draw script ran before qrcodejs finished loading. Fixed: the script now retries every 100 ms (up to 10 s). PASS after fix.
- Reservations: Active shows Nasi lemak (UMK-3623); Past shows Last portion test (Collected). PASS
- Cancel: the browser confirm() dialog was swallowed in the preview. Replaced with a two-tap confirm (variable confirmCancel a53d7fa3-0c69-42d8-8725-beebd38840a5): first tap shows 'Tap again to cancel', second tap cancels. PASS ("Reservation cancelled. The portion is back for someone else.")
- Sign in popup: on short screens the form squashed to nothing. Fixed: card max-height calc(100vh - 32px) with scrolling, form flex-shrink 0.
- Screenshots 12b–17 in docs/screenshots.

## Organiser test (2026-11-26, Preview, PEKOM)
- Sign in lands on My listings (5 live listings; Nasi lemak back to 0 of 25 after the student cancel). PASS
- New listing "Sandwich test" (Snacks, 3 portions, collect by 11:30 PM): Publish stays locked until all 3 food-safety boxes are ticked; publishing opens Listing control. PASS
- Student B reserved it (backend run) → code UMK-5420 shows as Waiting on Listing control. PASS
- Typed code: UMK-0000 → "No reservation with this code on this listing."; UMK-5420 → "UMK-5420 collected · 1 of 3 collected"; same code again → "This code was already used." PASS (camera scanner not testable in the preview pane: no camera)
- Close-out with 2 left and 0.4 kg weighed → "Listing closed. 1 of 3 collected." PASS
- Our impact: 2 meals rescued, 0.4 kg verified, ~0.6 kg estimated, 3% picked up, 70 portions / 6 listings / 2 students; per-food-type totals match. PASS
- Small polish left: a closed listing still says "Closes 11:30 PM" and "Unclaimed reservations are released at 11:30 PM".
- Screenshots 18–27.

## Admin test (2026-11-26, Preview, admin)
- Sign in lands on Impact. Week / Month / Semester all load (same numbers: all test data is from this week). PASS
- "1 providers" → now singular/plural aware (portion/listing/provider/student).
- CSV export: /impact-csv returns 200 with one row per listing. Fixed: dates were UTC (a listing posted 00:2x on 26 Nov showed 25 Nov); now Asia/Kuala_Lumpur. The file download itself can't be seen in the preview pane — check it once in a normal browser.
- Remove listing and Decline request used window.prompt(), which the preview swallows (and is clumsy on phones). Replaced with an in-row reason panel on both pages: tap Remove/Decline → panel with a reason box → 'Remove listing now' / 'Decline request' (disabled until a reason is typed); the first button turns into 'Keep' to close the panel. Variables reasonPanelFor 570e3780-3f52-4318-9d4b-baccd17be60a and reasonText 82485da5-d62a-41d8-9c10-56f9daff8428 (stored by input change workflows — in workflows the event payload is `event?.value`, not `context.event`).
- Remove "Last portion test" with a reason → gone from Live listings. PASS
- Decline Student B's "Computer Science Society" with a reason → shows under Declined with the reason. PASS
- New request from Student B ("FSKTM Office", backend run) → Approve → "FSKTM Office approved. They can post listings now." and listed under Approved. PASS. Student B is now an organiser in the editor test data.
- Harmless: the listing_detail view is fetched once without an id on Listing control (500), then correctly with the id (200).
- Screenshots 28–34.

## Email rules + Google (2026-11-26)
- Decision (user): students = @siswa.um.edu.my only; organisers and admins = any email, approved by an admin; Google sign-in added, email + password kept.
- Sign-up hook (5f048627…) now allows any valid email. Reserve endpoint first checks the account email ends with @siswa.um.edu.my, else ok:false reason 'not_student'.
- Listing detail Reserve button: signed-in non-siswamail → grey "Students only (siswamail)". Profile: non-siswamail without a role → "Guest account…". Popup / Sign in page hint and "Email" label updated.
- Google: buttons "Continue with Google" on the Sign in page (7792f4e4…, workflow a1f0c0de-0005) and in the popup (ce6d54c1…, workflow a1f0c0de-00b4), action weweb-auth/signin-social → back to the Sign in page (role routing). Hidden until variable googleSignInOn (bfb7fecd-e08e-45e3-817b-fee1ff966130) is true. Needs PROVIDER_GOOGLE_* set by the user (client secret is theirs to enter).
- Closed listings: Listing control shows "Collect by was …" and "Listing closed. Any unclaimed reservations were released."
- Project has never been published (a publish goes to production; no staging).
- Flow + test guide: docs/umakan-app-flow-and-test-guide.md. Screenshots 35–37.

## Email rules, final (2026-11-26, user correction)
- Public sign-up = @siswa.um.edu.my only. Organisers and admins may use any email.
- organiser_requests: new columns email (lower case), contact_name; user_id now optional.
- POST /apply-organiser (public, 37aa873f-4217-4080-9d58-4a635981bd25): saves a pending application with the email before any account exists (one pending per email; links an existing account by email).
- Before-sign-up hook (5f048627…): allows siswamail, or an email with a pending/approved application; otherwise throws NOT_SISWA_EMAIL.
- After-sign-up hook (37e9bb5b-60eb-4c7d-a908-db8b4cf7a491): links applications by email to the new account; if already approved, grants organiser + org_name.
- Review endpoint: approving an application without an account only marks it approved (role granted at sign-up). Responses now always 200.
- organiser_requests_admin view: left join to users + email/contact_name; Request Person text falls back to the application's name/email and says "no account yet".
- Sign in page: vendor mode ("Register as a vendor or organiser") shows organisation fields (Vendor Fields 802fd587…, org input 106be886…, faculty de2aeca1…, details afb393ea…, type chips use orgTypeChoice) and its submit sends the application, then signs up. Student sign-up blocks non-siswamail client-side too. "New here? Create an account" leaves vendor mode. Popup: sign-in any email, sign-up siswamail only.
- Google workflow id clash fixed: Google button workflow is now b7d2e5a1-3c4f-4e8a-9b6d-2f1a0c9e8d71; a1f0c0de-0005 stays on the vendor link.
- Backend tests: gmail without application refused; siswamail allowed; apply → hook allows; duplicate apply skipped; approve before account → marked approved; account created + after-sign-up → linked, role organiser, org_name "Kafe Ros KK12 (test)".
- Test vendor: umakan.vendor.test@example.com (no known password; use "Connect as" in Preview).
- First publish copies the editor database (incl. test users) to production.

## Food photos (2026-11-26)
- listings: new columns image_url, image_credit (filled for the 5 sample listings, Wikimedia Commons 960px thumbs). Both added to live_listings and listing_detail views.
- Global formula listingPhoto (ed290542-2801-48fd-8c61-39618d5a4a0a): listing → { url, credit }, own image or a default per food_type (Meals, Bread, Kuih, Snacks, Drinks).
- Listing detail hero: photo as cover background, icon hidden once loaded, credit chip bottom-right (09be9f9a…). Browse card thumb: photo as cover background, icon hidden.
- Credits and sources: docs/image-credits.md. Screenshots 42–43.
- Organiser photo upload (added 2026-11-26): New listing has "Photo (optional)" (ww-input-file 2bab6ff7-f64e-4b18-8f56-fca5e39e9408, image only, max 5 MB). The Publish workflow passes it as the `photo` file parameter of /create-listing, which: storage-put (public, listings/<listingId>-<filename>) → storage-get-signed-url (7 days, the maximum) → saves photo path, image_url (signed link) and image_credit "Photo: <org>". Wrapped in try/catch so a failed upload still publishes (food-type default photo shows).
- Checked: a 7-day signed link to a public storage file opens (tested on brand/umakan-logo.jpg with a temporary workflow, deleted after). The file upload itself must be tested by hand (file inputs can't be simulated). Signed links expire after 7 days; listings last a day, so that's fine for the prototype.
- Screenshot 44.
- Bug fixed (2026-11-26): with a photo, Publish stayed on the form. The photo was saved, but the endpoint never sent a response: a `next` after an `if` whose branch runs a try/catch is not executed. Now every path ends in its own return-response (respond_ok / respond_with_photo / respond_photo_failed / respond_invalid). Lesson: in backend workflows, end each branch with its own return-response; don't rely on the `if` action's `next` after a try/catch branch.
- Verified: no-photo publish returns ok + listing (test listing then set to removed); check-account still replies ok. The user's own photo publish (listing "g", 26 Nov 01:13 UTC) saved the photo correctly.

## Published (2026-11-26)
- First publish v1 to production: https://plane-wicket-production.weweb.io/ (WeWeb subdomain; can be renamed under "Edit WeWeb subdomain" or a custom domain connected). The editor database and 3 storage files were copied to production.
- Free plan shows a "Made with WeWeb" badge in the bottom-right corner, which covered the Profile tab. Fixed in v2: the three bottom nav bars (student 08005485…, organiser 64c68379…, admin 6cdd6d1a…) bind padding to '8px 0 64px 0' outside the editor ('8px 0 12px 0' in the editor). Screenshot 46.
- v3 published "Hide password, fix QR scan, lock phone zoom":
  - Password inputs (Sign in page c61e2f3b…, popup e5658308…): displayPassword false (it was showing the text).
  - QR scanner workflow a1f0c0de-0084 now reads `event.code` (falls back to the element value), trims/uppercases, ignores empty scans. The result message moved to the top of the scan panel (a35d8a2d…) so it's visible above the camera on a phone.
  - App onload workflow f1a2b3c4-5d6e-4f70-8a91-b2c3d4e5f601: viewport meta maximum-scale=1/user-scalable=no + blocks iOS gesture and two-finger pinch + touch-action: manipulation (published app only). Input class umakan/input/input-field now 16px so iOS doesn't zoom on focus. Verified on the live Sign in page.
- v4 published "Scanner status line and Verify backup" (keep production data, 0 DB changes). Screenshot 47. On the user's phone the camera showed but nothing happened, and there were no logs for the scan workflow or /verify-pickup, so the scanner never reported a read. Added:
  - "Scanner Status" text (3c5135a8-2d52-4e3c-a61b-49fc4c6c4ae8) under the camera, bound to the scanner's -status / -code / -hasCamera variables: "Camera on. Hold the QR code 15–25 cm…", "Read UMK-xxxx. Checking it now…", "Camera problem…" or "No camera found…".
  - The typed-code input (2937900b-bb06-40cf-98b8-5da3fff8be92) now starts with whatever the camera read, so tapping Verify works even if the scan event doesn't fire.
  - Phone result (iPhone, 2026-11-26): the camera showed the QR sharp and close, but the status stayed "Camera on…": WeWeb's QR element never decoded on iOS.
- v5 published "Custom camera QR scanner (jsQR) that verifies automatically" (keep production data). WeWeb's ww-input-qr-code (8598b6d4…) and its workflow a1f0c0de-0084, plus the v4 status text, were deleted. Now:
  - "Camera Scanner" ww-html (a6ca4ed6-eb04-4b6f-b3aa-0bf4f5b4dd56) holds the markup only: video (playsinline, muted), a framing square, a hidden "Start camera" button and the status line (#umk-scan-status).
  - The scanner code runs as a Custom JavaScript step "start_camera" at the end of the Scan Toggle Button workflow (a1f0c0de-0082). It starts only when the panel opens, loads jsQR 1.4.0 from jsDelivr once, opens the back camera, reads about 10 frames a second (the browser's BarcodeDetector on Android, jsQR on iPhone), and stops the camera when the panel closes or the page changes.
  - When it reads a code (extracts UMK-1234 from the QR text): vibrate → set the new global variable scannedCode (6d76fb07-bbf8-479f-aa93-7cd5fee7d509) → the code box (2937900b…, initValue bound to scannedCode) fills → it presses Verify (workflow a1f0c0de-0085). The same code is ignored for 4 s.
  - Lesson: inline `<script>` in a ww-html element did NOT run in the editor (even with block comments and no external tag), so behaviour lives in a Custom JavaScript workflow step instead.
  - PASS on the user's iPhone (2026-11-26): the camera read the student's QR and collected it.
- v6 "Collected popup after a scan; scanned codes no longer fill the box" (user's requests):
  - The camera now writes to a new variable cameraCode (ac33daba-2bb9-48c2-9777-8e47e4529b9e) instead of scannedCode; the code box is only for typing. (scannedCode 6d76fb07… is left unused: the code box kept a hidden runtime link to it even after its initValue was cleared, so a fresh variable was the clean fix.)
  - Verify workflow a1f0c0de-0085: code = cameraCode, else the typed code → save_result → show_popup (showCollectedPopup 86ee99b4-37e3-4215-a00c-d2a3ed51faa9 = result.ok) → reload; finally busy_off → clear cameraCode.
  - "Collected Popup Overlay" (0a71662e-0c94-41bb-9c7a-e76ab592d68b, fixed, z-index 1000) with card: green check, "Collected!", student name, code, "x of y collected" pill, "Scan next". Tapping anywhere closes it (workflow a1f0c0de-0087). Only shown when ok is true; refused codes keep the red message.
  - Tested in the editor with a temporary reservation UMK-9998 on Curry puffs (Student A): popup about 1.5 s after the read, code box stayed empty, "Scan next" closed it, typed UMK-9998 again → "This code was already used." with no popup. Test row deleted afterwards. Screenshot 49.
  - Tested in the editor as PEKOM on Curry puffs: jsQR decoded a QR drawn by our own pickup-QR code ("UMK-2556"); a read of UMK-0000 filled the box, pressed Verify, and the server answered "No reservation with this code on this listing." Screenshot 48. The browser pane blocks the camera, so the live camera read still needs the phone test.
- Proposal Google Doc "UMakan: Campus Food Rescue App" (1NYtnTISiPCxGURoCvEXjAGnhtU7wvywZkvtY_CAkGx4) technical parts updated 2026-11-26 to the WeWeb backend (section 5 intro, FR1, rules line, objective measurement source, NFR security/availability/privacy, data model incl. new organiser requests row, stack incl. new Hosting row, deliverables, assumptions). Timeline/milestones/week targets untouched.
- v2 published "Lift bottom nav above the Made with WeWeb badge", keeping production data. Later publishes ask about data: keep "Keep production data" unless you mean to overwrite production with editor data.
- Google sign-in in production still needs: Production env values for the Google provider + redirect URI https://umakan-production.weweb.io/api/auth/callback/google in Google Cloud (address renamed later, see "New address") + re-publish.
- Screenshot 45.

## Google sign-in live in the editor (2026-11-26)
- User saved Google in Data & API → Authentication → SSO Providers → Google (editor environment only; staging/production still empty — set them after publishing, and add the published callback URL in Google Cloud).
- googleSignInOn default set to true → "Continue with Google" shows on the Sign in page and in the popup.
- Checked: the button redirects to Google's account chooser with redirect_uri https://plane-wicket-editor.weweb.io/api/auth/callback/google. Screenshots 38–39.
- Buttons now show only the Google "G" logo (base64 SVG background, 24px, centered, min-height 48px); the label "Sign in with Google" stays as transparent text so screen readers still read it (ww-button has no aria-label). Screenshot 40.
- PROVEN: WeWeb's before-sign-up (and after-sign-up) hooks do NOT run for Google sign-ups: a personal Gmail got an account (provider google, no role).
- Fix: POST /check-account (authenticated, 696b51f8-7fcb-4f96-b3d8-f087058549d9). Allowed = siswamail, organiser/admin role, or a pending/approved application for the email → links unlinked applications and grants organiser if already approved → ok:true. Otherwise deletes the account (weweb-auth/user-delete) → ok:false + message.
- Sign in page onload (a1f0c0de-0006, now "Check account, then go home") calls it whenever someone is signed in (Google always returns to this page): refused → sign out + message under the form; allowed → home (outside the editor).
- Tested: the Gmail account Google created was deleted, signed out, message shown (screenshot 41). Students A and the test vendor pass.
- Google remembers the last account: with only one Google account in the browser it skips the chooser. Add the siswamail in Google (accounts.google.com/AddSession) to get the chooser.
- A siswamail attempt came back with ?error=state_mismatch (two Google sign-ins overlapped). Sign in page onload now shows "Google sign-in didn't finish…" for any ?error=. New "Signed in as … · Go to the app →" banner (ba456809…, workflow e5a7c3d1…) shows when signed in, since the editor doesn't auto-redirect.
- PASS (2026-11-26): the developer's own siswamail signed in with Google → account created (provider google, no role = student), check-account allowed it; backend reserve as that account worked (UMK-2263 on Bread and pastries) and was cancelled straight away (portions back to 8).
- The two WeWeb sample accounts (the developer's personal Gmail and janedoe@wewebtest.com) were deleted on 2026-11-26 at the user's request. Remaining accounts = the UMakan test accounts in docs/test-accounts.md.

## v7 features (2026-11-26): impact card, CO2e, no-show cooldown, pickup rating, countdown, repost
Factors (estimates, cite in the report): 0.3 kg per portion (sample weight); 2.5 kg CO2e per kg of food (placeholder factor, cite a source such as WRAP/FAO when reporting).

Database
- reservations: new columns `rating` (text: up/down) and `rated_at` (timestamptz).

Backend
- Reserve (9db3bf38…): new fairness rule before reserving: noshow_sql counts the student's `expired` reservations in the last 30 days; 3 or more → `ok:false, reason:'cooldown'` with "…you can reserve again from <7 days after the latest miss>". Every branch keeps its own return-response.
- Impact summary (cf9980b1…): adds `co2e_kg` (estimated kg × 2.5), `ratings_count`, `ratings_up`, `rating_up_pct`.
- NEW GET /my-impact (e44abbda-0b64-490f-aedf-881262d35f59, authenticated): meals_rescued, kg_rescued, co2e_kg, meals_this_month, campus_meals_this_month, students_this_month, rank_this_month, missed_30d, paused_until.
- NEW POST /rate-pickup (52aedd28-78fa-4288-b681-1c763a6447db, authenticated): rating up/down, only on the caller's own collected reservation; can be changed.
- Listing reservations (b870843a…): rows now include `rating`.
- Table view reservation_detail (e060cc70…): now returns `rating`.

Front end
- Profile: "Impact Card" (1ed07dbb-f03e-4705-8b60-b26da6da40dc), siswamail accounts only: meals / kg / kg CO2e tiles, "This month: n meals · #rank of N students. UM students rescued M meals this month.", and a fairness line (missed pickups x of 3, or "Reserving is paused until …"). Loaded by page onload a1f0c0de-0090 into variable myImpact (c70a733c-f5fc-4cad-800e-5a3458ccee35).
- Admin Impact: "Stat Columns 2" (2d72d542-0303-4151-93a6-4a3caab71b5b) with CO2e avoided (est.) and "👍 x% · Food as described (n ratings)"; footnote explains both factors.
- Your pickup: "Countdown Banner" (3243a355-1904-4af2-9ca9-da2dae7e9834) while reserved: green "39 min left to collect your food.", orange in the last 15 min "Hurry! Only 10 min left… Missed pickups count towards the 3-strike pause.", red when passed. Clock variable nowTick (fc7e985e-0a42-4c7f-9596-6832c19e73a1) updated every 20 s by page onload a1f0c0de-0103 (custom JS).
- Your pickup: "Rating Panel" (d2af6152-cce2-4557-b1d4-6d0a6f1ed3c5) once collected: "Was the food as described?" 👍 Yes / 👎 No (workflows a1f0c0de-0101 / -0102 → /rate-pickup → refresh reservation_detail). The chosen answer stays highlighted.
- Listing control rows: "Collected 7:05 PM · 👍" when the student rated.
- Repost: "Post Again Button" (66089a43-a136-4d17-b4f2-0a9f801e59ce) on closed listings → copies the listing into repostFrom (1992489a-8c0a-4fee-a822-ce3c80378dfe, persists across navigation) → New listing. New listing onload (a1f0c0de-0070) copies food type, halal, vegetarian and allergens into the chips (safety ticks start empty); the 8 text inputs' initValue read repostFrom; "Repost Banner" (05e643d0…) explains what to check. Leaving New listing clears repostFrom (page-unload a1f0c0de-0104). Date defaults to today; time is left empty on purpose.

Tests (editor, 2026-11-26)
- /my-impact as Student A: 1 meal, 0.3 kg, 0.8 kg CO2e, #1 of 2 this month. Profile card renders (screenshot 51).
- Cooldown: 3 temporary expired reservations for Student A → reserve refused with the date message, nothing reserved (backend + Listing detail, screenshot 52); Profile shows "Reserving is paused until Thu, 3 Dec, 6:55 pm". Test rows deleted.
- Countdown: reserved UMK-0808 on Curry puffs (cut-off temporarily moved to +40 min) → "39 min left" (53); clock moved forward → orange "Hurry! Only 10 min left" (54).
- Rating: PEKOM verified UMK-0808 → pickup shows the rating panel; 👍 saved and highlighted (55). Admin impact this week: ratings_count 1, rating_up_pct 100, co2e_kg 1.5; PEKOM's listing-reservations row has rating up.
- Repost: closed "Sandwich test" → Post this again → New listing with banner, all 8 text fields and the Snacks chip copied, time empty (50); leaving and returning gives an empty form.
- Clean-up: UMK-0808 deleted, Curry puffs back to 12 portions and its original cut-off, UMK-1331 rating cleared.
- Published v7 to production (keep production data). The migration was only: ALTER TABLE reservations ADD COLUMN rating text; ADD COLUMN rated_at timestamptz.

## New address: umakan subdomain (2026-11-26)
- Publish tab → pencil next to the address → "Edit WeWeb subdomain" → `umakan` → Save (screenshot 56). WeWeb renamed all three environments at once and reloaded the editor:
  - Production: https://umakan-production.weweb.io/
  - Editor: https://umakan-editor.weweb.io/
  - Staging: umakan-staging.weweb.io (not used on this plan)
- No republish was needed. The new production address served the app straight away, and its table-view and auth calls all returned 200 (57). Production had no live listings at that moment, so Browse showed "No food right now".
- The old address https://plane-wicket-production.weweb.io/ now returns 404. Any shared link, poster or QR code that pointed there must be updated. Pickup QR codes only hold the UMK code, so they still work.
- Sign-in sessions are kept per address, so everyone signs in once more on the new one.
- Google sign-in: the user added both new callbacks in Google Cloud. Checked afterwards: Continue with Google on the live app and in the editor preview both reach Google's account chooser with the new redirect_uri and no redirect_uri_mismatch error. No account was picked, so no account was created. The client must list the new callbacks, `https://umakan-editor.weweb.io/api/auth/callback/google` and `https://umakan-production.weweb.io/api/auth/callback/google`. The old plane-wicket ones can be removed. Until the editor callback is added, Continue with Google in the editor fails with a redirect_uri_mismatch error.
- The `-production` part is fixed: the dialog only edits the part before it. A bare address (for example umakan.my or app.umakan.my) means connecting your own domain under "Setup custom domain". WeWeb then says "Domain setup requires a paid plan": a Hosting plan, which needs a paid Seat plan first (58). It also needs a domain you buy. We stay on umakan-production.weweb.io for now.

## v8: Profile footnote removed (2026-11-26)
- The user asked to remove the grey line "UMakan prototype · WIX2002 Project Management · Universiti Malaya" under Sign out on Profile. Deleted the "App Footnote" ww-text (a397d7f8-8b8e-45fb-8c32-74a0087f4b81). Checked in the editor as Student A: Sign out is now the last item above the menu bar (59).
- Published as v8 ("v8: remove prototype footnote from Profile"), keeping production data. The migration had 0 statements.

## v9: Gmail placeholder on the vendor register form (2026-11-30)
- The user asked for the organiser register form to suggest a normal email instead of siswamail. On the Sign in page, the Email Input (99119b0b-7d43-418f-9d43-17c2b936c173) placeholder is now a formula: `authMode === 'signup' && wantsOrganiser === true ? 'yourname@gmail.com' : 'yourname@siswa.um.edu.my'`. Sign in and student sign-up still show siswamail. Only the vendor/organiser form shows gmail (60).
- Published as v9 ("v9: gmail placeholder on vendor register form"), keeping production data. The migration had 0 statements.

## v10: Telegram alerts, waitlist, directions, monthly report (2026-11-30)
**1. New-food alerts in Telegram**
- Create listing (13086e38…) now runs: Save listing → "Telegram set up?" (`context.env.TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` both set) → in a try/catch, POST `https://api.telegram.org/bot<token>/sendMessage`, then the photo steps. A failed alert never blocks publishing. Reposts go through the same endpoint, so they alert too.
- Message (HTML): 🍱 Free food: title · portions · organiser · event · 📍 pickup point, area · ⏰ collect by (MYT) · ✅ Halal (as stated)/Vegetarian · link to `https://umakan-production.weweb.io/listing/<id>`.
- New environment variables: TELEGRAM_BOT_TOKEN (secure, empty) and TELEGRAM_CHAT_ID (empty). The owner fills both in WeWeb. The token is never typed by the assistant. Alerts stay off until both are set.
- Test: a listing created as PEKOM with the variables empty published normally, and the Telegram step was skipped.

**2. Waitlist (cancel already existed)**
- New table `waitlist`: listing_id, student_id, status (waiting/assigned/left), active_key (unique student:listing while waiting), reservation_id, assigned_at.
- New endpoints:
  - POST /join-waitlist (464298c4-b4af-4b30-9577-032f3c0e9c5b): siswamail only. The listing must be live, before its cut-off and fully reserved; the student must have no portion and not be in the no-show cooldown. Returns the student's position.
  - POST /leave-waitlist (74ca1a57-12cf-41ae-a813-67610f2a654b).
  - GET /my-waitlist (c5b5079c-0fa0-4665-a7f0-f33578f87f73): waiting, position, waiting_count.
- Cancel reservation (78353dd8…) adds `assign_sql` after the cancel. In one statement it takes the earliest waiting student (FOR UPDATE SKIP LOCKED), decrements portions_left, creates their reservation with a pickup code and marks the waitlist row assigned. The response says whether the portion "went to the next student on the waitlist".
- Listing detail:
  - "Waitlist Button" (43502051-11b7-45f2-ab78-19ce3af71152) replaces Reserve when the listing is open but fully reserved and you hold no portion. Its label is "Sold out · Join the waitlist" / "You're #N on the waitlist · Leave".
  - "Waitlist Note" (f34cb2d6-2a54-4327-9871-747953d27a7e) sits below it.
  - Click workflow a1f0c0de-0110 asks visitors to sign in first.
  - The page on-load also calls /my-waitlist.
  - Variables: myWaitlist (a09da565…) and waitlistBusy (f6728d66…).
- Tests:
  - Backend: 1-portion test listing; Student A reserved, Student B joined (#1), A tried to join and was refused ("You already have a portion"), A cancelled, and B got UMK-7160 automatically with portions_left back at 0.
  - Editor preview as Student A: joined (#1, screenshot 61). B cancelled and A got the portion; the page then showed "You have a portion · View my pickup" (62).

**3. Directions**
- "Get directions" link added on Listing detail (8b376202…, under the pickup area) and Your pickup (0e880ef1…, under the collect-by time).
- External link (new tab) to `https://www.google.com/maps/search/?api=1&query=<pickup point>, <area>, Universiti Malaya, Kuala Lumpur`. Checked: clicking it opens a Google tab.

**4. Monthly report**
- New GET /monthly-report?month=YYYY-MM (dbd34641-4497-4ae0-a1eb-414fcc91c116, admin only). It covers listings posted in that calendar month (Malaysia time).
- Rows: one Total, then one per organiser, then one per listing. Columns: Listings, Portions offered, Meals collected, No-shows, Cancelled, Given via waitlist, Collection rate %, Thumbs up %, Verified kg, Estimated kg, CO2e avoided kg (est.). No student names.
- Admin Impact has a new "Monthly report" card with two buttons: "Download <this month> (so far)" (1501c236…, workflow a1f0c0de-0111) and "Download <last month>" (64b6b260…, a1f0c0de-0112). They save `umakan-report-YYYY-MM.csv`. Variable reportBusy (74c433de…).
- The old link is renamed "Export all listings, all time (CSV)". Screenshot 63.
- Backend run for 2026-11 on editor data returned the total, PEKOM and 8 listing rows. The download buttons were not clicked in the preview, to avoid saving a file.

**Clean-up and publish**
- The test listing, its 3 reservations and its waitlist rows were deleted.
- Published v10, keeping production data. The migration only created the `waitlist` table and its foreign keys.

## v11: Telegram alerts switched on (2026-11-30)
- The owner created the bot **@UMakan_bot** ("UMakan Alerts") and the public channel **@umakanalerts** (t.me/umakanalerts), made the bot an admin, and pasted the token into TELEGRAM_BOT_TOKEN (Editor and Production) themselves. TELEGRAM_CHAT_ID = `@umakanalerts` in all environments.
- Fix: the HTTP request action stopped the whole Create listing endpoint when Telegram answered with an error, even with "throw on error" off. The listing was saved, but the app got no reply. The alert is now a `custom-js` step (tg_send) that calls `sendMessage` with `fetch` inside try/catch and returns `{ sent, reason }`. Publishing always continues to the photo steps and the response. The token never appears in its result.
- Test: a test listing posted as PEKOM returned "Listing published." with `sent: true`. The message appeared in the channel (screenshot 64), and the test listing was deleted afterwards.
- Published as v11, keeping production data. The migration had 0 statements.
- Note: the editor's debug run shows the request URL, which includes the token. If the token needs replacing, send /revoke to @BotFather and paste the new token into WeWeb.

## v12: Get directions without the arrow (2026-11-30)
- At the user's request, both "Get directions" links (Listing detail 8b376202…, Your pickup 0e880ef1…) now read just "Get directions", with no ↗. Published as v12, keeping production data. The migration had 0 statements.

## v13: map pin, saved campus spots, auto close-out, release no-shows (2026-11-30)
Everything here is free: OpenStreetMap tiles with the Leaflet library (no API key), no paid WeWeb features.

**Map pin on New listing (optional)**
- Listings have two new optional columns, `pickup_lat` and `pickup_lng`. Create listing takes them as optional parameters and keeps them only when both are numbers in the UM/KL area (lat 2.9–3.4, lng 101.5–101.9).
- Variable `pickupSpots` (1b6f64c8…) holds 23 saved UM spots: FSKTM, DTC, Kompleks Perdanasiswa, Main Library, Faculties of Science, Engineering, Arts and Social Sciences, Education and Law, the Academy of Islamic Studies, and KK1–KK13. Coordinates were looked up on OpenStreetMap (Nominatim) on 2026-11-30, inside the UM area. Edit the variable to add or fix spots.
- Variable `pickupPin` (bdeb08fd…) holds `{ lat, lng, label }`; empty means no pin.
- New listing has a "Map Field" under "Faculty or area":
  - the label "Exact spot on the map (optional)"
  - one scrolling row of spot chips (b1d4b587…, workflow a1f0c0de-0122)
  - the map box (ww-html with `#umk-map`)
  - a hint line, and "Remove pin" (42cf514b…, workflow a1f0c0de-0123).
- Page on-load "Start pickup map" (a1f0c0de-0121):
  - Copies the pin from "Post this again" (repostFrom).
  - Loads Leaflet 1.9.4 from jsDelivr and draws OpenStreetMap tiles centred on UM.
  - Tapping the map drops the pin; dragging moves it. Both save to pickupPin. The pin is a green CSS shape, so no image files are needed.
  - `window.__umkMap.setPin/clearPin` is used by the chips and Remove pin. A ResizeObserver keeps the pin centred.
- Publish listing (a1f0c0de-0076) now sends `pickup_lat` and `pickup_lng`.
- The `listing_detail` and `reservation_detail` views now include the pin. Both "Get directions" links use `query=lat,lng` when there is a pin, otherwise the text search. The Telegram alert adds a "(directions)" link.
- Test in the editor preview:
  - Tapping KK12, then FSKTM, centred the pin on each.
  - Dragging moved it, and the hint changed to "Pin set." (65).
  - A posted listing was saved with pickup_lat 3.128068 and pickup_lng 101.650786.

**Auto close-out (free-plan replacement for a scheduled job)**
- A `close_past` SQL step runs first in My listings, Reserve, My impact, Impact and Monthly report.
- It finds live listings more than **2 hours** past collect-by (organisers keep 2 hours to close them and record leftovers or kg themselves) and, in one statement:
  - sets status closed, with closed_at = collect_by
  - marks still-reserved reservations as expired (no-shows), with updatedAt = collect_by so the 30-day fairness rule is accurate
  - inserts a close_outs row (ON CONFLICT DO NOTHING).
- Test: closed the 6 overdue demo listings in the editor database.

**Release no-shows**
- POST /release-no-shows (de05918a-1aa3-4fa2-ad57-50c0cb751275), for organisers (own listing) and admins. It only works in the last 15 minutes before collect-by. It:
  - marks uncollected reservations as expired (missed pickups) and adds the portions back
  - gives freed portions to the earliest waiting students (each gets a pickup code), with the rest open to anyone.
- Listing control has a "Release N no-shows" button (c20b6689…, workflow a1f0c0de-0124), shown while live with uncollected reservations. Before the window it is disabled and reads "Release no-shows (from h:mm)".
- "Release Message" (0a18c006…) explains what the button does, then shows the result. Page on-load a1f0c0de-0125 clears the old message and runs the 20-second clock (nowTick), so the button turns on by itself.
- Tests:
  - Backend: Student A reserved a 1-portion listing and Student B waited. The release made A a no-show and gave B the portion.
  - Editor preview: "Release 1 no-show" appeared (66). After tapping it, the count read 0 of 1 reserved, Student A showed "Unclaimed", and the message read "Released 1 uncollected portion. 1 is open for anyone to reserve or take now." (67).

**Clean-up and publish**
- Test listings, reservations and waitlist rows were deleted. TELEGRAM_CHAT_ID was emptied for the editor only during tests, then restored.
- Two earlier tests posted to the real channel ("Test alert: curry puffs", "Release test buns"); the owner should delete them.
- Published as v13, keeping production data. The migration was only: add `pickup_lat` and `pickup_lng` (float8) to listings.
