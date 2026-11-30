# Action Data Models

## 1. Action (Parent)

### Core Fields
- `id`: UUID (Primary Key)
  - **Purpose**: Unique identifier for the action
  - **Immutable**: Never changes after creation
  - **Format**: Version 4 UUID

- `title`: String (Required, max 200 chars)
  - **Purpose**: Human-readable name of the action
  - **Example**: "Morning run"

- `category`: String (Optional, max 50 chars)
  - **Purpose**: User-defined classification
  - **Example**: "Health", "Work"
  - **Default**: "Uncategorized"

- `type`: Enum ['task', 'habit'] (Required)
  - **Purpose**: Determines instance generation rules
  - **task**: One-time or fixed schedule
  - **habit**: Recurring pattern

- `frequency`: JSON Object (Required)
  - **Purpose**: Defines recurrence pattern
  - **Structure**:
    ```json
    {
      "type": "daily" | "weekly" | "monthly" | "custom",
      "interval": number,
      "days_of_week": number[], // 0-6 (Sunday-Saturday)
      "days_of_month": number[], // 1-31
      "custom_pattern": string // Advanced scheduling
    }
    ```

- `scheduled_time`: Time (Nullable)
  - **Purpose**: Default time of day for instances
  - **Format**: "HH:MM:SS" in UTC
  - **Nullable**: For untimed actions

- `start_date`: Date (Required)
  - **Purpose**: First possible instance date
  - **Constraint**: Must be today or future

- `end_date`: Date (Nullable)
  - **Purpose**: No instances after this date
  - **Nullable**: Repeats indefinitely if null

- `created_source`: Enum ['ai', 'manual'] (Required)
  - **Purpose**: Tracks creation origin
  - **Used For**: Analytics and debugging

- `created_at`: Timestamp (Auto)
  - **Purpose**: Audit trail
  - **Auto-set**: On record creation

- `archived`: Boolean (Default: false)
  - **Purpose**: Soft delete flag
  - **When true**: No new instances generated
  - **Existing instances**: Remain unaffected

## 2. ActionInstance (Child)

### Core Fields
- `instance_id`: UUID (Primary Key)
  - **Purpose**: Unique identifier for this occurrence
  - **Immutable**: Never changes after creation

- `action_id`: UUID (Foreign Key → Action.id)
  - **Purpose**: References parent action
  - **Constraint**: Cascade on delete

- `scheduled_datetime`: Timestamp (Required)
  - **Purpose**: When this instance should occur
  - **Time Zone**: Stored in UTC

- `status`: Enum (See STATUS_RULES.md)
  - **Purpose**: Current state of this instance
  - **Values**: 'pending', 'completed', 'missed', 'rescheduled'

- `completed_at`: Timestamp (Nullable)
  - **Purpose**: When user marked complete
  - **Nullable**: Only set for 'completed' status

- `rescheduled_to`: Timestamp (Nullable)
  - **Purpose**: New time if rescheduled
  - **Nullable**: Only set for 'rescheduled' status

- `created_at`: Timestamp (Auto)
  - **Purpose**: Audit trail
  - **Auto-set**: On instance generation

## Parent/Child Relationship

### Why Separate Tables?

1. **Performance**
   - Actions are read frequently
   - Instances are written frequently
   - Separating reduces lock contention

2. **Data Integrity**
   - Prevents accidental modification of past instances
   - Maintains historical accuracy
   - Enables point-in-time reporting

3. **Flexibility**
   - Different retention policies
   - Independent scaling
   - Clean schema evolution

4. **Audit Trail**
   - Tracks changes to instances
   - Maintains action history
   - Supports undo/redo

## Example

### Action (Parent)
```json
{
  "id": "a1b2c3d4-...",
  "title": "Morning Run",
  "category": "Health",
  "type": "habit",
  "frequency": {
    "type": "weekly",
    "interval": 1,
    "days_of_week": [1, 3, 5], // Mon, Wed, Fri
    "days_of_month": null,
    "custom_pattern": null
  },
  "scheduled_time": "06:00:00",
  "start_date": "2025-12-21",
  "end_date": null,
  "created_source": "ai",
  "created_at": "2025-12-20T22:31:45Z",
  "archived": false
}
```

### ActionInstance (Child)
```json
{
  "instance_id": "b2c3d4e5-...",
  "action_id": "a1b2c3d4-...",
  "scheduled_datetime": "2025-12-22T06:00:00Z",
  "status": "pending",
  "completed_at": null,
  "rescheduled_to": null,
  "created_at": "2025-12-21T00:00:00Z"
}
```

## Indexes

### Action Table
- `id` (Primary Key)
- `[type, archived]` (For filtering active habits/tasks)
- `[created_source, created_at]` (For analytics)

### ActionInstance Table
- `instance_id` (Primary Key)
- `[action_id, scheduled_datetime]` (For finding instances)
- `[scheduled_datetime, status]` (For daily queries)
- `[status, scheduled_datetime]` (For cleanup jobs)

## Data Retention

### Actions
- Retain indefinitely when archived=false
- Soft delete when archived=true
- Hard delete after 1 year of being archived

### Instances
- Keep all instances for active actions
- For archived actions, keep:
  - All completed instances
  - Last 90 days of other statuses
  - All future instances

## Security

### Access Control
- Users can only access their own actions
- Read-only access to past instances
- No bulk operations without confirmation

### Data Validation
- Scheduled time must be in future
- End date must be after start date
- Frequency must be valid for type
- No overlapping instances
