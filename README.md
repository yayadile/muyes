# Muyes

Muyes — a tracker for meals, poop, and stomach cramps. Local-first, no account, no cloud.

> What you eat, how you poop, what your gut says.

Muyes is a personal app for logging meals, bowel movements, and cramps, then spotting patterns in your own data. A log takes seconds, and the app flags recurring triggers — for example, cramps that keep following spicy food — or when your eating and bowel patterns start to look irregular.

All data stays local on the device. No account, no backend, no internet.

## Features

- **Log Meal** — time (defaults to now, editable), food name, categories (multi-select), spicy level 0–5, portion Small / Medium / Large, plus optional drink and note. Quick-add ("Eat again") for foods you eat often.
- **Log Poop** — only time is required. Stool form (Bristol 1–7) is recommended but optional; color, urgency, cramps, blood, mucus, duration, and notes live under "Add details".
- **Log Cramps** — a separate log, because cramps often happen without pooping. Time + level Mild / Moderate / Severe, 2 taps.
- **Home / Today** — today's summary (counts + last meal / poop / cramp time), 3 quick buttons, today's insight, and today's timeline.
- **History & Calendar** — all logs with filters, plus a monthly calendar with green / yellow / red dots per day.
- **Insights** — two separate sections: Eating Patterns and Bowel Patterns. Every insight shows its evidence ("Why did this show up?") and confidence Low / Medium / High.
- **Stats** — frequency charts and Bristol distribution.
- **Settings** — export / import CSV / JSON, delete all data, Fasting / Intermittent Fasting mode toggle, optional reminders, and 14 days of sample data for testing.

## Pattern analysis (not an LLM)

No ML model, no LLM, no API key, and no external dataset. All analysis is pure rule-based Dart, computed from the user's own logs:

- **Food → cramps / diarrhea correlation** — looks for FoodLogs in the 2–12 hours before a cramp or diarrhea event, shown only if it appears at least 2 times.
- **Abnormality detection** — recurring diarrhea, blood, black stool, no poop for ≥ 3 days, cramps ≥ 4x a day, Bristol 1–2 for 3+ days.
- **Abnormal eating-pattern detection** — from FoodLogs only: skipped meals, gaps > 10 hours, heavy late-night meals, irregular meal times, repeated large portions, excess caffeine.
- **Weekly summary** — totals, averages, average meal times, and 1 main insight.

The analysis handles missing data: if Bristol is empty, Bristol-based analysis is skipped, not treated as normal. No medical diagnosis — only patterns, likelihoods, and general advice.

## Tech stack

- Flutter (Dart, SDK `^3.13.5`) — Android + iOS
- Drift (`drift` + `drift_flutter`) + SQLite — local database
- Riverpod (`flutter_riverpod`) — state management
- `fl_chart` — charts
- `flutter_svg` — custom SVG icons (Poop / Meals / Muyes)
- `intl`, `uuid`, `path_provider`, `file_selector`, `share_plus` — utilities and export / share
- `flutter_localizations` — localization (id / en)

Dev dependencies: `drift_dev` + `build_runner` (Drift codegen), `flutter_lints`, `flutter_test`.

Fonts: Fredoka (headings) and Nunito (body). UI style: Duolingo-style — chunky, flat + thick outlines, 3D buttons with a bottom shadow.

## Project structure

```
lib/
  main.dart            # entry point, MaterialApp (locale id)
  main_shell.dart      # bottom nav shell
  theme.dart           # orange theme (#FFA63D), Fredoka / Nunito
  providers.dart       # Riverpod providers
  models/              # FoodLog, PoopLog, MulesLog, Insight, TimelineEntry
  data/                # Drift database + DAO, backup_service, demo_seed
  ai/                  # rule-based analysis: analyzer, correlation,
                       # abnormal_detector, eating_pattern_detector,
                       # weekly_summary
  screens/             # home, log_food, log_poop, log_mules, history,
                       # calendar, insights, stats, settings
  widgets/             # bristol_picker, spicy_picker, mules_level_picker,
                       # insight_card, log_timeline, duo_button, time_field
  utils/               # bristol_info, date_utils, stats_calculator
assets/
  icons/               # meal.svg, poop.svg, muyes.svg, logo-muyes.png
  streamline/          # Phosphor icons (Streamline)
  fonts/               # Fredoka, Nunito
test/                  # ai, database, backup, demo_seed, screens, stats, settings
```

## Getting started

```bash
# 1. Install dependencies
flutter pub get

# 2. Generate Drift code (if you change database.dart)
dart run build_runner build --delete-conflicting-outputs

# 3. Run
flutter run

# 4. Test
flutter test
flutter analyze
```

## Privacy

Local-first. Data lives only on the user's device. No account, no server, no analytics, no ads. Export / import only happens when the user asks for it.

## Status

Personal project, v0.1.0+1. Actively developed.
