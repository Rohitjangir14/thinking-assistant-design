# Preview Model

## Core Fields

### Metadata
- `id`: string (auto-generated UUID)
- `source`: enum['ai']
- `createdAt`: ISO 8601 timestamp
- `lastModified`: ISO 8601 timestamp
- `confidence`: number (0.0-1.0)

### Content
- `title`: string (editable)
- `intent`: enum['task', 'habit', 'schedule', 'note', 'reflection'] (locked)
- `category`: string (editable)
- `status`: enum['pending', 'active', 'completed', 'cancelled'] (editable)

### Temporal
- `startTime`: ISO 8601 datetime (editable, if applicable)
- `endTime`: ISO 8601 datetime (editable, if applicable)
- `duration`: number (minutes, editable)
- `frequency`: enum['once', 'daily', 'weekly', 'monthly', 'custom'] (editable)
- `recurrence`: object (editable, if frequency is 'custom')

### System
- `reasoning`: string (expandable, locked)
- `validationErrors`: string[] (system-generated, locked)
- `isDirty`: boolean (system-tracked, locked)

## Field Editability

### Editable Fields
- `title`: Can be modified for clarity
- `category`: Can be reclassified
- `startTime/endTime`: Can be adjusted
- `duration`: Can be modified
- `frequency`: Can be changed between allowed values
- `recurrence`: Can be customized if frequency is 'custom'

### Locked Fields
- `id`: System-assigned identifier
- `source`: Always 'ai' for AI-generated content
- `intent`: Cannot be changed (would require new AI processing)
- `confidence`: Original AI confidence score
- `reasoning`: Original AI reasoning (preserved for transparency)
- `validationErrors`: System-managed

## Design Decisions

1. **Locked Intent**
   - Prevents semantic drift from original request
   - Maintains traceability to AI's understanding
   - If intent needs changing, user should start over

2. **Editable Times**
   - Users often need to adjust timing
   - Time zones and schedules change
   - No loss of functionality in adjustment

3. **Preserved Reasoning**
   - Maintains AI's original justification
   - Helps users understand AI's "thinking"
   - Read-only to prevent manipulation

4. **System-Managed Fields**
   - Prevents invalid states
   - Maintains data integrity
   - Reduces user error surface

## Example Preview Object

```json
{
  "id": "abc123",
  "source": "ai",
  "createdAt": "2025-12-20T22:45:00+05:30",
  "lastModified": "2025-12-20T22:45:00+05:30",
  "confidence": 0.85,
  "title": "Team Standup",
  "intent": "schedule",
  "category": "work",
  "status": "pending",
  "startTime": "2025-12-21T10:00:00+05:30",
  "endTime": "2025-12-21T10:30:00+05:30",
  "duration": 30,
  "frequency": "weekly",
  "recurrence": {
    "days": ["monday", "wednesday", "friday"],
    "endAfter": "2026-03-21"
  },
  "reasoning": "User mentioned weekly team standup on MWF at 10 AM",
  "validationErrors": [],
  "isDirty": false
}
```
