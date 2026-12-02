# 🆘 Troubleshooting

Find your problem in the table. Still stuck? Ask your admin.

## Using the app

| Problem | Fix |
|---|---|
| **The website says "The server answered, but it does not let this website read the answer yet"** | The Cloudflare Worker still has the old code. Paste the newest `worker.js` (Edit code → Deploy); it allows the project website. More in [[Website Dashboard]] |
| **An admin sees no Admin menu on the website** | Only an admin whose *Admin Panel* menu is not locked sees it; `Code.gs` `2026-11-18.01` or newer must be deployed as a **New version**; and `WEB_ADMIN` must not be `off`. Sign out and in again |
| **A manager sees no Leave applications menu on the website** | Only a person who has people below them and whose *Team* menu is not locked sees it; `Code.gs` `2026-11-21.01` or newer must be deployed as a **New version**, and the newest website files (`update.zip`) must be published. Sign out and in again after the change |
| **Pressing a day on the website shows "The website cannot do this" or nothing about the place** | The new `Code.gs` (`2026-11-19.01`) is not live yet: paste it into Apps Script and deploy it as a **New version**. For a manager the message *needs the right "view team profiles and calendars"* means an admin must tick that right (Admin Panel → Users → Menu access → Extra rights) |
| **The website says "Attendance is switched off for your account"** | An admin unticked *Attendance* for this person (Admin Panel → Users → Menu access). Tick it again to bring *My report* back on the website (and the attendance menu in the app) |
| **"The Admin Panel on the website is switched off"** | An admin set the Script Property `WEB_ADMIN` to `off`. Delete it to bring the menu back |
| **"Sign-in on the website is switched off"** | An admin set the Script Property `WEB_LOGIN` to `off`. Delete it to switch the website on again |
| **"Network or server error"** | Check the phone's internet and that `Config.SCRIPT_URL` is right (the worker address, or the latest `/exec` URL). If you use the Cloudflare Worker, see **Not allowed** below |
| **"Not allowed."** | The script has `APP_KEY` set but the request did not come through the worker. Check the app calls the worker address, that the worker's `APP_KEY` secret equals the Script Property exactly, or delete the Script Property. See [[Cloudflare Front Door]] |
| **"Many people are asking for codes right now"** | The app-wide limit of 20 reset codes an hour was reached. Try again later, or ask an admin to reset the password |
| **"Getting your location…" takes long** | Switch Location ON (High accuracy), go near a window or outside. After 45 seconds tap **Retry**. See [[Attendance]] |
| **A tracked person has no points, or gaps in the route** | The person's phone needs the **updated app**, **Location switched on** and the app's battery use set to **Unrestricted** (Android Settings → Apps → SAM BOND → Battery). Points start only after attendance is submitted, and the app must have been open once after that. Some brands (Xiaomi, Oppo, Vivo, Huawei…) stop background apps: allow *Autostart* / *Run in background*. After a restart or a force-stop, open the app once. See [[Admin Guide]] |
| **Shared locations on the website shows *No attendance yet* or *No point yet* for a person** | The person has the **Share location** right but has not marked attendance that day, or the phone has not sent a point yet. Same checks as the next row. On the website the menu needs `Code.gs` `2026-12-01.01` as a **New version** and the new website files |
| **Team shows no 🛰️ Movement line** | The person has no **📍 Track movement** tick, or `Code.gs` was not deployed as a **New version** after the update. The line shows for people with the tick who have marked attendance that day |
| **Capture Selfie button does not appear** | Do what the camera picture asks (blink / turn your head / smile) with only your face in view, in good light; take off sunglasses or a mask. After 15 seconds it restarts by itself. |
| **Driver: no Submit button** | A driver's Submit button only shows after the **car meter picture** is verified. Take the selfie, then use the second card (back camera) to take the meter picture. If it says *No km number could be read*: move closer, hold steady, avoid shine, use 🔦, tap the picture to focus, then **Retake car meter**. The app must be the latest version. See [[Attendance]] |
| **Driver: no "Submit Day End" button** | It only shows after the new **car meter picture** is verified. Tap **📷 Start Day End**, take the meter picture with the back camera and fix a *No km number could be read* with **Retake car meter** (closer, steady, no shine, 🔦). The 🏁 Day end card only shows for a driver **after today's attendance is marked**, and not any more once the day end is sent. The app must be the latest version. See [[Attendance]] |
| **"Mark your attendance first: the day end comes after it."** | The driver has no attendance row for today **or for yesterday**. The day end goes to today's row, or, while there is no attendance for today yet, to yesterday's row (a day that ran past midnight). It cannot reach an older row: an admin can type the time into column **M** and the km into column **O** of that row by hand |
| **"Day end already submitted today (…)"** / **"…for 2026-10-31 (…)"** | The day end can be sent once a day; the first one stands. To correct a wrong km an admin edits column **O** of that row (the km driven is worked out again from it) |
| **A driver shows Present, never Late or Absent after 6 PM** | That is on purpose: drivers have **no cut-off times** (late line and 6 PM absent switch). They count as Absent only when a whole day has passed without attendance. Everybody else is unchanged. A person is a driver by the **Driver** right or `driver` in the Role cell |
| **Team: picking a day shows "needs the latest Code.gs"** | The script is older than the app. Paste the new `Code.gs` and deploy a **New version** (see [[Configuration]]) |
| **"Choose a date up to today."** | The Team screen can show today or any earlier day, not a future day |
| **"Location (GPS) is switched off"** | Turn Location on from the quick settings, then tap Retry |
| **"A fake / mock location was detected"** | Turn off any fake-GPS app, then retry |
| **"Too many wrong passwords"** | Wait the 15 minutes shown, or ask an admin to reset your password |
| **"Your session ended"** | Normal after a password change on another phone, a logout, or 30 days away. Sign in again |
| **Forced "choose a new password" pop-up** | Your password was temporary or too easy. Choose a new one (8+ characters) |
| **Night Hold says closed** | You are outside the night-hold hours. The screen shows today's hours |
| **Leave refused: "write the reason" / "attach a picture"** | Both are required: a reason of 3+ characters and a picture of the application |
| **Take photo does nothing** | Allow the Camera permission (Settings → Apps), or use *Choose picture* |
| **No reminders** | Check 👤 menu → *Attendance reminders*, allow notifications, set the app's battery to *Unrestricted*. They are checked about every 30 minutes |

## The SKU pop-up (the mid day sales update)

| Problem | Fix |
|---|---|
| **The pop-up does not show** | Tap the **📦 MDS** button (bottom bar, left of Attendance): it opens the form, or tells you exactly why it cannot (not the submit time, a day off, no SKUs for you, already sent, attendance not marked). The pop-up shows only on a working day, in the submit time (1:00 to 2:00 PM unless your admin changed it: *Admin Panel → SKU → Submit time*), after your attendance, when your team leader has SKUs and you have not sent them yet. It comes back every time Home or Attendance opens in the submit time, until you send the update. If your admin has just changed the time, open Home again. Check with your admin (*Admin Panel → SKU*). The phone needs the newest app version and the admin needs `Code.gs` `2026-11-30.01` or newer deployed as **New version** (older versions make the phone wait for a changed time up to ten minutes) |
| **"Turn on GPS" and it will not send** | The values are never sent without your live location. Turn Location on (the **GPS settings** button opens it), allow Location for the app, move near a window and tap **Retry**. Turn off any fake-GPS app |
| **"Allow Location for this app"** | Tap Submit, answer *Allow*, then tap Submit again. If you chose *Don't ask again*, allow Location in Android **Settings → Apps → SAM BOND → Permissions** |
| **"The SKU time is over"** | The submit time was over. Nothing was saved. Tell your admin if it happens every day (the phone's slow GPS or network) |
| **The submit time on the website says it is not saved** | *The closing hour must be later than the opening hour*: choose a later "Until" (until midnight is allowed). It needs `Code.gs` `2026-11-29.01` or newer deployed as a **New version**, and asks for **your own** password. A phone with an old app keeps asking only between 1 and 2 PM: install the new build |
| **An admin sees no Manage SKUs on the website** | It needs `Code.gs` `2026-11-28.01` or newer deployed as a **New version**, the newest website files, an admin whose *Admin Panel* menu is not locked, and the Script Property `WEB_ADMIN` not `off`. Every change asks for **your own** password. *One of the SKUs is not in the list any more*: press *Refresh* and try again |
| **An admin or a manager sees no Mid day sales update on the website** | It needs `Code.gs` `2026-11-27.01` or newer deployed as a **New version**, the newest website files, a person who is an admin or has people below them, and the *My Reports* menu not locked. Sign out and in again |
| **"That is too much data for one report"** | The period is too long for one report. Choose a shorter one (the page and the Excel file are for up to 366 days and 20,000 person-days) |

## For admins

| Problem | Fix |
|---|---|
| **An admin action asks for a password** | Menu access, Active/Inactive, a notice for everyone, removing a notice and editing a profile or photo need **your own** password; after one correct entry it is not asked again for 15 minutes |
| **"That APK is signed with a different key"** | `RELEASE_CERT_SHA256` is set and the APK was signed with another key. Use the build signed with your four signing secrets, or clear the Script Property if you really changed the key |
| **"The signing certificate fingerprint is missing"** | The phone you publish from runs an older app version. Update it first |
| **A driver's meter can never be read** | Admin Panel → Entry → 🚗 Car meter check → turn the **number check OFF**: the picture is still required but any picture is enough. Or tell the driver to photograph the km counter alone, close and sharp |
| **Admin Panel isn't in the 👤 menu** | The person's **Role** cell must say `admin`; then refresh Home once |
| **App behaves the old way after editing `Code.gs`** | Deploy a **New version** |
| **Actions shows two website entries ("pages build and deployment" and "pages-build-deployment") and the website never starts after Build APK** | The one with hyphens is GitHub's old publisher: it keeps running while **Settings → Pages → Source** is *Deploy from a branch*. Set **Source** to **GitHub Actions**, then **Actions → pages build and deployment → Run workflow** once; that run also removes the old entry. Build APK starts the website only if the file is named `pages.yml` or `Pages.yml` under `.github/workflows` and the newest `build.yml` is pasted (its summary says *Website publish started* or *Could not start*) |
| **Admin Panel says ⚠ "The server runs an OLDER Code.gs" or "did not say which Code.gs it runs"** | The live script is older than the app. Paste the newest `Code.gs` over the old one in Apps Script, then **Deploy → Manage deployments → ✏️ → Version: New version → Deploy** (see [[Updating the App]], part B). Open the 📲 App tab again: the line turns green |
| **Nothing is written to the Sheet** | The script must be bound to the Sheet or `SHEET_ID` set; run `setup` once |
| **Someone forgot their password** | Admin Panel → Users → **Reset password** (also lifts a lockout) |
| **Someone lost their phone** | In Apps Script run `revokeOneUser` (edit the username inside first) or `revokeEveryone` |
| **No ⬆️ Update card on Home** | The published *build number* must be higher than the installed one. Pull Home down to refresh it |
| **Update download fails or says "damaged"** | Check the internet and tap Update again; or upload the APK again from Admin → App |
| **📱 SMS: "not set up" or nothing arrives** | Run `authorizeSms` once in Apps Script; save the key + Device ID in Admin → 📱 SMS; the spare phone must be on, online, with the SimGate app. See [[SMS Notifications]] |
| **✉️ "E-mail is not allowed yet"** | In Apps Script run `authorizeEmail` once and approve. Then deploy a New version if you pasted new code |
| **✉️ Someone did not get the report** | They need a valid **Email** in My Profile; check their spam folder; Google allows about 100 mails a day |
| **A menu is missing** (for example Leave, Calendar or Target vs Collection) | An admin may have locked it for you: a locked menu is not shown at all. Ask them to tick it again (Admin Panel → Users → 🔐 Menu access); then pull Home down to refresh |
| **🎯 "Cannot use this file" when uploading** | Use the original `.xlsx` (not a photo or PDF). The first rows must hold the column names (Username + Target, or Collection Date + Collection Amount) |
| **🎯 Someone sees "no target or collection for you"** | Their Username in the Excel files must be the same as their app Username |
| **Excel file will not open** | Re-download it; try Share and open in another app. Tell the developer which app complained |

## Building and installing

| Problem | Fix |
|---|---|
| **"Conflicting app signatures"** when installing | Uninstall the old app once, install the new one. Data is safe |
| **APK named `…-TEMP-KEY.apk` / won't update** | The four signing secrets are missing. Add them (see [[Setup Guide]]), uninstall the old app once, install the new one |
| **"App not installed as package conflicts"** | The APK was signed with a different key. Same fix as above |
| **Build APK fails** | Open the run's **Summary** — the *"Build failed – the real error"* box shows the line. The log is the `build-log` artifact |
| **Build is green but *Publish release* is red** | GitHub refused a pre-release with files (immutable releases). The APK is still in **Artifacts**; the current `build.yml` saves such builds as a draft release |
| **A push to the repo is refused (403)** | Upload through the GitHub website (**Add file → Upload files**) instead |

Related: [[FAQ]] · [[Updating the App]]
