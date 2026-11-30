# Edit-in-Place Rules

## Field-Specific Rules

### Title
- **Allowed Edits**: Any text (1-100 chars)
- **Validation**:
  - Required field
  - Trimmed length ≥ 1
  - No leading/trailing spaces
- **Conflict Handling**: No AI override possible

### Category
- **Allowed Edits**: Any text (1-50 chars)
- **Validation**:
  - Optional field
  - Trimmed length ≤ 50
- **Conflict Handling**: User's choice takes precedence

### Time/Datetime
- **Allowed Edits**:
  - Start/End time adjustments
  - Timezone changes
  - All-day vs specific time toggles
- **Validation**:
  - End time must be after start time
  - Must respect system timezone rules
  - No past dates for future-only events
- **Conflict Handling**:
  - Adjusts duration if needed
  - Warns about conflicts but allows override

### Duration
- **Allowed Edits**:
  - Minutes (5-1440)
  - Hours (0.25-24)
- **Validation**:
  - Minimum 5 minutes
  - Maximum 24 hours
  - Must be positive number
- **Conflict Handling**:
  - Adjusts end time if needed
  - Preserves user's last valid input

### Frequency
- **Allowed Values**:
  - once
  - daily
  - weekly
  - monthly
  - custom
- **Validation**:
  - Must be one of allowed values
  - Custom requires recurrence rules
- **Conflict Handling**:
  - Resets invalid custom recurrences
  - Preserves user's frequency choice

## General Rules

1. **No Auto-Correction**
   - Never silently fix user edits
   - Show clear validation errors
   - Disable confirm until valid

2. **Immediate Feedback**
   - Validate on blur/change
   - Show errors in context
   - Update preview in real-time

3. **User Edits Win**
   - Once edited, AI suggestions don't override
   - Clear visual distinction between AI and user content
   - Option to revert to AI suggestion

## Examples

### Changing Time
```
AI: 2:00 PM - 3:00 PM
User edits to 2:30 PM
System: Updates end time to 3:30 PM (maintains 1h duration)
```

### Removing Frequency
```
AI: Repeats weekly on Mondays
User changes to 'Does not repeat'
System: Removes recurrence rules, keeps as one-time
```

### Shortening Duration
```
AI: 2 hours (1:00 PM - 3:00 PM)
User changes to 30 minutes
System: Updates end time to 1:30 PM
```

## Validation States

1. **Valid**: All fields meet requirements
2. **Warning**: Non-blocking issues
3. **Error**: Blocks confirmation
4. **Conflict**: User edit contradicts AI suggestion

## Edit Persistence
- Edits persist during session
- Cancel discards all edits
- Confirmation saves final state
- No auto-save of intermediate states
