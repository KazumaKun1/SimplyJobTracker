# 4. Features

Per-feature reference: what exists, where it lives, and the behaviour that isn't obvious from the file names.

## Home (`Features/Home/`)

### Home screen (`Main/`)
- `HomeView` holds `@Query` results plus `@State filter`. It derives `statusCounts`, `filteredApplications`, `lastSevenDaysActivity` (7 `DailyActivity` rows, each showing at most 1 status dot plus an "excess" count), and renders them via `ScreenContainer` (scroll view, optional bottom-trailing overlay).
- Sections: **Overview** (`JobMetricsView`, swipeable status tiles; tapping one toggles `filter.status`), **Activity** (7-day strip; tapping a day toggles `filter.dateContainer.singleDate`), **Application** (list plus search button), and floating buttons for filter and add.
- `FilterTagView` shows removable tags while any filter is active. `NoJobApplicationView(isFiltered:)` handles empty states.
- `HomeViewModel` is thin: `createApplication()`, `filterTapped`, `editApplicationTapped`, `searchApplicationTapped`.

### Details and edit (`ApplicationDetails/`, `EditApplication/`)
- `ApplicationDetailsView` is read-only (`JobDetailsView`), with toolbar actions **Edit**, **AI Health Check** (only when `coordinator.isHealthCheckAvailable`), and the **Favorite** star.
- `EditJobApplicationView` is the form: `StatusSection`, role/company `TextFieldSection`s (focus chaining with `@FocusState` and `EditField`), `OverallExperienceSection`, `RatingSection`, feeling, `CalendarSection` (`UICalendarView` wrapped in `UICalendarView+Representable`), `InterviewSection` (add, delete with confirmation, move up/down), and a destructive delete button. Adding an interview auto-scrolls to the bottom.
- Both screens share `EditJobApplicationViewModel` (a single instance owned by `HomeCoordinator`).

### Filter and search sheets (`Filter/`, `Search/`)
- `FilterView` edits the bound `JobApplicationFilter`: `FavoriteSection`, `StatusSection`, `DateSection` (presets: last 7, 14, 30 days, or custom single date/range; selecting the active preset again clears it).
- `SearchView` takes a snapshot array and calls `onSelect` (= `homeViewModel.editApplicationTapped`), which closes the sheet and pushes details.

### Accessibility
Home has deliberate VoiceOver support: explicit labels, values, hints, and traits; plural-aware strings (`"^[\(count) interview](inflect: true)"`); and `AccessibilityNotification.LayoutChanged().post()` after filter changes. Match this in new Home UI.

## AI health check (`Features/Home/Services/` and `ApplicationDetails/`)

| Piece | Role |
|---|---|
| `ApplicationHealthCheckInput` | Plain snapshot of status, days since applied, interview history (days since each), rating, feeling, notes. Empty strings become `nil`. |
| `ApplicationHealthCheckServiceImpl` (actor, iOS 26+) | Checks `SystemLanguageModel.default.availability`, builds a `LanguageModelSession` with fixed coaching instructions, prompts with the formatted input, and requests `generating: ApplicationHealthAssessment.self`. Throws `.modelUnavailable` or `.generationFailed`. |
| `ApplicationHealthAssessment` (`@Generable`) | `status: ApplicationHealthStatus` (`thriving`, `steady`, `needsAttention`, `stale`), `summary` (at most 20 words), `suggestedNextAction` (at most 15 words) |
| `ApplicationHealthCheckViewModel` | `State`: `idle`, `loading`, `loaded(assessment)`, `failed` |

**Keep the precomputed "Recency signal"** (`recencySignal(for:)`): days since last activity are bucketed (<7 brand new, 7-13 recent, 14-29 aging, 30+ long overdue) into explicit phrases. The small on-device model is unreliable at numeric-threshold reasoning and otherwise labels sparse input "stale". The instructions also deliberately tell the model that `offer` is a decision point rather than a waiting state, and not to restate input fields.

**Availability**: `HomeCoordinator.isHealthCheckAvailable` is computed once at init and refreshed on `scenePhase == .active` (via `AppCoordinatorView`), not on every body evaluation, because reading `SystemLanguageModel.default.availability` can be slow or unstable during model updates. The sheet builder also gates on `#available(iOS 26.0, *)` and returns `EmptyView()` otherwise.

## App Intents / Siri (`Features/Home/Intents/`)

| Intent | Parameters | Behaviour |
|---|---|---|
| `AddJobApplicationIntent` | role, company, status | Creates via `JobApplicationServiceImpl.createJobApplication(_ input:)`; spoken confirmation |
| `CountApplicationIntent` | optional status | Returns an `Int` plus a dialog |
| `LatestApplicationIntent` | none | Fetches the newest by `date`, asks `requestConfirmation`, then reads the summary |
| `ApplicationSummaryIntent` | `JobApplicationEntity` | Speaks `summaryDialog` |

`SimplyJobTrackerShortcuts` (an `AppShortcutsProvider`) registers phrases; `SimplyJobTrackerApp.init` calls `updateAppShortcutParameters()`. `JobApplicationDialogText.roleCompanyFragment` builds "for X at Y" and tolerates empty values. `JobApplicationEntityQuery` supplies `entities(for:)` (predicate on `id`) and `suggestedEntities()` (latest 10).

## Settings (`Features/Settings/`)

- `SettingsView` sections: `DataPrivacyView`, `TippingJar` (with `PackageView`), `DataSection` (export and erase), plus an "N entries found" footer. A Google Drive backup card is a "coming soon" placeholder with **no backend**.
- **CSV** (`Common/Services/CSVExport/`): `CSVExporter.makeCSV` builds a header plus rows (Status, Role, Company, Date `yyyy-MM-dd`, Rating, Feeling, Overall Experience, Favorite Yes/No, Interviews count). `escape` first prefixes fields starting with `=`, `+`, `-`, or `@` with `'` to block spreadsheet **formula injection**, then RFC-4180-quotes fields containing commas, quotes, or newlines. **Preserve this.** `CSVExportItem` is `Transferable` (`FileRepresentation`, `.commaSeparatedText`) so it goes straight into `ShareLink`.
- **Tip jar**: `TipJarServiceImpl` guards every RevenueCat call with `Purchases.isConfigured`. `Constants.revenueCatAPIKey` is `String?` (`nil` when missing or blank). `SimplyJobTrackerApp` skips `Purchases.configure` without a key and the screen degrades to "Tipping Unavailable". **Never touch `Purchases.shared` without that guard.** `Main/Tips.storekit` is a local StoreKit configuration for Simulator testing.

## Favorites

`isFavorite` is fully shipped: toolbar star on details, star on list cards, and `filter.isFavorite` (tag plus filter sheet section).
