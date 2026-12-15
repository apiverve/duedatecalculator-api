Due Date Calculator API
============

Due Date Calculator estimates pregnancy due dates using either last menstrual period or conception date, providing comprehensive pregnancy timeline information. Automated estimate; not medical advice.


[![NuGet version](https://img.shields.io/nuget/v/APIVerve.API.DueDateCalculator.svg)](https://www.nuget.org/packages/APIVerve.API.DueDateCalculator)

This is a .NET wrapper for the [Due Date Calculator API](https://apiverve.com/marketplace/duedatecalculator?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Installation

Using the .NET CLI:
```
dotnet add package APIVerve.API.DueDateCalculator
```

Using the Package Manager:
```
nuget install APIVerve.API.DueDateCalculator
```

Using the Package Manager Console:
```
Install-Package APIVerve.API.DueDateCalculator
```

From within Visual Studio:

1. Open the Solution Explorer
2. Right-click on a project within your solution
3. Click on Manage NuGet Packages
4. Click on the Browse tab and search for "APIVerve.API.DueDateCalculator"
5. Click on the APIVerve.API.DueDateCalculator package, select the appropriate version in the right-tab and click Install

---

## Configuration

Before using the Due Date Calculator API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=nuget&utm_medium=referral&utm_content=readme)

---

## Quick Start

Here's a simple example to get you started quickly:

```csharp
using System;
using APIVerve.API.DueDateCalculator;

class Program
{
    static async Task Main(string[] args)
    {
        // Initialize the API client
        var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

        var queryOptions = new DueDateCalculatorQueryOptions {
            Last_period = "2026-06-01",
            Cycle_length = 28
        };

        // Make the API call
        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                // Access response data using the strongly-typed ResponseObj properties
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Exception: {ex.Message}");
        }
    }
}
```

---

## Usage

The Due Date Calculator API documentation is found here: [https://docs.apiverve.com/ref/duedatecalculator](https://docs.apiverve.com/ref/duedatecalculator?utm_source=nuget&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

###### Authentication
Due Date Calculator API uses API Key-based authentication. When you create an instance of the API client, you can pass your API Key as a parameter.

```csharp
// Create an instance of the API client
var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");
```

---

## Usage Examples

### Basic Usage (Async/Await Pattern - Recommended)

The modern async/await pattern provides the best performance and code readability:

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.DueDateCalculator;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

        var queryOptions = new DueDateCalculatorQueryOptions {
            Last_period = "2026-06-01",
            Cycle_length = 28
        };

        var response = await apiClient.ExecuteAsync(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

### Synchronous Usage

If you need to use synchronous code, you can use the `Execute` method:

```csharp
using System;
using APIVerve.API.DueDateCalculator;

public class Example
{
    public static void Main(string[] args)
    {
        var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

        var queryOptions = new DueDateCalculatorQueryOptions {
            Last_period = "2026-06-01",
            Cycle_length = 28
        };

        var response = apiClient.Execute(queryOptions);

        if (response.Error != null)
        {
            Console.WriteLine($"Error: {response.Error}");
        }
        else
        {
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
    }
}
```

---

## Error Handling

The API client provides comprehensive error handling. Here are some examples:

### Handling API Errors

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.DueDateCalculator;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

        var queryOptions = new DueDateCalculatorQueryOptions {
            Last_period = "2026-06-01",
            Cycle_length = 28
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            // Check for API-level errors
            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
                Console.WriteLine($"Status: {response.Status}");
                return;
            }

            // Success - use the data
            Console.WriteLine("Request successful!");
            Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
        }
        catch (ArgumentException ex)
        {
            // Invalid API key or parameters
            Console.WriteLine($"Invalid argument: {ex.Message}");
        }
        catch (System.Net.Http.HttpRequestException ex)
        {
            // Network or HTTP errors
            Console.WriteLine($"Network error: {ex.Message}");
        }
        catch (Exception ex)
        {
            // Other errors
            Console.WriteLine($"Unexpected error: {ex.Message}");
        }
    }
}
```

### Comprehensive Error Handling with Retry Logic

```csharp
using System;
using System.Threading.Tasks;
using APIVerve.API.DueDateCalculator;

public class Example
{
    public static async Task Main(string[] args)
    {
        var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

        // Configure retry behavior (max 3 retries)
        apiClient.SetMaxRetries(3);        // Retry up to 3 times (default: 0, max: 3)
        apiClient.SetRetryDelay(2000);     // Wait 2 seconds between retries

        var queryOptions = new DueDateCalculatorQueryOptions {
            Last_period = "2026-06-01",
            Cycle_length = 28
        };

        try
        {
            var response = await apiClient.ExecuteAsync(queryOptions);

            if (response.Error != null)
            {
                Console.WriteLine($"API Error: {response.Error}");
            }
            else
            {
                Console.WriteLine("Success!");
                Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Failed after retries: {ex.Message}");
        }
    }
}
```

---

## Advanced Features

### Custom Headers

Add custom headers to your requests:

```csharp
var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

// Add custom headers
apiClient.AddCustomHeader("X-Custom-Header", "custom-value");
apiClient.AddCustomHeader("X-Request-ID", Guid.NewGuid().ToString());

var queryOptions = new DueDateCalculatorQueryOptions {
    Last_period = "2026-06-01",
    Cycle_length = 28
};

var response = await apiClient.ExecuteAsync(queryOptions);

// Remove a header
apiClient.RemoveCustomHeader("X-Custom-Header");

// Clear all custom headers
apiClient.ClearCustomHeaders();
```

### Request Logging

Enable logging for debugging:

```csharp
var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]", isDebug: true);

// Or use a custom logger
apiClient.SetLogger(message =>
{
    Console.WriteLine($"[LOG] {DateTime.Now:yyyy-MM-dd HH:mm:ss} - {message}");
});

var queryOptions = new DueDateCalculatorQueryOptions {
    Last_period = "2026-06-01",
    Cycle_length = 28
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Retry Configuration

Customize retry behavior for failed requests:

```csharp
var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]");

// Set retry options
apiClient.SetMaxRetries(3);           // Retry up to 3 times (default: 0, max: 3)
apiClient.SetRetryDelay(1500);        // Wait 1.5 seconds between retries (default: 1000ms)

var queryOptions = new DueDateCalculatorQueryOptions {
    Last_period = "2026-06-01",
    Cycle_length = 28
};

var response = await apiClient.ExecuteAsync(queryOptions);
```

### Dispose Pattern

The API client implements `IDisposable` for proper resource cleanup:

```csharp
var queryOptions = new DueDateCalculatorQueryOptions {
    Last_period = "2026-06-01",
    Cycle_length = 28
};

using (var apiClient = new DueDateCalculatorAPIClient("[YOUR_API_KEY]"))
{
    var response = await apiClient.ExecuteAsync(queryOptions);
    Console.WriteLine(Newtonsoft.Json.JsonConvert.SerializeObject(response, Newtonsoft.Json.Formatting.Indented));
}
// HttpClient is automatically disposed here
```

---

## Example Response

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

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=nuget&utm_medium=referral&utm_content=readme).

---

## Updates
Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=nuget&utm_medium=referral&utm_content=readme) and all legal documents and agreements.

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
