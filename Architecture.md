# 🧩 Architecture

For developers and maintainers.

## Tech

| Part | Technology |
|---|---|
| App | Kotlin, AppCompat, Material Components |
| Camera | CameraX |
| Location | Google Play Services (fused location) via `LiveLocation.kt` |
| Background | WorkManager (reminders, about every 30 minutes) |
| Backend | Google Apps Script web app (`Code.gs`) |
| Data | Google Sheets; Google Drive for selfies, leave pictures and the published APK |
| Build | GitHub Actions → signed release APK |

## Request flow

```
App ──POST {action, token, …}──▶ [Cloudflare Worker, optional: adds ?k=KEY]
                                     │
                                     ▼
                                  doPost router (Code.gs)
                                     ├─ appKeyOk: the key, when APP_KEY is set
                                     ├─ authToken: signed token, lockout, mustChange gate
                                     ├─ role check (Role column = admin)
                                     ├─ requireElev: password or 15-minute proof for six risky admin actions
                                     └─ action handler → Sheet / Drive
        ◀──────── JSON {ok, …} ────┘
```

- **Auth:** salted PBKDF2 hashes (150,000 rounds, unpredictable salt) in the Users sheet; the app keeps only a signed token, encrypted with the Android Keystore.
- **Elevated admin session:** the six risky admin actions (menu access, active/inactive, notice for everyone, remove a notice, edit a profile, change a photo) need the admin's own password. A correct password returns `elev`, a stateless proof signed with its own label, valid 15 minutes, bound to that admin and their sign-in generation. The app keeps it in memory only (`AdminElev.kt`).
- **A `mustChange` account** may call only `changePassword` or `logout`.
- **All rules are enforced on the server**; the app only mirrors them for convenience.
- **Speed:** screens open instantly from a saved copy of the last response, then refresh.

## Sheets

| Tab | Columns / purpose |
|---|---|
| Users | Username, Password(hash), Name, Manager, TokenEpoch, Role, MustChange, AppVersion, AppCode, LastSeen |
| Attendance | One row per check-in (server time, GPS, address, selfie id, face result; a driver's rows also **Meter** = car meter picture id and **MeterKm** = the km the phone read; and, once the driver sends the day end, **DayEndTime**, **DayEndMeter**, **DayEndKm** in columns M–O) |
| Leaves | Requests, status, application picture id |
| NightHold | One row per night per person |
| Track | Movement tracking: one row per person per day (Date, Username, Name, Count, LastTime, LastLat, LastLng, Points). *Points* is one text cell `hh:mm:ss,lat,lng,accuracy` pieces joined by a vertical bar. Created by the first point, rows older than 90 days are deleted |
| Notices · Holidays · Profiles | Admin notices, custom holidays, profile data |
| ManualEntry | Id, Kind, Date, Scope, Target, Time, CreatedBy, CreatedOn, Active |

Night-hold hours and other settings live in the script's **Script Properties** (see [[Configuration]]).

## Project layout

```
.github/workflows/
  build.yml            Builds, numbers, signs and publishes the APK
  apply-update.yml     Unpacks an uploaded update.zip into the project
Code.gs                Apps Script backend (pasted into Apps Script, not part of the zip)
app/
  build.gradle
  src/main/
    AndroidManifest.xml
    assets/bd_locations.txt          64 districts → thanas
    java/com/example/attendance/
      Api.kt                Server URL (the Cloudflare Worker address), session, API helper
      AdminElev.kt          Password prompt and 15-minute proof for the six risky admin actions
      Security.kt           Encrypted storage, wipe-on-logout, fake-GPS check
      Cache.kt              Saved-response cache for instant screens
      Admin.kt / AdminActivity.kt   Admin Panel (6 tabs)
      LiveLocation.kt       Reliable live GPS fix
      Reminders.kt          Notification-bar reminders (WorkManager)
      MainActivity.kt       Home
      AttendanceActivity.kt Selfie + location check-in (drivers: + car meter picture, and the Day End picture at the end of the day)
      Tracking.kt           Movement tracking: sync, the foreground service with its notification, the points waiting to be sent
      TrackActivity.kt      One person's movement on one day (points, km, route on the map)
      MeterCheck.kt         Reads the km number from a driver's car meter picture (ML Kit, on the phone)
      LeaveActivity.kt      Leave + balances
      NightHoldActivity.kt  Night hold
      CalendarActivity.kt   Calendar
      TeamActivity.kt       Manager team view + approvals
      ProfileActivity.kt    My Profile
      AppUpdate.kt          In-app update: download, verify, install
      ChangePasswordDialog.kt, NoticesActivity.kt, NoticeAlerts.kt, Photos.kt, Ui.kt, …
    res/                    Layouts, colours, themes, drawables, xml/file_paths.xml
```

## Conventions

- Never overwrite `Api.kt`'s script URL when applying an update zip.
- Never commit the signing key or any password.
- Test `Code.gs` changes with a fake-Sheet harness before pasting them live.

Related: [[Setup Guide]] · [[Security]]
