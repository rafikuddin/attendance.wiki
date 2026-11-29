# ⚙️ Configuration

Most settings are constants at the top of **`Code.gs`**. Some are changed from the **Admin Panel**.

> [!IMPORTANT]
> After **any** change to `Code.gs`: **Deploy → Manage deployments → ✏️ → Version: New version → Deploy.** Saving alone is not enough.

## Working time

| Setting | Constant | Default |
|---|---|---|
| Timezone | `TZ` | `Asia/Dhaka` |
| Late cutoff | `LATE_HOUR`, `LATE_GRACE_MINUTES` | `9` and `10` (late from 9:10 AM) |
| SKU pop-up hours (the submit time) | **Admin Panel → SKU → Submit time** in the app, or **Manage SKUs → Submit time** on the website; kept in the Script Properties `SKU_OPEN_HOUR` and `SKU_CLOSE_HOUR` (the app learns them from the server) | `13` and `14` (1 PM to 2 PM) |
| Absent cutoff | `ABSENT_AFTER_HOUR` | `18` (6:00 PM) |
| Pay period | `PERIOD_START_DAY` / `PERIOD_END_DAY` | 26 → 25 |
| Weekly off | `isFridayDate` | Friday |
| Allowed check-in area | `GEO_CHECK`, `GEO_BOX` | Bangladesh + margin |

> The late/absent hours and pay period are **also used by the app screens** (Home and Calendar). Keep them in sync if you change them.

> **Drivers have no cut-off times.** `LATE_HOUR` / `LATE_GRACE_MINUTES` (late) and `ABSENT_AFTER_HOUR` (absent) do not apply to a person with the **Driver** right or `driver` in the Role cell: such a person is never *Late*, is *Pending* (not *Absent*) all day, and can submit attendance and the day end at any hour. A day that is over with no attendance still counts as Absent. The reminder window (8:30 AM → `ABSENT_AFTER_HOUR`) is only a notification window, not a cut-off for submitting.

## Leave

| Setting | Constant | Default |
|---|---|---|
| Yearly quotas | `QUOTA` | Casual 10, Sick 14, Earn 17, Paternity 3 |
| Shortest reason | `MIN_REASON_LENGTH` | 3 characters |

## Night hold

| Setting | Where | Default |
|---|---|---|
| **Night-hold hours** | **Admin Panel → 📝 Entry** | 9 PM → 6 AM |
| Starting values | `NIGHT_OPEN_HOUR`, `NIGHT_CLOSE_HOUR` | `21` and `6` |
| Districts & thanas | `app/src/main/assets/bd_locations.txt` | 64 districts |

## Sign-in and passwords

| Setting | Constant | Default |
|---|---|---|
| Short sign-in (box unticked) | `SHORT_SESSION_HOURS` | 12 hours |
| Token lifetime | `TOKEN_DAYS` | 30 days |
| Minimum password length | `MIN_PASSWORD_LENGTH` | 8 |
| Wrong-password limit | `MAX_FAILED_LOGINS` | 5 |
| Lockout | `LOCKOUT_MINUTES` | 15 |

## Profiles

| Setting | Constant | Default |
|---|---|---|
| Laptop field for managers only (`false` = everyone) | `LAPTOP_FOR_MANAGERS_ONLY` | `true` |
| Emergency-contact relations ("Other" is added by the app) | `RELATIONS` | Wife, Son, Brother, Mother, Father, Daughter |

## Reminders and notices

| Setting | Constant | Default |
|---|---|---|
| Reminders on/off for everyone | `REMINDERS_ON` | on |
| First reminder time | `REMIND_FROM_HOUR`, `REMIND_FROM_MINUTE` | 8:30 AM (stops at `ABSENT_AFTER_HOUR`) |
| Notice length of stay | `NOTICE_DEFAULT_DAYS`, `NOTICE_MAX_DAYS` | 7 days, 90 days |
| E-mail reports: people per request / most people in one go | `EMAIL_BATCH`, `EMAIL_MAX_RECIPIENTS` | 10, 300 |
| SMS: starting monthly limit (change it in **Admin Panel → 📱 SMS**) | `SMS_DEFAULT_MONTHLY_LIMIT` | 200 |
| SMS: longest message / most people per send | `SMS_MAX_LENGTH`, `SMS_MAX_RECIPIENTS` | 300 characters, 200 people |

## App updates and reports

| Setting | Constant | Default |
|---|---|---|
| Biggest in-app update | `UPDATE_MAX_BYTES` | 40 MB |
| Longest Excel report | `REPORT_MAX_DAYS` | 366 days |
| Biggest Excel report | `REPORT_MAX_CELLS` | 40,000 person-days |

## Server URL

| Setting | Where |
|---|---|
| Script URL | `Api.kt` → `Config.SCRIPT_URL` (the Cloudflare Worker address, or the Apps Script `/exec` address if you do not use the worker, see [[Cloudflare Front Door]]) |
| Sheet ID | Script Property `SHEET_ID` (preferred), or `Code.gs` → `SHEET_ID` |

## Script Properties (Apps Script → Project Settings)

Never put these values in the app, GitHub, the README or this wiki.

| Property | Purpose |
|---|---|
| `SHEET_ID` | The Sheet's ID, kept out of the code. After setting it, blank the constant at the top of `Code.gs` |
| `MAKE_ADMIN_USER` | The Employee ID that `makeAdmin()` turns into an admin. Needed once |
| `APP_KEY` | The secret key shared with the Cloudflare Worker. When set, the script refuses any request without it. Set it **last** |
| `WEB_LOGIN` | Set to `off` to stop sign-in on the website at once (open website sign-ins stop too). The phones are not affected. Delete it to switch the website back on. See [[Website Dashboard]] |
| `WEB_ADMIN` | Set to `off` to switch off only the Admin menu on the website (the server refuses admin actions from the website at once). Reports on the website and the app are not affected. Delete it to bring the menu back. See [[Website Dashboard]] |
| `RELEASE_CERT_SHA256` | The SHA-256 fingerprint of your release signing certificate. When set, publishing an APK signed with another key is refused. The Executions log shows the fingerprint of the first APK you publish |
| `TOKEN_SECRET` | Created by the script itself. Never change it by hand |
| `NIGHT_OPEN`, `NIGHT_CLOSE`, `LEAVE_QUOTA`, `MENU_LAYOUT`, `APP_UPDATE` | Written by the Admin Panel. Do not edit by hand |

## Security constants (`Code.gs`)

| Setting | Constant | Default |
|---|---|---|
| Password hashing rounds | `PBKDF2_ITERATIONS` | 150,000 |
| Admin password proof lifetime | `ELEV_MINUTES` | 15 minutes |
| Website sign-in length (reports only, never renewed) | `WEB_SESSION_HOURS` | 6 hours |
| Reset codes for the whole app per hour | `RESET_MAX_REQUESTS_ALL_PER_HOUR` | 20 |
| Lock-out e-mails per hour | `LOCKOUT_MAILS_PER_HOUR` | 10 |

Related: [[Setup Guide]] · [[Admin Guide]]

## Live check
Script Property **`LIVE_CHECK`**: `off` switches the blink / turn / smile check off for everybody. Leave it empty or `on` for the normal check. Admins normally use the button in Admin Panel → Entry instead of editing the property.

Script Property **`FACE_THRESHOLD`**: a number from 20 to 90 (percent). A selfie that scores lower than this against the person's reference is flagged *Mismatch*. The default is 50. Higher = stricter (more flags on honest people), lower = looser. Read the scores in the Attendance sheet's **Face** column for a few weeks, then set it. The face check itself only works when the model file `face_model.tflite` is in the app.

## Car meter check (drivers)
Script Property **`METER_CHECK`**: set to `off` to stop the phones from looking for a km number in a driver's car meter picture (the picture itself is still required). Leave it empty (or delete it) for the normal check. A person is a driver when the Users sheet **Role** cell (column F) says `driver`, or when an admin ticked **Driver** in Menu access. Admins normally use the button in Admin Panel → Entry → 🚗 Car meter check. Phones pick the change up the next time they open Attendance. The Attendance sheet gets two new columns the first time a driver submits: **K = Meter** (the Drive file id of the picture) and **L = MeterKm** (the km the phone read, empty when it could not). The first **Day End** adds three more: **M = DayEndTime** (server time), **N = DayEndMeter** (the Drive file id of the second picture) and **O = DayEndKm** (the km read from it, empty when none). They are written into the driver's own row for that day, as plain text. The km driven is **not stored**: it is `O − L`, worked out each time it is shown, so a km you correct by hand in the sheet is picked up by itself. A day end exists only if column M of the row has a time. The day end has no cut-off time: it goes into today's row, or into **yesterday's** row while the driver has no attendance for today yet (work that ran past midnight; the time is then saved as e.g. `12:35:00 AM (next day)`).

## Movement tracking
Constants at the top of the MOVEMENT TRACKING section of `Code.gs` (change, then deploy a new version):

| Constant | Default | Meaning |
|---|---|---|
| `TRACK_EVERY_MINUTES` | `10` | How often a tracked phone sends a point. Phones are told in every answer; a running service takes a new value the next time it starts |
| `TRACK_MAX_POINTS_PER_DAY` | `200` | Most points kept for one person and day (10 minutes from 9 AM to 6 PM is about 55) |
| `TRACK_MAX_POINTS_PER_UPLOAD` | `40` | Most points one request may carry |
| `TRACK_KEEP_DAYS` | `90` | Rows older than this are deleted when the first row of a new day is made |
| `TRACK_DRIVER_UNTIL_HOUR` | `6` | A driver whose Day End is still open after midnight is tracked until this hour of the next day |

The stop time of everybody else is `ABSENT_AFTER_HOUR` (6 PM, see *Working time*). Who is tracked: the **Track movement** right in *Admin Panel → Users → Menu access* (stored as `+track` in the Users sheet, column K). Data: the **Track** sheet (created by the first point): *Date, Username, Name, Count, LastTime, LastLat, LastLng, Points*. **One row per person per day**; the *Points* cell holds `hh:mm:ss,lat,lng,accuracy` pieces joined by `|` (a driver's points after midnight start with `+`). Do not edit the cells by hand; delete a whole row if you must.

## Leave picture check
Script Property **`LEAVE_ATTACHMENT_CHECK`**: set to `off` to stop the phones from checking that the leave-application picture is really a leave application (the Apply button then shows as soon as a picture is attached). Leave it empty (or delete it) for the normal check. Phones pick the change up the next time the Leave screen loads.
