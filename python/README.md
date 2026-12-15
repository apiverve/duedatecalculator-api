Due Date Calculator API
============

Due Date Calculator estimates pregnancy due dates using either last menstrual period or conception date, providing comprehensive pregnancy timeline information. Automated estimate; not medical advice.


[![PyPI version](https://img.shields.io/pypi/v/apiverve-duedatecalculator.svg)](https://pypi.org/project/apiverve-duedatecalculator/)

This is a Python wrapper for the [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Installation

Using `pip`:

```bash
pip install apiverve-duedatecalculator
```

Using `pip3`:

```bash
pip3 install apiverve-duedatecalculator
```

---

## Configuration

Before using the Due Date Calculator API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=pypi&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient

# Initialize the client with your APIVerve API key
api = DuedatecalculatorAPIClient("[YOUR_API_KEY]")

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

try:
    # Make the API call
    result = api.execute(query)

    # Print the result
    print(result)
except Exception as e:
    print(f"Error: {e}")
```

---

## Usage

The Due Date Calculator API documentation is found here: [https://docs.apiverve.com/ref/duedatecalculator](https://docs.apiverve.com/ref/duedatecalculator?utm_source=pypi&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```python
# Import the client module
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient

# Initialize the client with your APIVerve API key
api = DuedatecalculatorAPIClient("[YOUR_API_KEY]")
```

---

## Perform Request

Using the API client, you can perform requests to the API.

###### Define Query

```python
query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}
```

###### Simple Request

```python
# Make a request to the API
result = api.execute(query)

# Print the result
print(result)
```

###### Example Response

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

## Error Handling

The API client provides comprehensive error handling through the `DuedatecalculatorAPIClientError` exception. Here are some examples:

### Basic Error Handling

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient, DuedatecalculatorAPIClientError

api = DuedatecalculatorAPIClient("[YOUR_API_KEY]")

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

try:
    result = api.execute(query)
    print("Success!")
    print(result)
except DuedatecalculatorAPIClientError as e:
    print(f"API Error: {e.message}")
    if e.status_code:
        print(f"Status Code: {e.status_code}")
    if e.response:
        print(f"Response: {e.response}")
```

### Handling Specific Error Types

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient, DuedatecalculatorAPIClientError

api = DuedatecalculatorAPIClient("[YOUR_API_KEY]")

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

try:
    result = api.execute(query)

    # Check for successful response
    if result.get('status') == 'success':
        print("Request successful!")
        print(result.get('data'))
    else:
        print(f"API returned an error: {result.get('error')}")

except DuedatecalculatorAPIClientError as e:
    # Handle API client errors
    if e.status_code == 401:
        print("Unauthorized: Invalid API key")
    elif e.status_code == 429:
        print("Rate limit exceeded")
    elif e.status_code >= 500:
        print("Server error - please try again later")
    else:
        print(f"API error: {e.message}")
except Exception as e:
    # Handle unexpected errors
    print(f"Unexpected error: {str(e)}")
```

### Using Context Manager (Recommended)

The client supports the context manager protocol for automatic resource cleanup:

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient, DuedatecalculatorAPIClientError

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

# Using context manager ensures proper cleanup
with DuedatecalculatorAPIClient("[YOUR_API_KEY]") as api:
    try:
        result = api.execute(query)
        print(result)
    except DuedatecalculatorAPIClientError as e:
        print(f"Error: {e.message}")
# Session is automatically closed here
```

---

## Advanced Features

### Debug Mode

Enable debug logging to see detailed request and response information:

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient

# Enable debug mode
api = DuedatecalculatorAPIClient("[YOUR_API_KEY]", debug=True)

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

# Debug information will be printed to console
result = api.execute(query)
```

### Manual Session Management

If you need to manually manage the session lifecycle:

```python
from apiverve_duedatecalculator.apiClient import DuedatecalculatorAPIClient

api = DuedatecalculatorAPIClient("[YOUR_API_KEY]")

query = {
    "last_period": "2026-06-01",
    "cycle_length": 28
}

try:
    result = api.execute(query)
    print(result)
finally:
    # Manually close the session when done
    api.close()
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=pypi&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=pypi&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
