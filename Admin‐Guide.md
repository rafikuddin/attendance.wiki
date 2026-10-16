# 🛡 Admin Guide

An **admin** is any user whose **Role** cell in the **Users** sheet says `admin`. Admins see **Admin Panel** in the 👤 menu on Home. The tab bar scrolls sideways:

**👥 Users · 📢 Notices · 🎉 Holiday · 📝 Entry · 📊 Report · 📱 SMS · 📲 App**

> [!NOTE]
> Admin rights are checked **on the server for every request**. Remove `admin` from the Role cell and it takes effect at once.

## Make your first admin

Only someone who can **edit the Sheet** can do this (so an ordinary user can never create an admin).

1. Open `Code.gs` in Apps Script, find `function makeAdmin()`, and change `'manager1'` to your username.
2. Select `makeAdmin` and press **Run** — *or* type `admin` into the **Role** cell yourself.
3. Open or refresh Home; **Admin Panel** appears in the 👤 menu.

---

## 👥 Users

- **Search** by name, username or manager.
- **Add a user:** username, name, manager, optional admin role. Needs **your own password**.
- **Reset a password:** type a temporary one, or leave it blank and the server makes one (shown **once**, with a **Copy** button that clears your clipboard after 1 minute). Needs **your own password**. The person is signed out everywhere and must choose their own password at the next sign-in. A reset also lifts a "too many wrong passwords" pause.
- Each card shows the **app version** on that person's phone: 🟢 latest · 🟠 *needs update* · ⚪ not seen yet.
- **🔐 Menu access** — decide **which menus a person may use**. Tick = allowed, untick = **locked**: *Attendance, Leave, Night Hold, Calendar, Team, Notices, My Reports, My Profile, Manual entry*. A locked menu is greyed with a 🔒 on that person's phone and the **server refuses it** too. The card shows *🔒 Locked: …*. **Unlock all** opens everything again. The button **🔐 Menu access for several people** at the top applies one setting to a whole list (it *replaces* their current settings). The change reaches the phone the next time Home loads (open the app or tap ⟳ on Home); the server refuses a locked option at once. A lock never removes the Admin Panel (that comes from the **Role** cell). *Calendar* and *Profile* hold the person's own data, so locking them hides the screen. Stored in Users column **K (Locked)**; you can also type keys such as `leave,reports` there.
- **📅 Calendar** — that person's pay-period calendar, read-only: attendance with **time and location**, late days, leave, holidays and night holds with hotel and location. Tap *🗺 on map* to open Maps. You see *when and where*, **not** selfies or leave pictures (unless you are above them in the chain).
- **👤 Profile** — view and change their photo, phones, email, emergency contact, bike and laptop. No password is needed for this.

## 📢 Notices

Post a **title + message** to everyone. (Managers can also post a notice for their **own team** from the Notices screen; admins do not see those unless they are in that team.) Shown for **7 days** by default (up to **90**). Remove a notice at any time. Tick **📱 Also send as an SMS** to text it to everyone's phone too — see [[SMS Notifications]].

## 🎉 Holiday

Pick a **date** and a **name**. That day behaves like Friday for everyone: nobody is absent, the Team view shows *Off*, Calendar and Home show the holiday name. Remove it and it counts as a normal working day again.

## 📝 Entry

Two tools in one tab.

### Night hold hours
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

## 📱 SMS

Set up free text messages (httpSMS), see how many of the monthly allowance are left, send a test to yourself, and send any message to everyone, a team or selected people. Needs **your own password**. Full steps on [[SMS Notifications]].

## 📲 App

Publish a new app version for everyone. Details on [[Updating the App]].

---

## Admin checklist

- [ ] Run `securityCheck` in Apps Script now and then (flags easy passwords and Manager loops).
- [ ] Delete sample rows such as `manager1` / `demo` if they still exist.
- [ ] Turn on **2-Step Verification** on the Google account that owns the Sheet.
- [ ] Add holidays before they happen.
- [ ] Lost phone? Run `revokeOneUser` (edit the username inside it first) or `revokeEveryone` in Apps Script.

Related: [[Security]] · [[Configuration]]
