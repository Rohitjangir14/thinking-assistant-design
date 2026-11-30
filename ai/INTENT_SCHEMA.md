# Intent Schema

## Common Fields
- `intent`: (string) The type of intent (required)
- `title`: (string) Brief description (required)
- `category`: (string) Classification (optional)
- `confidence`: (float) 0.0-1.0 confidence score (required)
- `reasoning`: (string) Brief explanation of the classification (required)

## 1. schedule
**Description**: Time-bound event with specific start/end times
**Required Fields**:
- `start_time`: ISO 8601 datetime
- `duration_minutes`: integer
**Example**:
```json
{
  "intent": "schedule",
  "title": "Team Meeting",
  "start_time": "2025-12-21T14:30:00+05:30",
  "duration_minutes": 60,
  "category": "work",
  "confidence": 0.92,
  "reasoning": "User mentioned a meeting tomorrow at 2:30 PM with a clear duration"
}
```

## 2. task
**Description**: Action item to be completed
**Required Fields**:
- `due_date`: ISO 8601 date (or null if not specified)
**Optional Fields**:
- `priority`: string (low/medium/high)

## 3. habit
**Description**: Recurring action pattern
**Required Fields**:
- `frequency`: string (daily/weekly/monthly)
- `time_of_day`: string (morning/afternoon/evening/any)
**Validation**: Must include at least frequency or time_of_day

## 4. note
**Description**: Information to be recorded without action
**Required Fields**: None
**Note**: Used when no actionable intent is detected

## 5. reflection
**Description**: User's self-observation or analysis
**Required Fields**:
- `type`: string (success/challenge/insight)
**Example**:
```json
{
  "intent": "reflection",
  "title": "Productivity was high today",
  "type": "success",
  "confidence": 0.88,
  "reasoning": "User is reflecting on their productivity level"
}
```

## 6. ambiguous
**Description**: Input cannot be clearly classified
**Required Fields**: None
**Usage**: When confidence is below 0.7 or input is contradictory
**Example**:
```json
{
  "intent": "ambiguous",
  "reasoning": "Input contains multiple possible intents without clear priority"
}
```

## Field Definitions
- `confidence`: 0.0-1.0 indicating certainty of classification
- `reasoning`: Brief (1-2 sentence) explanation of classification
- `time_of_day`: Must be one of: morning/afternoon/evening/any
- `frequency`: Must be one of: daily/weekly/monthly/custom
- `priority`: Must be one of: low/medium/high
