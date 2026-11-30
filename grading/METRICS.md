# Metrics Definition

## Core Metrics

### 1. Planned Count
- **Definition**: Total number of scheduled instances
- **Calculation**: Count of all instances where `scheduled_datetime` is within the time window
- **Time Windows**:
  - 7 days (short-term)
  - 14 days (medium-term)
  - 30 days (long-term)
- **Notes**: Includes all statuses (pending, completed, missed, rescheduled)

### 2. Completed Count
- **Definition**: Number of successfully completed instances
- **Calculation**: Count where `status = 'completed'`
- **Time Windows**: Same as Planned Count
- **Notes**: Only counts instances marked as completed within the time window

### 3. Missed Count
- **Definition**: Number of instances not addressed
- **Calculation**: Count where `status = 'missed'`
- **Time Windows**: Same as above
- **Notes**: Only includes instances that were not rescheduled

### 4. Rescheduled Count
- **Definition**: Number of instances moved to a different time
- **Calculation**: Count where `status = 'rescheduled'`
- **Time Windows**: Same as above
- **Notes**: Tracks instances moved to a different time slot

### 5. Completion Percentage
- **Definition**: Ratio of completed to planned instances
- **Calculation**: 
  ```
  (completed_count / (planned_count - rescheduled_count)) * 100
  ```
- **Range**: 0-100%
- **Handling Zero Division**: Returns 0 when no planned instances
- **Notes**: Excludes rescheduled instances from denominator

### 6. Consistency Percentage
- **Definition**: Measure of how consistently actions are completed
- **Calculation**:
  ```
  (completed_count / (completed_count + missed_count)) * 100
  ```
- **Range**: 0-100%
- **Handling Zero Division**: Returns 0 when no completions or misses
- **Notes**: Measures follow-through on commitments

## Time Window Handling

### Window Types
1. **Rolling Window**
   - Always uses the most recent N days
   - Updates dynamically
   - Example: Last 7 days from today

2. **Fixed Period**
   - Specific date ranges
   - Used for historical comparison
   - Example: Previous week (Mon-Sun)

### Partial Periods
- For periods shorter than the window:
  - Metrics are still calculated
  - Clearly marked as partial data
  - Not used for grade calculation until window is complete

## Data Collection Rules

### Inclusion Criteria
- Only includes actions where `archived = false`
- Only includes instances within the time window
- Includes all categories and action types

### Exclusion Criteria
- Test/debug actions
- System-generated actions
- Actions marked as "not for grading"

## Metric Properties

### Completeness
- All metrics are calculated on-demand
- No pre-aggregation
- Real-time accuracy

### Idempotency
- Same inputs always produce same outputs
- No random elements
- Deterministic calculations

### Performance
- Optimized for read performance
- Cached with appropriate TTL
- Background pre-calculation for common views

## Example Calculation

### Input (7-day window)
- Planned: 20
- Completed: 15
- Missed: 3
- Rescheduled: 2

### Calculations
- Completion % = (15 / (20 - 2)) * 100 = 83.33%
- Consistency % = (15 / (15 + 3)) * 100 = 83.33%
