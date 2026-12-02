# 🌐 Website Dashboard

Sign in to your reports **in a browser**, on a phone or a computer: **https://rafikuddin.github.io/attendance/dashboard/** (also the **Sign in** button at the top of the project website).

It uses the **same Employee ID and password** as the app. For most people it is **reports only**: you can look at reports and download the Excel files. A **line manager** also gets a **Leave applications** menu to approve or reject the leave of the people below them (see *The Leave applications menu* below) and a **Mid day sales update** to read what the team sent in the 1 PM SKU pop-up (see *The Mid day sales update menu* below; an admin can also add and remove SKUs and choose them for team leaders under *Manage SKUs*). An **admin** (whose *Admin Panel* menu is not locked) also gets an **Admin** menu to manage the office from the browser (see *The Admin menu* below).

The page has a quiet look in the app's own colours: a warm grey page, white cards and a clay-brown accent. If your phone is set to dark, the page is dark with a butter-yellow accent instead. On a computer the menu is on the left; **on a phone press the ☰ button** (top left) to open it. The sun / moon button switches between light and dark, **Refresh** loads the report again, and the last round button (an arrow leaving a door) signs you out.

## Who sees what

The server decides, exactly as in the app.

| Who | Tabs | What they see |
|---|---|---|
| **Everyone** | **My report** | Their own days |
| **Managers** | **My report**, **My team**, **Leave applications** (under *Team*), **Mid day sales update** (under *SKU*) and **Shared locations** (under *Location*) | Their own days, everybody below them, the leave applications of everybody below them, what they sent in the SKU pop-up and where the people who share a location were |
| **Admins** | **My report**, **My team**, **Everyone**, **Mid day sales update** with **Manage SKUs**, **Shared locations** | The whole company (the page opens on *Everyone*); the Mid day sales update shows everybody or the admin's own team; *Manage SKUs* changes the SKUs and who gets them |

A person whose **My Reports** menu is locked (*Admin Panel → Users → Menu access*) gets in but sees *Reports are switched off for your account*. Locked menus apply on the website too.

## Using it

1. Open the address above (or the **Sign in** button on the project website).
2. Type your **Employee ID** and **password**, then **Sign in**. Press the eye button to check what you typed.
3. Pick **My report**, **My team** or **Everyone** in the menu, and a **period**. The page opens on **Today** (the office day, Dhaka time: the numbers, the *Today* strip and the people table for this one day; no bar chart, because one day is one bar). Other choices: *This pay period* (26th → 25th), *Last pay period* or *Choose dates…* (up to 366 days; days that have not happened yet are not counted). Press **Show** after choosing dates.
4. Read the page from the top:
   - **Today** (teams): how many are in, late, on leave, not in yet or absent, and a list of who is not in.
   - **Numbers**: tiles for present, late (inside present), leave, absent, day off, night holds, driver km, pending. Each tile has a coloured dot (green on time, amber late, blue leave, red absent, grey day off) and a line of context such as the share of the counted days; the big *Present* tile also shows the counted days in one segmented bar. For a team the tiles count *person-days*: one person on one day is one day. **Press a tile** to see what is behind the number: for a team, the people (most first, with their count; *Day off* lists the days), for one person the dates with the check-in time. A tile showing 0 has nothing behind it and is not pressable. Press a name for that person's calendar; *Back* returns to the list.
   - **Day by day** (teams): one pill-shaped bar for each day on a light track: green on time, amber late, blue leave, red absent (each is also named in the legend and in the table). Point at a bar to read that day: it stays at full strength, the other days fade a little, and a dark pill above it says how many were in. The **Present** card also has a **Counted days** bar (the share of on time, late, leave, absent and not in yet) and a line over the days. **Press a bar** (or press *Enter* after choosing a day with the arrow keys, or the *Show who* button under the chart) to open the day: who was on time, late, on leave, absent or not in yet, with check-in times; *Previous day* / *Next day* move along. The *Today* strip opens today the same way. *Show these numbers as a table* gives the same numbers as text.
   - **People** (teams): a table you can sort (press a column title) and search (name, Employee ID, job or manager). Press a name to open that person's **calendar**.
   - **Calendar**: one box for each day with the letters used in the app: **In**, **Late**, **Abs**, **Off**, **Pend**, and **CL / SL / EL / PL** for the leave types. When 80 people or fewer are on the page, the check-in time is shown in the box. **Press a day** to see more under the calendar: the check-in time (and *Late* with the late reason), the **place** (address and position) with an **Open in Google Maps** link (it opens in a new tab), the face-check result (only when you look at somebody else's day) and, for a driver, the car-meter numbers. A day with a **night hold** has a small **moon** and also shows the night hold: time, hotel, area, place and its own map link. The **Night holds** chip above the calendar lists every night hold of the period. Days without a check-in (absent, day off, leave) just say so. No photo is shown on the website. You see your own days; an admin sees anybody; a line manager sees the people below them only with the *view team profiles and calendars* right (Admin Panel → Users → Menu access → Extra rights), the same rule as in the app.
5. **Excel files** at the bottom: *Attendance sheet*, *Salary sheet* and *Night holds*, for the people and the dates on the page. They are the same files as in the app.
6. **If your Attendance is switched off** (an admin unticked *Attendance* in Menu access), the site shows no *My report* for you, only a message. A manager still sees *My team* (without their own row); an admin still sees *Everyone*. The phone app is not changed. An admin can bring it back by ticking *Attendance* again.
7. When you finish, press **Sign out**. Always do this on a shared computer.

## The Leave applications menu (line managers)

A manager (anybody who has people below them) sees **Leave applications** under **Team** in the menu, with a small orange number: how many applications wait for a decision. It is the website version of the leave list in the app's Team screen. If an admin locked your **Team** menu (*Menu access*), the item is gone.

1. **Open it.** The page lists the leave applications of **everybody below you, at every level**. Three buttons at the top show the numbers: **Pending** (always all of them, whatever year they are for), **Approved** and **Rejected** (for the chosen **Year**, which appears when you look at those two). The search box finds a name, an Employee ID or a leave type.
2. **Read a card.** Name and ID, the status, the leave type, the dates (and the number of days), the reason, a small bar with that person's balance for the type (*13 of 14 days left after this one*: a pending application already counts as used) and, in amber, a warning when team mates are also off on those days. The application that starts first is on top.
3. **Approve or Reject.** Press the button, then **Yes, approve** (or **Yes, reject**) to confirm, or **Cancel**. The card moves to the other list and the numbers change at once. The person sees the result in the app. If somebody else decided the same application a moment before you, the page says *already decided* and shows the newest list; nothing is overwritten.
4. **Review.** Press **Review** (or the name) to open a window with everything: leave type, dates, when it was applied, the full reason, the balance (*Used*, *Pending*, *Left*, *Yearly days*), who else is off on those days, and for a decided one *Approved by … · date*. **Previous** and **Next** go through the list you were looking at, so you can review them one after the other. **Show the picture** brings the picture of the leave application (only when you press it; press the picture to zoom). The picture is not saved on your device and is forgotten when the window closes. Pending ones have **Approve** and **Reject** at the bottom of the window too.

The same rules as in the app: only somebody **above** the person can decide, never for yourself, and nobody outside your team. The decision is written to the *Leaves* sheet (**DecidedBy** and **DecidedOn**), like in the app. No password is asked, like in the app. Needs `Code.gs` `2026-11-21.01`.

## The Shared locations menu (admins and line managers)

An **admin**, and a **line manager** (anybody who has people below them), sees **Shared locations** under **Location** in the menu, as long as *My Reports* is not locked (a manager also needs *Team* open). It shows what the phones of the people with the extra right **Share location** (*Track movement* in the app: *Admin Panel → Users → Menu access → Extra rights*) sent after attendance.

- **Who:** an admin chooses **Everyone** or **My team**; a manager sees **everybody below, at every level**.
- **Which day:** it opens on **Today**. The **‹ ›** buttons move one day, **Today** comes back, and the date box takes any day (points are kept 90 days).
- **The list:** how many people **shared a location** and the number of points; then a line for each person who has the right or has points that day: the number of **points**, the **last time**, and a **Last place** link that opens the last point in Google Maps. A person with nothing says **No attendance yet** (attendance not marked) or **No point yet** (attendance marked, the phone has not sent one). Filters: **Everyone / Shared / Nothing yet**; the search box finds a name, an ID or a team leader.
- **The whole day of one person:** press the name. The window shows the attendance time, the points, the **km**, the first and last point, **every point in time order** (time, how close the phone said it was, the metres from the point before) with its own **Map** link, one **Whole route in Google Maps** link and a small **sketch** of the route.
- **About the route link and the sketch:** a map link takes only about 11 places, so the route link uses the first point, the last point and up to 9 spread in between. The sketch joins the points in time order (green first, red last); it shows the shape of the day, **not the roads**, and the page loads no map pictures. The links open the real map.
- **Today:** phones send a point about every 10 minutes after attendance until 6 PM (a driver until the Day End), so press **Refresh** for newer points.
- **It is read only.** The website can show points but never send or change them. A manager is refused *Everyone*, and nobody sees a person outside their own tree. It needs `Code.gs` `2026-12-01.01` deployed as a **New version** and the new website files (no `worker.js` change).

## The Mid day sales update menu (admins and line managers)

An **admin**, and a **line manager** (anybody who has people below them), sees **Mid day sales update** under **SKU** in the menu. It shows what people sent in the **1–2 PM SKU pop-up** of the app (see [[Attendance]]). If an admin locked your **My Reports** menu (*Menu access*), the item is not there.

1. **Open it.** An admin sees **Everyone** and **My team** at the top (*Everyone* is the whole company, *My team* is the people below you); a manager sees **everybody below, at every level**, and has no choice to make. The page opens on **Today**. Under **Period** choose *This pay period*, *Last pay period* or *Choose dates…* (up to 366 days), then press **Show**.
2. **The numbers.** *People who sent* (for one day also *of N who were due*: people who marked attendance and have a team leader with SKUs), and *Not sent yet* (one day) or *Entries* (more days). **Total of each SKU** shows one bar for each SKU with the sum of everybody and the number of people.
3. **The lists.** **People** (one day: **Sent**) has a row for each person: team leader, **days sent** (more than one day), the **total of each SKU** and the time or the last day. Press a column name to sort; type in the search box to find a name, an ID or a team leader. **Entries** (more than one day) has one row for each person and day, newest first. For one day, **Not sent yet** lists the people who marked attendance, should have sent and have not (the first 300).
4. **Details.** Press a name. For one day you see the **time**, the value of every SKU, the **address** the phone gave and a **Google Maps** link. For several days you see the person's total and every day; press a day for its details, **Back** returns.
5. **Excel.** The **Excel** button downloads what is shown (the same people and dates) as a file with a sheet **Summary** (a row for each person, the total of each SKU, and a TOTAL row) and a sheet **Entries** (a row for each person and day: date, user, team leader, time, the value of each SKU, latitude, longitude and place). The file holds every entry, even when the page lists only the newest 4000.

The report itself changes nothing: the SKUs and who gets them are set under **Manage SKUs** (admins, below) or in the app (*Admin Panel → SKU*). The server decides who may see what: a manager is never sent anybody outside the team, and only an admin whose Admin Panel menu is not locked can ask for *Everyone*. Needs `Code.gs` `2026-11-27.01`.

## Manage SKUs (admins only)

An **admin** whose *Admin Panel* menu is not locked sees two buttons at the top of the SKU page: **Report** and **Manage SKUs**. (A line manager who is not an admin sees the report only.) **Manage SKUs** is the same as *Admin Panel → SKU* in the app.

0. **Submit time.** *From* and *Until* are the hours people may send the update (whole hours, the same day; the closing hour must be later than the opening hour; until midnight is allowed). It starts at 1:00 PM to 2:00 PM. Press **Save time**: your own password is asked. Phones know the new time the next time Home or Attendance opens.
1. **Add a SKU.** Type a name (for example *Milk 500g*, 2 to 40 characters, starting with a letter or a number) and press **Add SKU**. A name that is already in the list is refused.
2. **Remove a SKU.** Press **Remove** next to it. The page asks *Remove …?* first and says how many team leaders have it. It is taken away from every team leader; what people already sent stays in the reports with its name.
3. **Choose the SKUs of a team leader.** Under **Team leaders** press a name (everybody who has people below them, with the SKUs they have now). A window shows a **tick for every SKU**: tick as many as needed (up to 30; **Tick all** and **Clear all** help) and press **Save SKUs**. Everybody below that team leader then gets exactly those SKUs in the 1–2 PM pop-up. With no tick, nobody below is asked.
4. **Your password.** Every change asks for **your own password** in a small window (the same as the Admin menu). A correct password also lets the next changes through for 15 minutes without asking again; it is kept in the page's memory only. Every change is written to the **WebAdminLog** sheet.
5. **If it stops.** If an admin locked your *Admin Panel* menu, or the Script Property `WEB_ADMIN` is `off`, the page opens again as the plain report and says why. *See what people sent* stays in the app; the **Report** shows the same.

Needs `Code.gs` `2026-11-30.01` and the newest website files (no new `worker.js`; the phones need the new app build to follow a changed submit time).

## The Admin menu (admins only)

An admin sees an **Admin** group under the report tabs. Nobody else does: the server decides, the page only follows. If an admin's **Admin Panel** menu is locked (*Menu access*), or the website part is switched off (`WEB_ADMIN` = `off`), the group is gone.

| Page | What you can do |
|---|---|
| **Users** | Search and filter people. Press a name to open them: **Make inactive** (last working day and remarks; they are signed out everywhere and the line managers and admins get an e-mail) or **Make active again**; **Reset password** (a temporary password is shown **once**, with a *Copy* button; the person must choose their own at the next sign-in); **Reset face data**; **Menu access** and **Extra rights** (tick = allowed, untick = locked; *Save* is enabled only when something changed; you cannot lock your own Admin Panel). **Add user** makes a new account (Employee ID, name, line manager, admin or not; a temporary password is made unless you type one). |
| **Sign-up requests** | Close or open sign-up. **Approve…** (with a line manager, optional) or **Reject** a request. |
| **Holidays** | Add a holiday (date and name) or remove one. Friday is always a day off. |
| **Notices** | Post a notice for everybody (title, message, days to show) or remove one. A text message (SMS) is only possible from the app. |
| **Settings** | Night hold opening and closing hours; the *Live check* and *Meter check* safeguards (on / off); yearly leave days for each leave type. |

**Your password at every change.** A small window asks for **your own password** before each change. A wrong one is shown in that window and nothing changes; five wrong tries pause the account for 15 minutes, as in the app. After a correct password you are not asked again for **15 minutes** for the next changes (a line says so at the top; **Ask for my password again** ends it; so does *Sign out*). **Add user**, **Reset password** and **Approve** always ask. The password is sent with that one change and is not kept on the page.

**A record of every change.** Each change made from the website is added to the **WebAdminLog** sheet: when, which admin, what, about whom and what was set. It never contains a password, a temporary password or a token.

**Left to the app on purpose:** app updates, downloads, targets, products and orders, SMS, e-mail, surveys, editing profiles and photos, opening a date for manual entry, and the menu layout.

## What it cannot do

Check in, ask for leave, change a profile or a password, or anything else in the app. The server refuses every request from the website that is not a report, the leave applications of a line manager's own team, the Mid day sales update of the people below an admin or a manager, the shared locations of the people below an admin or a manager (read only), or, for an admin, one of the Admin menu actions above or the *Manage SKUs* actions (add, remove, choose SKUs). A person who must **choose a new password** (a new account, or a weak password) has to open the **app first**; the website will not sign them in until they have done that.

## How long you stay signed in

- **15 minutes without use** → signed out by the page.
- **6 hours** at the most, then the server ends the sign-in. This cannot be made longer on the website.
- **Sign out** ends that one website sign-in at once. It does **not** sign out your phones, and signing in on a phone does not sign out the website.
- A password change, an admin switching the account off, or an admin revoking the account also ends the website sign-in.
- Closing the tab ends it too: the sign-in is kept in that one browser tab and nowhere else.

## For the admin: switching it on (one time)

1. **Code.gs** (`2026-11-30.01` or newer so the phones know a changed submit time at once; `2026-11-29.01` or newer for the Submit time and the name *Mid day sales update*; `2026-11-28.01` or newer for Manage SKUs; `2026-11-27.01` or newer for the Mid day sales update; `2026-11-21.01` for the Leave applications menu; `2026-11-19.02` or newer when an admin's *Attendance off* must also close *My report* on the site; `2026-11-19.01` for *where and when* on a pressed day; `2026-11-18.01` for the Admin menu; `2026-11-17.01` is enough for reports only): paste it into Apps Script, then **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**.
2. **worker.js**: paste it into the Cloudflare Worker (**Edit code → Deploy**). Keep the two secrets (`APPS_SCRIPT_URL`, `APP_KEY`). The new `worker.js` lets browsers on the project website (`https://rafikuddin.github.io`) talk to the Worker, and refuses browsers on any other website. The phone app is not affected. See [[Cloudflare Front Door]].
3. **Website files**: upload the new `update.zip` (it contains `docs/dashboard/` and the new `docs/index.html`), wait for **Build APK**, and let **pages build and deployment** publish the site.

If you do not use the Cloudflare Worker, or your site has another address, change `API` at the top of `docs/dashboard/dashboard.js` and the `connect-src` in the first lines of `docs/dashboard/index.html`, and add the site's address to `ALLOWED_ORIGINS` in `worker.js`.

### Switching only the Admin menu off

In Apps Script: **Project Settings → Script Properties → Add** `WEB_ADMIN` = `off`. The Admin menu goes away and the server refuses every admin action from the website at once; reports on the website and the app are not affected. Delete the property to bring it back. No new version is needed.

### Switching website sign-in off

In Apps Script: **Project Settings → Script Properties → Add** `WEB_LOGIN` = `off`. From that moment nobody can sign in on the website and the website sign-ins that are open stop working. The phones are not affected. Delete the property (or set it to anything else) to switch it on again. No new version is needed.

## Safety

- The page holds **no secret**. The only address in it is the Worker's, which is already inside every APK.
- The sign-in is a **website-only token**: it can ask for reports and, for an admin, the Admin menu actions only; it lasts at most 6 hours, is never renewed and is ended by *Sign out*. Every admin change asks for the admin's own password again and is written to the **WebAdminLog** sheet.
- The same **5 wrong passwords → 15 minute pause** rule as the app counts website tries too.
- Nothing from your reports is saved in the browser. The sign-in token lives in the tab (`sessionStorage`) and is deleted at *Sign out*. No cookies, no tracking, no outside scripts or fonts (the Inter and Big Shoulders font files are part of the site).
- Everything from the server is shown as plain text, never as web-page code. The page's Content-Security-Policy allows only the website's own files and the Worker.
- The page asks search engines not to list it (`noindex`).

## If something does not work

| You see | Do this |
|---|---|
| **The server answered, but it does not let this website read the answer yet** | The Cloudflare Worker still has the old code. Paste the newest `worker.js` (Edit code → Deploy). The app is not affected. |
| **Could not reach the server** | The internet is down, or the Worker address is wrong or the Worker is switched off. Try the app too. |
| **Sign-in on the website is switched off** | An admin set `WEB_LOGIN` = `off`. Use the app, or ask the admin. |
| **Please open the SAM BOND app first and choose your own new password** | Do that in the app, then sign in here again. |
| **Too many wrong passwords** | Wait the minutes it says. An admin can lift it with *Reset password*. |
| **Your sign-in has ended** | Normal after 6 hours, a password change or an admin change. Sign in again. |
| **Reports are switched off for your account** | An admin locked *My Reports* for you. |
| **No Shared locations menu** | Only an admin, or a manager whose *Team* and *My Reports* menus are not locked, sees it, with `Code.gs` `2026-12-01.01` or newer deployed as a **New version** and the new website files uploaded. Sign out and in again after fixing it. |
| **A person is listed with *No attendance yet* / *No point yet*** | The person has the **Share location** right but marked no attendance that day, or the phone has not sent a point yet (the app must be updated, Location on, battery use *Unrestricted*; see [[Troubleshooting]]). |
| **No Admin menu** | Only an admin whose *Admin Panel* menu is not locked sees it, with `Code.gs` `2026-11-18.01` or newer deployed as a **New version**. Sign out and in again after fixing it. |
| **The Admin Panel on the website is switched off** | An admin set `WEB_ADMIN` = `off`. Delete it to bring the menu back, or use the app. |
| **Your own password is wrong** | The password window wants **your own** password. Five wrong tries pause the account for 15 minutes. |
| **Only an admin can see everybody / Only a manager can download a team report** | Your account is not an admin / manager. |
| The page looks old after an update | Open it in a new tab, or reload it. |
