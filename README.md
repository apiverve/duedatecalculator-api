# [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

Due Date Calculator estimates pregnancy due dates using either last menstrual period or conception date, providing comprehensive pregnancy timeline information. Automated estimate; not medical advice.

The Due Date Calculator API provides a simple, reliable way to integrate due date calculator functionality into your applications. Built for developers who need production-ready due date calculator capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/duedatecalculator?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/duedatecalculator?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/duedatecalculator)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.DueDateCalculator)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-duedatecalculator/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_duedatecalculator)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/duedatecalculator)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_duedatecalculator)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callDueDateCalculatorAPI() {
    try {
        const params = new URLSearchParams({
            last_period: '2026-06-01',
            cycle_length: 28
        });

        const response = await fetch(`https://api.apiverve.com/v1/duedatecalculator?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callDueDateCalculatorAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/duedatecalculator?last_period=2026-06-01&cycle_length=28" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/duedatecalculator
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/duedatecalculator) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.DueDateCalculator
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.DueDateCalculator) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-duedatecalculator
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-duedatecalculator/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_duedatecalculator
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_duedatecalculator) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/duedatecalculator
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/duedatecalculator) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_duedatecalculator
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_duedatecalculator) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:duedatecalculator-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/duedatecalculator-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/duedatecalculator](https://docs.apiverve.com/ref/duedatecalculator)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The Due Date Calculator API is commonly used for:

- **Web Applications** - Add due date calculator features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with due date calculator capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the Due Date Calculator API:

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

---

## Support & Community

- 🏠 **API Home**: [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
