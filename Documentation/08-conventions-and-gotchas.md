# 8. Conventions, Gotchas, and Doc/Code Discrepancies

## Conventions

- **Views**: `FeatureNameView.swift` holds only `body`. Subviews are nested types in `FeatureNameView+Extensions.swift` under `// MARK:` sections. No standalone files for screen-local subviews.
- **State ownership**: view model state is `@Observable`. Coordinators use `@ObservationIgnored lazy var` for services and view models so lazy init doesn't trigger observation.
- **Services**: protocol plus `Impl`, with a mock in the tests. Feature-specific services go in the feature's `Services/`. Only genuinely shared ones go in `Common/Services`.
- **Optional strings**: model fields are `String?`. Use `Binding<String?>.unwrapped(with:)` for `TextField`, so empty text maps to `nil`, and `String?.nilIfEmpty` for display.
- **Shared UI**: `ScreenContainer` (standard wrapper, optional bottom-trailing overlay, optional `scrollTrigger`), `HeaderView`, `JobApplicationList`, `UICalendarView+Representable`.
- **Errors**: services throw. View models map to `AlertConfig` and present via the coordinator. `JobTrackerError.generalError` is the fallback. Prefer a specific error type when the message differs.
- **Accessibility**: match Home's VoiceOver support in new Home UI.
- **No localization**: UI strings are hardcoded English.
- **Haptics**: `.sensoryFeedback` is used on key interactions (favorite, delete confirmation).

## Do / Don't

| Do | Don't |
|---|---|
| End every mutating `JobApplicationServiceImpl` method with `reloadAllTimelines()` | Add status/count mutations that skip the widget reload |
| Keep `CSVExporter.escape`'s `= + - @` prefixing | "Simplify" it away (formula injection) |
| Keep the health-check recency bucket | Hand raw day math to the small model |
| Guard RevenueCat with `Purchases.isConfigured` | Touch `Purchases.shared` unguarded |
| Cross isolation with value snapshots | Pass `@Model` objects into actors |
| Re-check widget target membership when moving shared files | Rename or move the four shared files without opening Xcode |
| Use the main-context service for deleting a model being edited | Fold deletion into the `@ModelActor` service |
| Extend the existing exception pattern **only if** you are in that exact view | Copy the "save from the view" or "mutate the model directly" exceptions elsewhere |

## Gotchas

1. **Name shadowing**: `AppCoordinatorView` has private nested `HomeView` and `SettingsView` wrappers, distinct from the feature screens with the same names.
2. **`fatalError` on store creation**: a bad App Group entitlement crashes at launch. In tests and previews use in-memory containers rather than `SharedModelContainer.shared`.
3. **No migration plan**: schema changes rely on automatic lightweight migration. Plan a `VersionedSchema` before a breaking change.
4. **Schema lists only `JobApplication`**: `Interview` is included via the relationship. Previews and tests list both explicitly, which is fine.
5. **Blank-row creation**: "+" and the Siri add intent both insert a row immediately. There is no draft/cancel state, so an abandoned row stays in the list as "Untitled Role at Untitled Company".
6. **Filters are in-memory** over the whole `@Query`. That is fine at current scale, and revisit it if lists grow large.
7. **`HomeRoute` carries model references** (`JobApplication` is a class), so a deleted model referenced in the path would be invalid. Deletion pops to root for this reason.
8. **Widget timeline `.never`**: forgetting a reload is silent. There is no periodic fallback refresh.
9. **Health-check availability is cached** (`isHealthCheckAvailable`) and refreshed only on app activation.
10. **`countApplications`** loads all rows (enum predicate workaround).

## Doc/code discrepancies found during this analysis

| Item | Detail |
|---|---|
| `docs/` vs `Documentation/` | `docs/` is the public privacy and support site content. Engineering docs live here, in `Documentation/`. |
| Standing TODOs | In code: `NavigationCoordinator.swift`, `AppCoordinatorView.swift`, plus the `fetchCount` TODO in `JobApplicationServiceImpl.countApplications`. |

## Suggested next improvements (observations, not commitments)

- Add tests for `HomeViewModel`, `TipJarServiceImpl` error paths, and the widget `Provider` counting.
- Consider an explicit draft/discard flow for new applications.
- Consider a `VersionedSchema` and migration plan before the next model change.
- De-duplicate the alert modifier shared by the two tab wrappers in `AppCoordinatorView`.
