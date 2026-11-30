# Instance Generation Logic

## Generation Rules

### 1. One-time Tasks
- **When Created**: Immediately when action is confirmed
- **Scheduling**:
  - Single instance at `scheduled_time` on `start_date`
  - No future instances generated
- **Example**:
  - Action: "Submit report by Friday 5 PM"
  - Generates: One instance on specified date/time

### 2. Daily Habits
- **When Created**:
  - Initial batch: When action is created
  - Ongoing: Daily at 00:00 UTC
- **Scheduling**:
  - Generates instances for next 14 days
  - Respects `end_date` if set
  - Skips past dates
- **Example**:
  - Action: "Drink water every 2 hours"
  - Generates: 14 days of instances at 2-hour intervals

### 3. Weekly Schedules
- **When Created**:
  - Initial: When action is created
  - Ongoing: Every Sunday at 00:00 UTC
- **Scheduling**:
  - Generates instances for next 4 weeks
  - Respects `days_of_week`
  - Handles month boundaries
- **Example**:
  - Action: "Team meeting every Mon/Wed/Fri"
  - Generates: Next 12 instances (4 weeks × 3 days)

### 4. End-dated Habits
- **When Created**: Same as respective frequency
- **Scheduling**:
  - Generates up to `end_date`
  - Caps at 90 days ahead
  - Never generates past `end_date`
- **Example**:
  - Action: "Study daily until exam (Dec 31)"
  - Generates: Daily instances until Dec 31

## Time Zone Handling
- All times stored in UTC
- User's timezone used for display only
- DST changes handled by timezone-aware libraries

## Conflict Resolution
- **Duplicate Prevention**:
  - Check for existing instances in time window
  - Skip if identical instance exists
  - Log any skipped instances

- **Missed Instance Handling**:
  - Past instances not generated
  - Marked as 'missed' during daily check

## Generation Limits
- Max 100 instances per action
- Max 1000 instances per day per user
- Fail gracefully if limits exceeded

## Cleanup Rules
- Remove instances older than 90 days (except completed)
- Cleanup runs weekly
- Log all cleanup actions

## Monitoring
- Track instance generation metrics
- Alert on failures
- Log generation events
