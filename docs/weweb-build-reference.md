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
