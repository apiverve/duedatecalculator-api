# Due Date Calculator API - Ruby Gem

Due Date Calculator estimates pregnancy due dates using either last menstrual period or conception date, providing comprehensive pregnancy timeline information. Automated estimate; not medical advice.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_duedatecalculator'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_duedatecalculator
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_duedatecalculator'

# Initialize the client
client = APIVerve::Duedatecalculator::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({
  last_period: "2026-06-01",
  cycle_length: 28
})

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ last_period: "2026-06-01", cycle_length: 28 })
  puts response["data"]
rescue APIVerve::Duedatecalculator::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Duedatecalculator::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Duedatecalculator::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
```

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

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/duedatecalculator?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/duedatecalculator?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/duedatecalculator?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
