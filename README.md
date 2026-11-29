<img width="150" height="150" alt="appicon" src="https://github.com/user-attachments/assets/f76c76c4-c19c-48b2-94c1-b411aacdb823" />

# SimplyJobTracker

**A native iOS app for tracking job applications, interviews, and activity over time, without spreadsheets.** Offline-first, no account, and your data stays on your device.

Built with SwiftUI, SwiftData, WidgetKit, App Intents, and Apple's on-device Foundation Models, using Swift 6 strict concurrency.

[Watch the walkthrough](https://youtu.be/XAOWGyN88E0) · [Architecture docs](Documentation/README.md) · [Privacy policy](docs/privacy_policy.md)

## At a glance

| | |
|---|---|
| **Platform** | iOS 18.6+ (AI features on iOS 26+) |
| **Language** | Swift 6, strict concurrency, MainActor-by-default |
| **UI / Data** | SwiftUI, SwiftData (App Group store shared across app, widget, and Siri) |
| **Architecture** | Coordinators + `@Observable` view models + protocol-based services |
| **Extensions** | Home-screen widget (small/medium/large), Siri and Shortcuts via App Intents |
| **Testing** | Swift Testing unit tests with mocks and in-memory SwiftData, XCTest UI test |
| **CI** | Xcode Cloud |
| **Dependencies** | One: RevenueCat (optional tip jar) |

## Features

- **Overview dashboard**: swipeable status tiles (Applied, Interviewing, Offer, Rejected, Ghosted) with live counts. Tap a tile to filter.
- **Last 7 days activity**: a per-day status strip. Tap a day to filter the list to that date.
- **Application tracking**: role, company, status, 1-5 rating, notes, how it felt, date applied, and any number of ordered interviews (title, date, description).
- **Favorites, filtering, and search**: filter by favorite, status, and single date or range, shown as removable tags, plus live search over role and company.
- **AI health check (iOS 26+)**: an on-device summary of an application's state and a suggested next action, generated locally with Apple's Foundation Models. No data leaves the device.
- **Siri and Shortcuts**: add an application, count by status, hear your latest one, or get a summary, by voice.
- **Home-screen widget**: application counts by status, kept in sync with the app.
- **CSV export**: share all applications through the system share sheet, with formula-injection-safe escaping.
- **Tip jar**: optional tips via RevenueCat. The app works fully without a key.
- **Accessibility**: VoiceOver labels, values, hints, and traits, plural-aware strings, and haptics on key interactions.

## Engineering highlights

- **One store, three entry points.** The SwiftData store lives in an App Group container, so the app, the widget, and App Intents read and write the same data. Creating, deleting, and changing the status of an application reloads the widget timelines, since those are the changes that affect its counts. Edits the widget doesn't display (interviews, favorites, notes) skip the reload.
- **Coordinator architecture without a DI framework.** Coordinators own navigation, sheets, and a queued alert system. View models hold weak coordinator references and never touch SwiftData directly.
- **Deliberate concurrency design.** Swift 6 with MainActor default isolation, a `@ModelActor` for background writes, a separate main-context service where a background delete caused stale UI, and value-type snapshots at every isolation boundary.
- **Graceful degradation.** Missing RevenueCat key, unavailable on-device model, or an older OS each disable their feature cleanly instead of crashing.
- **On-device AI done carefully.** The health check precomputes a recency bucket rather than trusting a small model with date math.
- **Security-minded export.** CSV fields beginning with `=`, `+`, `-`, or `@` are neutralized against spreadsheet formula injection.
- **Tested seams.** Services sit behind protocols with hand-written mocks, and SwiftData tests run on in-memory containers.

## Architecture

```
SwiftUI views ──@Query (read)──────────────▶ SwiftData (App Group store)
     │                                             ▲        ▲        ▲
     └─ action ▶ ViewModel ▶ Service ── save ──────┘        │        │
                     │            └─ reload ▶ Widget ───────┘        │
                     └─ error/nav ▶ Coordinator          Siri / App Intents
```

Reads are reactive (`@Query`) and writes are explicit (service, save, widget reload). The full write-up is in [`Documentation/`](Documentation/README.md):

| Doc | Topic |
|---|---|
| [Architecture](Documentation/01-architecture.md) | Targets, layers, coordinators, folder layout |
| [Data flow](Documentation/02-data-flow.md) | Traces for every user action, intent, and widget refresh |
| [Data model and persistence](Documentation/03-data-model-and-persistence.md) | Models, shared store, contexts and services |
| [Features](Documentation/04-features.md) | Per-feature reference |
| [Widget and App Group](Documentation/05-widget-and-app-group.md) | Extension structure and shared files |
| [Concurrency](Documentation/06-concurrency-and-isolation.md) | Isolation rules and patterns |
| [Build, test, CI](Documentation/07-build-test-ci.md) | Commands, secrets, test layout |
| [Conventions and gotchas](Documentation/08-conventions-and-gotchas.md) | House style and known traps |

## Getting started

Requires Xcode 26.3+.

```bash
git clone https://github.com/KazumaKun1/SimplyJobTracker.git
cd SimplyJobTracker
open SimplyJobTracker.xcodeproj
```

Build and run the `SimplyJobTracker` scheme on a simulator or device. Swift packages resolve automatically.

**Tip jar (optional).** The app builds and runs without a RevenueCat key. The tip jar then shows "Tipping Unavailable". To enable it, create the gitignored `SimplyJobTracker/Common/Resources/Secrets.xcconfig` containing:

```
REVENUECAT_API_KEY = your_key
```

> **Upgrading from an older clone?** `Config.xcconfig` used to hold the key and was gitignored. It is now a committed template, so pulling will overwrite your local copy. Before pulling, run `mv SimplyJobTracker/Common/Resources/Config.xcconfig SimplyJobTracker/Common/Resources/Secrets.xcconfig` to keep your key.

**Command line**

```bash
xcodebuild -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'generic/platform=iOS Simulator' build
xcodebuild test -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker -destination 'platform=iOS Simulator,OS=18.6,name=iPhone 16'
```

The test destination must be an installed simulator. Run `xcodebuild -showdestinations -project SimplyJobTracker.xcodeproj -scheme SimplyJobTracker` and substitute any listed iOS Simulator for `-destination`, or install the iOS 18.6 runtime from Xcode > Settings > Components.

## Project status

Actively developed. The unit test suite covers enums, extensions, models, services, and view models, with a starting UI test. Coverage is real but not exhaustive. A Google Drive backup option is planned and not yet implemented.

## License

MIT, see [LICENSE](LICENSE).

## Full Flow
<p align="center">
  <a href="https://youtu.be/XAOWGyN88E0">
    <img src="https://img.youtube.com/vi/XAOWGyN88E0/maxresdefault.jpg" width="560" alt="Watch the walkthrough" />
  </a>
  <br />
  <sub><a href="https://youtu.be/XAOWGyN88E0">▶ Watch the full walkthrough on YouTube</a></sub>
</p>

## Screenshots (IPhone Duo)
<img width="320" height="440" alt="Screenshot 2026-10-08 at 8 33 47 PM" src="https://github.com/user-attachments/assets/201be1f1-ea33-4e1a-9958-36697e3bea5d" />
<img width="320" height="440" alt="Screenshot 2026-10-08 at 8 34 07 PM" src="https://github.com/user-attachments/assets/8f7afab1-5994-4ed4-8337-07f22570c2d2" />
<img width="470" height="335" alt="Screenshot 2026-10-08 at 8 34 30 PM" src="https://github.com/user-attachments/assets/8b50d223-4eda-40a2-b7fd-5ec673298e4a" />
<img width="330" height="460" alt="Screenshot 2026-10-08 at 8 34 41 PM" src="https://github.com/user-attachments/assets/5cc775d5-f819-4b4c-ad0e-cca4f19b102d" />


## Screenshots (App)
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 20 32 PM" src="https://github.com/user-attachments/assets/df5a8940-9553-4612-94dd-df8ebb666ce7" />
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 20 09 PM" src="https://github.com/user-attachments/assets/9e00d344-419d-46a1-9dc1-c86e6a1f761c" />
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 20 22 PM" src="https://github.com/user-attachments/assets/01ca05b0-b0c8-451c-a178-e98e22b735a4" />
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 20 46 PM" src="https://github.com/user-attachments/assets/9e2ab90e-5519-41df-81b7-456f2e397392" />
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 20 54 PM" src="https://github.com/user-attachments/assets/89679821-892d-404e-a8aa-c13f3c81f581" />
<img width="250" height="544" alt="Screenshot iPhone 17e 10-08-2026 at 8 21 00 PM" src="https://github.com/user-attachments/assets/c287377d-110b-49cb-8b28-c9ece3d5c19f" />


## Screenshots (Widget)
<img width="86" height="82" alt="Screenshot 2026-09-16 at 10 50 43 PM" src="https://github.com/user-attachments/assets/2edcce90-9a28-40a2-9d66-2c6bd90dcd75" />
<img width="162" height="78" alt="Screenshot 2026-09-16 at 10 50 31 PM" src="https://github.com/user-attachments/assets/2f2829b9-f4d9-4519-a029-c57521f794c3" />
<img width="156" height="169" alt="Screenshot 2026-09-16 at 10 50 13 PM" src="https://github.com/user-attachments/assets/c1ef55e1-88f8-44b6-b530-478082eee676" />
