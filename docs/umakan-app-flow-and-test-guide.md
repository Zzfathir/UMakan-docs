# UMakan: how the app works and how to test it

Updated 2026-11-26. Built in WeWeb ("My project"), WeWeb backend (database + WeWeb Auth).

## 1. Who uses it

| Role | Who | Email allowed | How they get in |
|---|---|---|---|
| Visitor | anyone, not signed in | — | can only browse |
| Student | UM students (the public) | **@siswa.um.edu.my only** | "New here? Create an account" — any other email is refused |
| Organiser | clubs, faculty offices, campus outlets / vendors | **any email** | "Register as a vendor or organiser" → sends an application + creates the account → an admin approves → can post |
| Admin | sustainability office | **any email** | account created by the developer / an existing admin in WeWeb with the `admin` role |

How the rule is enforced (server side, can't be bypassed):
- Sign-up is refused unless the email is @siswa.um.edu.my **or** that email has a pending/approved vendor/organiser application.
- An applicant's account can't post anything until an admin approves. If the admin approves before the account exists, the organiser role is given automatically when they sign up.
- Reserving food also checks the account is @siswa.um.edu.my.
- A student who already has a siswamail account can still ask to become an organiser from Profile.

Sign in with **email + password**, or the **Google "G" button** (section 5). Google follows the same email rule: WeWeb doesn't run sign-up checks for Google, so the app checks the account as soon as Google sends the person back. A non-allowed Google account is removed straight away and signed out with a message.

## 2. The flow, screen by screen

### Vendor / organiser registration
1. Sign in page → **Register as a vendor or organiser**.
2. Fill in name, any email, password, organisation/outlet name, type (club, faculty office, campus outlet/vendor), faculty or location, what you'll post.
3. **Create account** → the application is saved first, then the account is created → you land on Profile: "your request is waiting for the sustainability office".
4. After an admin approves, sign in again → **My listings**.

### Visitor / student
1. **Browse** (home page): live food near you. Filters: Meals, Bread, Kuih, Snacks, Drinks, Closing soon, Halal (as stated), Vegetarian. No sign-in needed.
2. Tap a listing → **Listing detail**: pickup place, collect-by time, dietary info, caterer, portions left.
3. Tap **Sign in to reserve** → the sign-in popup opens on top of the listing. Sign in (or create an account) → the popup closes and **1 portion is reserved straight away**.
4. **Your pickup** opens: a QR code + a code like **UMK-1234**, and a 3-step progress (Reserved → Food ready → Collected).
5. Go to the pickup point before the collect-by time and show the QR / code to the organiser.
6. **Reservations** tab: *Active* (waiting to collect) and *Past* (collected, cancelled, expired).
7. Changed your mind? On Your pickup tap **Cancel reservation**, then **Tap again to cancel** → the portion goes back for someone else.
8. **Profile**: your **food rescue impact** card (meals rescued, kg of food, kg CO₂e avoided, this month's rank, campus total, missed pickups), your access, the "Register as a vendor or organiser" form, Sign out.
9. On **Your pickup**, a countdown shows the time left to collect (orange in the last 15 minutes). After the organiser scans you, rate the food: **👍 Yes / 👎 No**.

Rules: 1 portion per student per listing; the last portion can never go to two people; uncollected reservations are released at the collect-by time. **Fairness:** 3 missed pickups in 30 days pauses reserving for 7 days after the latest miss.

### Organiser
1. Sign in → **My listings** (Live / Closed), each with "x of y reserved · z collected".
2. **+ New** → fill food name, event, type, portions, date, collect-by time, pickup point, faculty, caterer, safety note, dietary/allergens → tick all 3 food-safety boxes → **Publish listing**.
3. **Listing control** for a listing: reserved/collected counts and the list of students with their codes.
4. **Scan pickup code** → the camera opens; hold the student's QR in the square and it is checked automatically → a **Collected!** popup (student, code, x of y collected) → **Scan next**. No camera? Type the code and tap Verify.
5. **Close and record what's left** → enter portions physically left and (optional) weighed kg → **Close listing now**.
6. **Impact**: meals rescued, verified kg (weighed), estimated kg (portions × 0.3 kg), % picked up, by food type. Students' 👍/👎 show next to each collected code on Listing control.
7. **Post this again** on a closed listing opens New listing already filled in: set the new date and time and tick the safety checks.
7. Profile → "Switch to student view" lets an organiser browse like a student (reserving still needs siswamail).

### Admin (sustainability office)
1. Sign in → **Impact** for Week / Month / Semester, campus-wide, including **CO₂e avoided (est.)** and the % of pickups rated 👍.
2. **Export CSV for SDG / QS reporting** → one row per listing (no student names).
3. **Live listings (moderation)** → **Remove** → type the reason students will see → **Remove listing now** (open reservations are cancelled). **Keep** closes the box.
4. **Requests** → Pending / Approved / Declined organiser requests → **Approve**, or **Decline** → type a reason → **Decline request**.

## 3. Test checklist (tick as you go)

Use the test accounts in `docs/test-accounts.md` (editor only). Student B is now an organiser ("FSKTM Office"), so use Student A for student tests, or sign up a new siswamail account.

**Visitor**
- [ ] Browse loads without signing in; filters change the list
- [ ] Listing detail shows "Sign in to reserve"
- [ ] Popup opens; "Create an account" switches to sign-up; empty fields are blocked

**Student (siswamail)**
- [ ] Sign in from the listing popup → reserved automatically → Your pickup with QR + code
- [ ] Reserve the same listing again → "You already have a portion from this listing."
- [ ] Reservations → Active shows it; Past shows collected ones
- [ ] Cancel → "Tap again to cancel" → cancelled, portions go back up by 1
- [ ] Profile shows "Student…"; Sign out works

**Email rules**
- [ ] "Create an account" with a Gmail → refused: "Students: sign up with your @siswa.um.edu.my email…"
- [ ] "Create an account" with a siswamail → works, lands on Browse

**Vendor / organiser registration (any email)**
- [ ] Sign in page → "Register as a vendor or organiser" → form shows organisation name, type, faculty, details
- [ ] Fill it with a Gmail → account created, lands on Profile: "…your organiser request for X is waiting"
- [ ] That account sees a grey **Students only (siswamail)** button on listings and cannot post yet
- [ ] Admin → Requests shows the application (name, email) → Approve
- [ ] Vendor signs out and in → lands on My listings and can post

**Organiser**
- [ ] Sign in → My listings
- [ ] New listing: Publish stays locked until the 3 safety boxes are ticked; publishing opens Listing control
- [x] New listing with a photo → Publish opens Listing control; the photo shows on Browse and on the listing page, credited "Photo: <your organisation>" (tested 2026-11-26; try once on a phone camera too)
- [ ] New listing without a photo → Browse shows the standard picture for its food type
- [ ] A student reserves → their name and code appear as Waiting
- [x] **On a phone:** Scan pickup code → the camera opens by itself → hold the student's QR in the square → a green **Collected!** popup shows the student, code and count (tested on iPhone 2026-11-26; popup added in v6) → **Scan next**
- [ ] Typed code: wrong code refused; right code collected; same code again "already used"
- [ ] Close listing with portions left + kg → "Listing closed…"; page says "Collect by was…"
- [ ] Impact numbers match what you did

**New in v7**
- [ ] Profile (student) shows the impact card with your numbers
- [ ] Your pickup shows "x min left to collect"; orange in the last 15 minutes
- [ ] After collecting, 👍/👎 saves and stays highlighted; organiser sees it on Listing control; admin Impact shows the %
- [ ] Closed listing → Post this again → form pre-filled (set date/time, tick safety)
- [ ] 3 missed pickups → reserving refused with the "you can reserve again from …" message

**Admin**
- [ ] Impact Week / Month / Semester load (includes CO₂e and ratings)
- [ ] Export CSV downloads a file in a normal browser (dates in Malaysia time)
- [ ] Remove a listing with a reason → disappears from Browse
- [ ] Decline a request with a reason → requester sees the reason on Profile
- [ ] Approve a request → that account can open My listings and post

**New in v10: waitlist, directions, monthly report, Telegram**
- [ ] Use a listing with 1 portion. Student A reserves it. Student B sees "Sold out · Join the waitlist", taps it, and sees "You're #1 on the waitlist · Leave".
- [ ] Student A cancels. Student B's Reservations now shows the portion with its own QR, without B doing anything.
- [ ] Tapping "Leave" on the waitlist button takes you out of the queue.
- [ ] "Get directions" on a listing and on Your pickup opens Google Maps at the pickup point.
- [ ] Admin Impact → Monthly report → "Download <this month>" saves umakan-report-YYYY-MM.csv, with a Total row, then each organiser, then each listing.
- [x] After setting up Telegram (section 6), posting a listing puts a message in the UMakan channel (tested 2026-11-30 in @umakanalerts); check its link opens the listing on the live app

**New in v13: map pin, auto close-out, release no-shows**
- [x] New listing: tapping a saved spot (e.g. KK12, FSKTM) moves the pin there; dragging moves it; "Remove pin" clears it (tested in editor 2026-11-30)
- [x] A listing posted with a pin saves its exact location (tested in editor)
- [ ] On a phone: the map loads and the pin can be dragged with a finger
- [ ] "Get directions" on a pinned listing opens Google Maps at the pin, not just the building name
- [x] Organiser, last 15 minutes before collect-by, a student hasn't collected: "Release 1 no-show" frees the portion; the student shows "Unclaimed" (tested in editor)
- [ ] With someone on the waitlist, Release gives them the portion and their QR
- [ ] A listing nobody closes is closed by itself 2 hours after collect-by: the next time anyone opens the app, its no-shows count and it appears in the monthly report

**Proposal test: two phones, last portion (repeat 10×)**
- [ ] Organiser posts a listing with **1 portion**
- [ ] Two students open it on two phones and tap Reserve at the same moment
- [ ] Exactly one gets the QR; the other sees "Sorry, the last portion was just taken."
- [ ] Record the 10 results in the report

## 4. Opening it on your phone

The editor preview only works inside WeWeb, so for phones you **publish** the app:

1. The app is published at **https://umakan-production.weweb.io/** (renamed from plane-wicket on 2026-11-26; the old link is gone). After changes in the editor, click **Publish** (top right) to update it.
2. Open that link on any phone browser and share it with your team.
3. On the phone, use the browser menu → **Add to Home screen** so it opens like an app.

Important about the published app:
- The **first publish copies the editor database** (test accounts, roles, sample listings) to the published app. After that the two databases are separate: changes made in the editor's data don't reach the published app, and real users' data stays in production.
- Before a real pilot, delete the test accounts and test listings there (and create the real admin account with the `admin` role).

Tip for testing in the editor: in Preview, the user menu above the page ("Connect as") lets you view the app as any test account without typing a password.
- Free plan limits: about 1,000 page views a month, and the database sleeps when idle (the first load after a quiet period is slower).
- Re-publish whenever we change something in the editor.

## 5. Google sign-in

**Status (2026-11-26):** set up and switched on in the editor (Data & API → Authentication → SSO Providers → Google). After you publish, set the same Client ID/secret for **Production** there, and add `https://umakan-production.weweb.io/api/auth/callback/google` to the redirect URIs in Google Cloud. Because the address changed, also replace the editor URI with `https://umakan-editor.weweb.io/api/auth/callback/google`.

Test checklist:
- [x] Google with a personal Gmail (never applied) → account removed, signed out, "UMakan is for UM students…" message (tested 2026-11-26)
- [x] Google with a siswamail → signed in as a student; reserving works (tested 2026-11-26)

Tips: if only one Google account is signed in on that browser, Google picks it without asking. Add the other account in Google (accounts.google.com → Add account) to get the chooser. Tap G once and wait; tapping twice can give "Google sign-in didn't finish". In the editor the Sign in page shows a green "Signed in as … · Go to the app →" bar instead of moving on by itself.
- [ ] Continue with Google with an approved vendor's Google email → lands on My listings

Original setup steps (for reference):

The app is ready: "Continue with Google" buttons are already on the Sign in page and in the popup, hidden until Google is switched on. Google needs a key pair that only you can create:

1. Go to **Google Cloud Console** → create a project "UMakan" → **APIs & Services → OAuth consent screen** → External → app name UMakan, your email as support contact → save.
2. **Credentials → Create credentials → OAuth client ID → Web application**.
3. Under **Authorised redirect URIs**, add WeWeb's Google callback for each address the app runs on, for example:
   - `https://umakan-editor.weweb.io/api/auth/callback/google` (editor)
   - `https://umakan-production.weweb.io/api/auth/callback/google` (published app)
   Check WeWeb's Google provider settings for the exact URI it expects.
4. Copy the **Client ID** and **Client secret**.
5. In WeWeb, open the **WeWeb Auth** settings → **Google** → paste both, enable it, save (WeWeb redeploys the backend). Don't paste the secret in chat. Enter it in WeWeb yourself.
6. Tell me when it's on: I'll switch the `googleSignInOn` variable to true so the buttons appear, and test it.

Notes:
- Students can use **Continue with Google** with their siswamail if UM's siswamail is a Google account (it opens in Gmail). Reserving still checks the email ends in @siswa.um.edu.my.
- Google sign-in leaves the page and comes back to the Sign in page, which sends each role to its home. A visitor who signs in with Google from a listing lands on Browse and taps Reserve again (email + password continues the reservation automatically).
- While the consent screen is in "Testing" mode, only Google accounts you add as test users can sign in. Publish the consent screen for open use.

## 6. Telegram new-food alerts

When an organiser posts or reposts food, the app sends a message to a Telegram channel. It shows the food, portions, pickup point, collect-by time and a "Reserve a portion" link. Students join the channel once and then get normal Telegram notifications on Android and iPhone.

Setup takes about 5 minutes and is done once. You do it yourself, so the bot token never goes into chat:
1. In Telegram, open **@BotFather**, send `/newbot` and name the bot, for example "UMakan Alerts". It gives you a **bot token**. Keep it private.
2. Create a **public channel**, for example `@umakan_um` (Channel info → type Public → link name).
3. In the channel, go to Administrators → **Add admin**, search for your bot and allow "Post messages".
4. In WeWeb, open the **environment variables** (under Settings or Data & API) and fill in both values for **Editor** and **Production**:
   - `TELEGRAM_BOT_TOKEN`: paste the token. It is stored encrypted.
   - `TELEGRAM_CHAT_ID`: your channel name with the @, for example `@umakan_um`.
5. Republish, keeping production data. Post a test listing and check that the message appears in the channel.

Notes:
- Until both variables are set, alerts are skipped; posting still works.
- A Telegram problem never stops a listing from being published.
- The link in the message always points to the live app (umakan-production.weweb.io), even for listings posted in the editor.
