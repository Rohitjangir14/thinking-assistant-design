# Status Management Rules

## Status Definitions

### 1. pending
- **Description**: Instance is awaiting action
- **Set By**: System (on generation)
- **When**:
  - New instance is created
  - Instance is rescheduled to future
- **Final**: No (can change to any status)
- **UI**: Normal display
- **Notes**: Default state for all new instances

### 2. completed
- **Description**: User marked as done
- **Set By**: User only
- **When**:
  - User explicitly checks off
  - User confirms completion
- **Final**: Yes (cannot be changed)
- **UI**: Checked/strikethrough
- **Data**:
  - `completed_at` set to current time
  - No future modifications allowed

### 3. missed
- **Description**: Instance was not addressed
- **Set By**: System only
- **When**:
  - Current time > `scheduled_datetime + grace_period`
  - No user interaction occurred
- **Final**: Yes (cannot be changed)
- **UI**: Dimmed/disabled
- **Notes**:
  - Not a judgment, just factual
  - Used for analytics only

### 4. rescheduled
- **Description**: Moved to different time
- **Set By**: User or System
- **When**:
  - User changes time
  - System adjusts for DST
- **Final**: No (creates new instance)
- **Data**:
  - `rescheduled_to` set to new time
  - Original instance preserved
  - New instance created

## Transition Rules

### Allowed Transitions
1. `pending` → `completed`
2. `pending` → `rescheduled`
3. `pending` → `missed`
4. `rescheduled` → `pending` (new instance)

### Forbidden Transitions
- `completed` → any
- `missed` → any
- Any transition not listed above

## Implementation Notes

### Status Change Flow
1. Validate requested status change
2. Verify user permissions
3. Update status
4. Log the change
5. Update related metrics

### Conflict Handling
- Reject invalid transitions with error
- Preserve original status on error
- Log all rejected attempts

### Performance
- Index status fields
- Batch status updates when possible
- Cache frequent status checks

## Audit Trail

### Required Logs
- Previous status
- New status
- Timestamp
- User ID (if applicable)
- Reason for change
- Client info (app version, etc.)

### Retention
- Keep logs for 1 year
- Compress after 30 days
- Anonymize after 90 days

## Security

### Access Control
- Users can only modify their instances
- Read-only access to logs
- No bulk status changes

### Validation
- Verify status exists
- Check transition validity
- Validate all required fields

## Example Scenarios

### Completing a Task
1. User marks instance as done
2. System verifies:
   - Status is 'pending'
   - User has permission
3. System updates:
   - status = 'completed'
   - completed_at = now()

### Missing a Habit
1. System checks at scheduled_time + grace_period
2. If still 'pending':
   - status = 'missed'
   - Log the change

### Rescheduling
1. User changes time
2. System:
   - Sets status = 'rescheduled'
   - Sets rescheduled_to = new_time
   - Creates new 'pending' instance
   - Logs both actions
