# Daily Execution Flow

## 00:00 UTC - New Day Preparation

### 1. Instance Generation
- Generate instances for next 14 days
- Skip weekends if configured
- Respect `end_date` constraints

### 2. Missed Instance Processing
- Find instances where:
  - `scheduled_datetime` < now() - grace_period
  - `status` = 'pending'
- Update to 'missed' status
- Log each update

## User Morning (Local Time)

### 1. Daily Digest
- Show today's instances
- Group by time/category
- Highlight overdue items

### 2. Smart Ordering
1. Time-sensitive first
2. High priority items
3. Grouped by category
4. Estimated duration considered

## During the Day

### 1. Completion Flow
1. User marks complete
2. System:
   - Validates action exists
   - Checks permissions
   - Updates status
   - Logs completion

### 2. Reschedule Flow
1. User selects new time
2. System:
   - Validates new time
   - Marks old as 'rescheduled'
   - Creates new 'pending' instance
   - Preserves original metadata

## End of Day (Local Time)

### 1. Final Check
- Remind about incomplete items
- Show next day preview
- Optional: Quick add for tomorrow

### 2. Analytics Update
- Calculate daily stats
- Update streaks (UI only)
- Prepare weekly report if Sunday

## Grace Period Rules

### Default: 15 minutes
- Configurable per user
- Minimum: 1 minute
- Maximum: 4 hours

### Behavior
- Instances become 'missed' after grace period
- Notifications sent at:
  - Scheduled time
  - Grace period start
  - Marked as missed

## Override Rules

### Allowed Overrides
- Complete after grace period
- Reschedule to any future time
- Add note to missed items

### Restrictions
- No backdating completions
- No marking future instances complete
- No modifying 'missed' status

## Notifications

### Types
1. Upcoming (15m before)
2. Due (at scheduled time)
3. Grace period (5m after)
4. Missed (after grace period)

### Channels
- In-app (primary)
- Email (configurable)
- Push (opt-in)

## Performance

### Optimizations
- Batch process updates
- Cache frequent queries
- Lazy load instance details

### Monitoring
- Track processing time
- Log errors
- Alert on failures

## Example Day

### 8:00 AM - Morning Review
- 3 tasks due today
- 1 overdue from yesterday

### 12:30 PM - Lunch Check
- Complete morning tasks
- Reschedule afternoon items

### 5:00 PM - Wrap-up
- Review remaining items
- Plan for tomorrow
- Quick add any new tasks

### 11:45 PM - Nightly Process
- Mark remaining as missed
- Generate tomorrow's instances
- Update analytics
