# Data Aggregation Rules

## Aggregation Levels

### 1. Per-Action Aggregation
- **Scope**: Single action's instances
- **Included**: All instances for the action
- **Time Windows**: 7/14/30 days
- **Output**:
  ```typescript
  {
    action_id: string,
    metrics: Metrics,
    trend: TrendData
  }
  ```

### 2. Per-Category Aggregation
- **Scope**: All actions in a category
- **Grouping**: By user-defined categories
- **Time Windows**: 7/14/30 days
- **Output**:
  ```typescript
  {
    category: string,
    action_count: number,
    metrics: Metrics,
    trend: TrendData
  }
  ```

### 3. User Summary
- **Scope**: All active actions
- **Time Windows**: 7/14/30 days
- **Output**:
  ```typescript
  {
    user_id: string,
    period: DateRange,
    metrics: Metrics,
    grade: Grade,
    trends: {
      completion: TrendData,
      consistency: TrendData
    },
    category_breakdown: CategoryMetrics[]
  }
  ```

## Archival Rules

### Archived Actions
- **Inclusion**: Never included in current metrics
- **Historical Data**: Preserved in historical records
- **Reporting**: Shown in "past performance" only

### Reactivated Actions
- **Inclusion**: Only after reactivation date
- **History**: Previous data remains but doesn't affect current metrics

## Time-Based Rules

### Partial Periods
- **Current Period**: Shown but marked as "in progress"
- **Historical Gaps**: Treated as missing data, not zero
- **Minimum Data**: At least 3 days of data required for trend analysis

### Time Zone Handling
- All aggregations use user's timezone
- Day boundaries respect user's locale
- DST changes handled automatically

## Rescheduled Instances

### Treatment in Metrics
- **Source Instance**: Counted as rescheduled in original time window
- **Target Instance**: Counted as planned in new time window
- **Avoids Double-Counting**: Never counted as both completed and rescheduled

### Edge Cases
- **Rescheduled to Past**: Treated as missed in original window
- **Rescheduled to Future**: Counted in future period when it occurs

## Performance Considerations

### Caching Strategy
- **Duration**: 1 hour for current data
- **Invalidation**: On any data change
- **Storage**: Per-user, per-time-window

### Query Optimization
- Materialized views for common aggregations
- Indexed by user_id and date
- Background pre-calculation

## Example Aggregation

### Input Data (7-day window)
```json
[
  {
    "action_id": "a1",
    "category": "Health",
    "instances": [
      {"date": "2025-01-01", "status": "completed"},
      {"date": "2025-01-02", "status": "missed"},
      {"date": "2025-01-03", "status": "rescheduled"}
    ]
  },
  {
    "action_id": "a2",
    "category": "Work",
    "instances": [
      {"date": "2025-01-01", "status": "completed"},
      {"date": "2025-01-02", "status": "completed"}
    ]
  }
]
```

### Output (Category Aggregation)
```json
{
  "category": "Health",
  "action_count": 1,
  "metrics": {
    "planned": 2,
    "completed": 1,
    "missed": 1,
    "rescheduled": 1,
    "completion_percentage": 50.0,
    "consistency_percentage": 50.0
  },
  "trend": {
    "direction": "stable",
    "percentage_change": 0.0
  }
}
```

## Data Validation

### Input Validation
- Verify all required fields
- Check date ranges
- Validate status values

### Output Validation
- Percentages between 0-100
- Counts are non-negative integers
- Consistent totals

## Security & Privacy

### Data Access
- User can only access their own data
- No cross-user aggregation
- Role-based access control

### Data Retention
- Raw data: 1 year
- Aggregated data: 3 years
- Anonymized analytics: Indefinite
