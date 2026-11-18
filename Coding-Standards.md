# Coding Standards

The full text is in [`CLAUDE.md`](https://github.com/itachi1611/ever_moon/blob/main/CLAUDE.md); [`docs/engineering-standards.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/engineering-standards.md) is the index with stable rule IDs for plans and reviews. If they disagree, `CLAUDE.md` wins.

## State and navigation

- **EM-STATE-1:** Cubit (flutter_bloc) only. One Cubit per page, created in `initState`, closed in `dispose`. No GetX, Riverpod or Provider; no full Bloc.
- **EM-STATE-2:** States are sealed and extend Equatable. Never one class with nullable fields. No `setState` for business logic.
- **EM-NAV-1:** GoRouter only. Add the route to the `Routers` enum first, then `router_config.dart`. Navigate with `context.go()` or `context.goNamed()`; never `Navigator.push`.

## Code and widgets

- **EM-CODE-1:** Comments in English. `///` DartDoc for public API. Comment why, not what.
- **EM-CODE-2:** `async`/`await` only, no `.then()`. Avoid the `!` operator; when unavoidable, add a comment saying why the value is non-null.
- **EM-CODE-3:** Every `catch` logs or rethrows. Use `AppLogger`, never bare `print()`.
- **EM-CODE-4:** Functions of at most 20 lines. `fvm dart analyze` must report no issues.
- **EM-UI-1:** Each distinct UI piece is its own widget class. No `_buildX()` helpers. `const` where possible. `ListView.builder` for dynamic lists.
- **EM-UI-2:** No hardcoded colors, paddings, dimensions or user-visible strings. Use the theme, `AppColors`, `AppDimensions` and `S.of(context)`. Vietnamese is the primary locale.
- **EM-GEN-1:** Run build_runner after `@JsonSerializable` edits and `fvm flutter gen-l10n` after ARB edits. There is no `S.current`: code without a `BuildContext` takes an `S` parameter. Never hand-edit generated files.

## Domain

- **EM-DOM-1:** Day and month are required for anniversaries; the death year is optional and never hard-validated.
- **EM-DOM-2:** Month selection and the day-30 fallback follow [Anniversary Rules](Anniversary-Rules).
- **EM-DOM-3:** Vietnamese rules with UTC+7. Never a Chinese-calendar library.
- **EM-DOM-4:** Engine tests compare against the oracle fixtures. Never expected solar dates from memory or from the code under test.
- **EM-DOM-5:** No `year % 19` leap shortcut in code.
- **EM-ARCH-1:** Offline first. Stable ids on every entity.

## Process

- **EM-PROC-1:** Documents go in `docs/`, in English.
- **EM-PROC-2:** Toolchain through fvm only.
- **EM-PROC-3:** [Conventional Commits](https://www.conventionalcommits.org) and short branches. Nothing is committed, pushed or published without explicit authorization.

## Commit messages

The release notes are generated from commit messages, so the type matters: `feat` is a minor bump, `fix` a patch, `!` or a `BREAKING CHANGE` footer a major one. Other types (`docs`, `build`, `ci`, `test`, `chore`) appear under "Other changes". See [Release Process](Release-Process).

```
fix(android): keep the notification icon so release builds start
feat(calendar): add the week view
```

## Comment style

```dart
/// Returns the solar date of [lunarDay] in [lunarMonth] of [year], or null.
///
/// Null rather than an exception, so the caller never shows a guessed date.
DateTime? toSolar(...)
```

Use `// TITLE` for plain section headers, never bordered `// ---` banners.
