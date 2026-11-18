# Architecture

Evermoon was cloned from the author's Flutter base template and trimmed (see [plan 0002](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0002-template-cleanup.md)). The full rules are in [`CLAUDE.md`](https://github.com/itachi1611/ever_moon/blob/main/CLAUDE.md); this page is the map.

## Layout

```
lib/
  main.dart, main_dev.dart, main_prod.dart   entry points; the flavor files delegate to main.dart
  app/            AppPage (MultiBlocProvider + MaterialApp.router), AppCubit (theme, locale)
  common/         colors, themes, dimensions, text styles, constants, environment
  routing/        Routers enum, router_config.dart, GoRouter instance, observer
  pages/          one folder per screen: <page>_page.dart + _cubit.dart + _state.dart
  models/         entities: anniversary, anniversary date
  repositories/   anniversary_repository (Drift, soft delete, UUID ids)
  services/       lunar/, reminders/, notifications, permissions, network
  storage/        app_storage, app_preference, database/app_database.dart (Drift)
  firebase/       generated firebase_options for dev and prod
  l10n/           ARB files (intl_vi.arb primary, intl_en.arb template)
packages/
  lunar_calendar/ the lunar engine, pure Dart
  setting_ui_builder/
tools/lunar_oracle/   Python oracle for the engine tests
fastlane/, scripts/   build and release tooling
```

## Layers

1. **Pages** (Cubit + widgets) read from repositories and services.
2. **Repositories** (`lib/repositories/`) are the only way features reach the database.
3. **Services** wrap the outside world: the lunar engine (`lib/services/lunar/`), local notifications and reminder planning (`lib/services/reminders/`), permissions.
4. **Storage** is Drift (SQLite) for records and `shared_preferences` / `get_storage` for settings. See [Data Storage](Data-Storage).

## Startup

`main_<flavor>.dart` calls `main()` inside `runZonedGuarded`:

1. initialize bindings, set the error widget, lock portrait (skipped on Android TV);
2. read the flavor from the package name suffix and load `assets/env/.env.<flavor>`;
3. attach to the native Firebase instance (no options passed) and register the background FCM handler;
4. initialize local notifications, storage and preferences, network monitoring, Crashlytics;
5. start the reminder sync, then `runApp(AppPage)`.

Anything that throws before `runApp` leaves a blank screen and goes only to Crashlytics. This caused the 1.0.2 release bug; see [Troubleshooting](Troubleshooting).

## State management

Cubit only (flutter_bloc). Each page creates its Cubit in `initState` and closes it in `dispose`. States are sealed and extend Equatable. The only global state is `AppCubit` (theme and locale), provided at `AppPage`. Services and repositories are singletons reached through top-level getters.

## Navigation

GoRouter only. Add a route to the `Routers` enum first, then wire it in `router_config.dart`. Navigate with `context.go()` or `context.goNamed()`.

```
/             SplashPage  ->  /onboarding (first run) or /home
/home ...     ShellPage (StatefulShellRoute, drawer)
                branch 0: AnniversaryListPage   (+ new, edit/:id)
                branch 1: CalendarPage          (+ new, edit/:id)
                branch 2: SettingPage           (+ terms, privacy)
standalone:   onboarding, notFound
```

## Flavors

Two flavors, `dev` and `prod`, each with its own entry file. The flavor is detected at runtime from the package name suffix.

| Flavor | Android id | Firebase project |
|---|---|---|
| dev | `com.fox.evermoon.dev` | `evermoon-dev` |
| prod | `com.fox.evermoon` | `evermoon-2cc28` |

## Theming and localization

Colors, dimensions, text styles and shadows come from `lib/common/` and the theme, never hardcoded in widgets. The palette is Fox's Material Theme Builder export (primary `#5354AD`), with Lora for display and title text and Be Vietnam Pro for body text, both bundled in `assets/fonts`. User-visible strings come from ARB files through `S.of(context)`; `intl_vi.arb` and `intl_en.arb` must have the same keys.

## Design

Design snapshots (drawer navigation, intro, calendar, light and dark) are kept in [`docs/design/`](https://github.com/itachi1611/ever_moon/tree/main/docs/design). The live versions are private claude.ai artifacts.
