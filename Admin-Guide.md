# 🛡 Admin Guide

An **admin** is any user whose **Role** cell in the **Users** sheet says `admin`. Admins see **Admin Panel** in the 👤 menu on Home. The tab bar scrolls sideways:

**👥 Users · 📢 Notices · 🎉 Holiday · 📝 Entry · 📊 Report · 🎯 Targets · 📱 SMS · 🌴 Leave · 📦 SKU · 🗂 Menu · 📲 App**

> [!NOTE]
> Admin rights are checked **on the server for every request**. Remove `admin` from the Role cell and it takes effect at once.

## Make your first admin

Only someone who can **edit the Sheet** can do this (so an ordinary user can never create an admin).

1. Open `Code.gs` in Apps Script, add a Script Property `MAKE_ADMIN_USER` (Project Settings → Script Properties) with your username, then run `makeAdmin`.
2. Select `makeAdmin` and press **Run** — *or* type `admin` into the **Role** cell yourself.
3. Open or refresh Home; **Admin Panel** appears in the 👤 menu.

---

## 👥 Users

- **Search** by name, Employee ID or manager.
- **Add a user:** Employee ID, name, manager, optional admin role. Needs **your own password**.
- **Reset a password:** type a temporary one, or leave it blank and the server makes one (shown **once**, with a **Copy** button that clears your clipboard after 1 minute). Needs **your own password**. The person is signed out everywhere and must choose their own password at the next sign-in. A reset also lifts a "too many wrong passwords" pause.
- Each card shows the **app version** on that person's phone: 🟢 latest · 🟠 *needs update* · ⚪ not seen yet.
- **📝 Sign-up requests** — people can ask for an account on the login page (their e-mail is verified with a code). In **Users → 📝 Sign-up requests** you see who is waiting: **Approve** (your password + the line manager; the account is created and they are told by e-mail) or **Reject**. The tick box **Let people create accounts on the login page** turns sign-up on or off. Nobody can sign in before you approve.
- **🔑 Forgot password by e-mail** — people can reset their own password from the login page with a code e-mailed to their **My Profile** address. One-time: run `authorizeEmail` in the Apps Script editor (the same permission as e-mail reports). Anyone without an e-mail in My Profile, or inactive, cannot use it; use **Reset password** on their card instead.
- **⛔ Active / Inactive** — every user card shows **Active** (green) or **Inactive** (red) and a **Make Inactive / Make Active** button. An inactive person cannot sign in, is signed out on every phone immediately and is left out of the people lists; their data stays. They are also left out of **team counts / total members, SMS and notification recipients, reports, Target vs Collection and survey audiences**; anyone who reported to an inactive manager moves up to the next active manager. You cannot make yourself inactive. Stored in Users column **L (Inactive)**. **Make Inactive asks two questions: the _Last working day_ (a date, within a year of today) and _Remarks_.** Both are saved on the Users tab (columns **LastWorkingDay**, **InactiveRemarks**, **InactiveBy** = who and when; created automatically) and shown on the person's card. An **e-mail is sent automatically to every active line manager above the person (their manager, that manager's manager, …) and to every active admin**: name, Employee ID, last working day, remarks, who did it. People with no e-mail in My Profile, and inactive managers/admins, are skipped (the app tells the admin how many were e-mailed and how many have no e-mail). If the mail service fails or the daily quota is used up, the account is still made inactive. Making someone Active again clears the date/remarks and sends no mail. The account is switched off immediately; the last working day is a record, not a timer. Needs the same mail permission as the other e-mails (`authorizeEmail`).
- **🛒 Orders setup and rights** — products, customers, offers and the *Accounts* / *Delivery* rights (*Menu access → EXTRA RIGHTS*): see [[Orders]].
- **⬇️ Downloads** — upload PDF files for everybody to view and save, hide or delete them (**⬇️ Downloads** in the 👤 menu); see [[Downloads]].
- **🔐 Menu access** — decide **which menus a person may use**. Tick = allowed, untick = **locked**: *Attendance, Leave, Night Hold, Calendar, Team, Notices, My Reports, Target vs Collection, Surveys, Orders, Downloads, My Profile, Manual entry* and, for an **admin**, **🛠 Admin Panel** (a locked admin loses the Admin Panel entry and the server refuses their admin actions; you can **never lock your own** Admin Panel, so one admin can always unlock another). A locked menu is **not shown at all** on that person's phone (it is gone from the 👤 side menu, the bottom bar, the Home buttons and tiles, the Night hold section and the 🔔 bell) and the **server refuses it** too. The card shows *🔒 Locked: …*. **Unlock all** opens everything again. The button **🔐 Menu access for several people** at the top changes **only what you tick** for a whole list: every row starts on *no change*; tap a row to cycle it (menus: *no change → ✅ Allow → 🔒 Lock*; extra rights: *no change → ➕ Give → ➖ Take away*). A line at the bottom says what will change for the N people, and rows left on *no change* stay exactly as they are for each person, so nobody's other locks or rights are wiped by accident. The change reaches the phone the next time Home loads (open the app or tap ⟳ on Home); the server refuses a locked option at once. Admin rights themselves still come from the **Role** cell; the 🛠 Admin Panel tick only switches the panel off for that admin. *Calendar* and *Profile* hold the person's own data, so locking them hides the screen. Stored in Users column **K (Locked)**; you can also type keys such as `leave,reports` there.
- **📅 Calendar** — that person's pay-period calendar, read-only: attendance with **time and location**, late days, leave, holidays and night holds with hotel and location. Tap *🗺 on map* to open Maps. You see *when and where*, **not** selfies or leave pictures (unless you are above them in the chain).
- **👤 Profile** — view and change their photo, phones, email, emergency contact, bike and laptop. No password is needed for this.

### 🙂 Reset face
A user card shows *Face reference saved (n of 3 selfies)* once the face check has seen them. **Reset face** (needs your own password) deletes that reference; the next selfies build a new one. Use it when the first selfie was not the real person, or after a big change of look. Old attendance is not changed.

## 📢 Notices

Post a **title + message** to everyone. (Managers can also post a notice for their **own team** from the Notices screen; admins do not see those unless they are in that team.) Shown for **7 days** by default (up to **90**). Remove a notice at any time. Tick **📱 Also send as an SMS** to text it to everyone's phone too — see [[SMS Notifications]].

## 🎉 Holiday

Pick a **date** and a **name**. That day behaves like Friday for everyone: nobody is absent, the Team view shows *Off*, Calendar and Home show the holiday name. Remove it and it counts as a normal working day again.

## 📦 SKU

Controls the **mid day sales update pop-up** (see [[Attendance]]). Four things on this tab:
0. **⏰ Submit time**: the hours people may send it (*From* and *Until*, whole hours, the same day; the closing hour must be later than the opening hour; until midnight is allowed). It starts at **1:00 PM to 2:00 PM**. Phones know a new time the next time Home or Attendance opens; the pop-up keeps coming back there until the person sends the update. On the website it is under **Manage SKUs** and asks for your own password.
1. **Add a SKU**: type a name (for example *Milk 500g*) and press *Add SKU*. Names cannot repeat. Remove one with **✕**: it disappears from every team leader's list; what people already sent stays in the sheet with its name.
2. **TEAM LEADERS**: every person who has people below them is listed with the SKUs they have now. **Tap one**, tick the SKUs (any number) and *Save*. Everybody below that team leader gets exactly those SKUs in the pop-up; if you tick none, that team gets no pop-up. A person gets the SKUs of the **nearest** team leader above them who has any, so a team leader's own manager can also have SKUs and the people without a SKU team leader in between use his.
3. **👁 See what people sent**: for today (or *Other day*) each person's time, the value of every SKU and the place (address and coordinates) it was sent from. The same data is in the **SkuEntries** sheet, one row for each SKU of each person each day, so you can sum it with a pivot table.

Only admins can change this: in the app, or in a browser on the website's **SKU** page under **Manage SKUs** (the same three things; every change there asks for your own password and is written to the **WebAdminLog** sheet; see [[Website Dashboard]]). To **read** what people sent, open the website's **Mid day sales update** (everybody or your own team, with an **Excel** button; see [[Website Dashboard]]). New team leaders and new SKUs work at once; phones need nothing but the new app version.

## 📝 Entry

Four tools in one tab: night hold hours, the live check switch, the car meter check switch, and manual entry for a chosen date.

### 👁 Live check before the selfie
A card on this tab shows whether the live check is **ON** or **OFF** and has one button to flip it. It asks for your own password. Phones pick the change up the next time someone opens Attendance. (The same setting is the Script Property `LIVE_CHECK`: `off` = off, anything else = on.)

### 🚗 Car meter check (drivers)
A person with the **Driver** right takes a back-camera picture of the car meter after the selfie, and the phone reads the km number from it before the Submit button shows (see [[Attendance]]). This card shows whether that **number check** is **ON** or **OFF** and has one button to flip it (asks for your own password). **OFF** = a driver still must take the meter picture, but any picture is enough (use it when the meters in your cars cannot be read by a phone, for example old dials with rolling digits). The same setting is the Script Property `METER_CHECK`: `off` = off, anything else = on. At the end of the work day the driver also sends a **🏁 Day End**: a second meter picture, checked the same way, with no selfie or location (see [[Attendance]]); this switch covers both pictures. It is saved in the same Attendance row (columns M to O, see [[Configuration]]) and the km driven that day is shown to the driver and to the line managers above.

**Who is a driver?** Either *Users → the person → 🔐 Menu access → EXTRA RIGHTS → 🚗 Driver*, then Save (or tick it for several people at once from the multi-select), **or** write the word `driver` in the person's **Role** cell of the Users sheet (column F, the same column where an admin has `admin`; spaces and capitals do not matter). With the Role cell the person's card shows *🚗 Driver (Role column)* and the tick in Menu access is fixed: to take the right away, clear the Role cell. The person sees the change the next time they open Attendance; their phone must have the updated app. **A driver has no cut-off times:** never marked *Late*, never switched to *Absent* at 6 PM (shown *Pending* until the day is over), and can send attendance and the Day End at any hour, also after midnight (the Day End then closes the day before). See [[Attendance]] and [[Configuration]].

### 📍 Movement tracking (Track movement)
Tick **📍 Track movement** for a person: *Users → the person → 🔐 Menu access → EXTRA RIGHTS → 📍 Track movement*, then Save (or tick it for several people at once from the multi-select; a bulk save **replaces** everybody's extra rights, so tick the other rights again as well). The person's card then shows *📍 Movement is tracked…*.

- **What happens:** after that person submits attendance, their phone shares its location **every 10 minutes** until **6 PM**. **A driver** is tracked until the **Day End** is sent (6 AM of the next day at the latest). Nothing is shared before attendance, after the stop time, or for people without the tick.
- **What the person sees:** a one-time message explaining it, and a permanent notification “📍 Sharing your location” while it is on. **Tell your staff before you switch it on**, and check what your local rules and contracts say about location data.
- **Who sees the route:** the person (tap the notification), every line manager above them (*Team → the person's card → 🛰️ Movement*), and admins. On the website the same people use **Location → Shared locations**: a day at a time, everybody who shares a location with the last place, every point with a Google Maps link and the route link (see [[Website Dashboard]]). Each day is one row in the **Track** sheet (see [[Configuration]]); rows older than 90 days are deleted automatically.
- **It needs:** the updated app **and** the updated `Code.gs` (a new deployment), the phone's **Location** switched on and the app's battery use set to **Unrestricted**. No “allow all the time” location permission is asked: tracking starts while the app is open (right after the attendance) and goes on in the background. If a phone kills the app, the points are missing until the app is opened again. See [[Troubleshooting]].
- **To stop it:** untick the right and Save; the phone stops at its next contact with the server, and the Team card stops showing the line.


Choose **when people may submit** a night hold — for example *9 PM → 6 AM* or *8 PM → 5 AM*. If the closing hour is earlier than the opening hour, the window runs through midnight. The server enforces it, and **every phone updates its Night Hold screen text automatically**.

### Manual entry for a chosen date
Open **one past date (or today)** for **attendance** or **night hold**, then choose **who** may fill it:

| Scope | Who |
|---|---|
| **Everyone** | All users |
| **A whole team** | A manager and everyone below them |
| **Selected people** | A searchable list |

- Optional **time to record** (24-hour, e.g. `09:00`). Empty = the real time.
- Needs **your own password**.
- The chosen people see **📝 Manual entry** in their 👤 menu, pick the date and fill the normal screen. **Live selfie and GPS are still required.**
- Each person can fill each opened date **once**. Entries are marked **[Manual]** in the Address column, and opened dates are kept on a **ManualEntry** tab.
- Switch a date off with **✕** — people who have not filled it in yet lose it at once.

## 📊 Report

Download Excel files, or **✉️ e-mail every person their own report**. Details on [[Reports and Excel]].

## 🎯 Targets

Upload the **Target** Excel file and the **Sale Collection** Excel file so everyone can see their target against what they collected (managers: their team too). Needs **your own password**. Full steps on [[Target vs Collection]].

## 📱 SMS

Set up free text messages (SimGate), see how many of the monthly allowance are left, send a test to yourself, and send any message to everyone, a team or selected people. Needs **your own password**. Full steps on [[SMS Notifications]].

## 🌴 Leave
Set how many days a year each kind of leave gives: **Casual, Sick, Earn and Paternity**. Start values are 10 · 14 · 17 · 3.

1. Open **Admin Panel → 🌴 Leave**.
2. Change a number (a whole number from 0 to 365). **↺ Fill in the standard days** puts 10 · 14 · 17 · 3 back.
3. Press **Save leave days**. The app lists exactly what changes; confirm with **Save**.

> [!NOTE]
> The new numbers apply to **everyone** straight away: the Leave screen, Home and the check when someone applies. A person who already used more than the new number simply has **0 left**; leave that is already approved or pending is never changed or cancelled.

The numbers are kept in the Script Property `LEAVE_QUOTA`. If that value is ever damaged, the standard days are used.

## 🗂 Menu
Arrange the **Home screen** and the **menus**, for everyone: move, hide and add.

1. Open **Admin Panel → 🗂 Menu**. You see four lists: **Home screen: sections**, **Side menu: Menu**, **Side menu: Settings** and **Admin Panel tabs**, and a box **Your own menus**.
2. **Move** an entry with **▲** and **▼**.
3. **Hide / show** with **👁 / 🚫** (not on the Admin Panel tabs). A hidden entry shows "(hidden)" here and disappears from the phones. The Admin Panel entry, *Change Password* and *Update app* can never be hidden.
4. **Add a new menu** with **➕ Add a new menu**: an icon, a name (up to 30 letters), what it does — **open a web link** (must start with `https://`) or **show a text** (up to 1000 characters) — and where it shows: the **side menu**, a **tile on the Home screen** ("More"), or **both**. Up to 12. **✏️** edits one, **🗑** deletes one.
5. Press **Save** and confirm. **↺ Standard order** puts the original order back and shows everything again (your own menus are kept; press Save to apply).

Adding, changing or deleting your own menus asks for **your admin password**, because a menu can open a link for everyone. Moving and hiding do not.

The Admin Panel tab bar re-orders straight away. Phones get the new Home screen and side menu the next time the Home screen loads. *Home* always stays at the top of the side menu, and the "new app version" card always stays at the top of Home.

> [!NOTE]
> Hiding only removes the shortcut. Who may use a feature is still decided by [Menu access](Admin-Guide#-users) and the person's role, and the server enforces that.

In the side menu, **🛠 Admin Panel** opens like a folder: tap it to show or hide its tabs (in your chosen order), and tap a tab to go straight to it. The search box also finds the tabs.

## 📲 App

Publish a new app version for everyone. Details on [[Updating the App]].

**🖥 Server (Code.gs) line:** at the top of this tab (and as one small line at the top of the *Users* tab) the app tells you which `Code.gs` is live. Green **✓ up to date** = the server is as new as this app expects. Orange **⚠** = the live script is older than the app (the newest `Code.gs` was not pasted, or was pasted but not deployed as a **New version**). The fix is on [[Updating the App]], part B.

**Compulsory updates:** the publish box **Compulsory: people cannot use the app until they install it** is ticked by default. Phones with an older build then show only a full-screen **Update required** page (Download and install / Check again, Back does nothing) until the new build is installed. Use **Make it optional** on the published version's card (needs your password) to release everyone.

---

## 🌐 Admin Panel in a browser

Admins can also do the everyday office work from a computer or phone browser: sign in at **https://rafikuddin.github.io/attendance/dashboard/** and open the **Admin** group in the side menu. It has **Users** (add, active / inactive, password reset, face reset, menu access and extra rights), **Sign-up requests**, **Holidays**, **Notices** (no SMS) and **Settings** (night hours, live check, meter check, leave days). The **SKU** page has **Manage SKUs** (add or remove a SKU, tick the SKUs of each team leader). Every change asks for **your own password** again and is written to the **WebAdminLog** sheet. App updates, downloads, targets, orders, SMS, e-mail, surveys and profile edits stay in the app. To switch just this part off, set the Script Property `WEB_ADMIN` = `off`. Details: [[Website Dashboard]].

## Admin checklist

- [ ] Run `securityCheck` in Apps Script now and then (flags easy passwords and Manager loops).
- [ ] Delete sample rows such as `manager1` / `demo` if they still exist (new installs no longer create them).
- [ ] Six actions ask for **your own password** (menu access, active/inactive, notices for everyone, removing a notice, editing someone's profile or photo); after one correct password you are not asked again for 15 minutes.
- [ ] Turn on **2-Step Verification** on the Google account that owns the Sheet.
- [ ] Add holidays before they happen.
- [ ] Lost phone? Run `revokeOneUser` (edit the username inside it first) or `revokeEveryone` in Apps Script.

Related: [[Security]] · [[Configuration]]
