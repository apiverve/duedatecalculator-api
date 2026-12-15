# Due Date Calculator API - Dart/Flutter Client

Due Date Calculator estimates pregnancy due dates using either last menstrual period or conception date, providing comprehensive pregnancy timeline information. Automated estimate; not medical advice.

[![pub package](https://img.shields.io/pub/v/apiverve_duedatecalculator.svg)](https://pub.dev/packages/apiverve_duedatecalculator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_duedatecalculator: ^1.2.8
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_duedatecalculator/apiverve_duedatecalculator.dart';

void main() async {
  final client = DuedatecalculatorClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'last_period': '2026-06-01',
      'cycle_length': 28
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "calculation_method": "last_period",
    "cycle_length": 28,
    "cycle_adjustment_days": 0,
    "last_period_date": "2026-06-01",
    "estimated_conception_date": "2026-06-15",
    "due_date": "2027-03-08",
    "current_progress": {
      "days_pregnant": 191,
      "weeks_pregnant": 27,
      "days_into_week": 2,
      "formatted": "27 weeks, 2 days",
      "trimester": 2,
      "percentage_complete": 68.21,
      "pregnancy_ended": false
    },
    "time_until_due": {
      "days": 89,
      "weeks": 12,
      "days_extra": 5,
      "formatted": "12 weeks, 5 days",
      "is_overdue": false
    },
    "upcoming_milestones": [
      {
        "week": 28,
        "description": "Third trimester begins",
        "date": "2026-12-14",
        "weeks_away": 1
      },
      {
        "week": 32,
        "description": "Baby practices breathing movements",
        "date": "2027-01-11",
        "weeks_away": 5
      },
      {
        "week": 37,
        "description": "Full term begins",
        "date": "2027-02-15",
        "weeks_away": 10
      }
    ],
    "important_dates": {
      "end_first_trimester": "2026-08-31",
      "end_second_trimester": "2026-12-07",
      "full_term_begins": "2027-02-15"
    },
    "disclaimer": "This is an estimate only. Due dates can vary. Consult your healthcare provider for medical advice."
  }
}
```

## API Reference

- **API Home:** [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/duedatecalculator](https://docs.apiverve.com/ref/duedatecalculator?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
