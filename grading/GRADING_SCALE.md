# Grading Scale and Logic

## Official Grading Scale

| Percentage Range | Grade | Meaning                    |
|-----------------|-------|----------------------------|
| 90–100          | A     | Excellent discipline       |
| 75–89           | B     | Strong & sustainable       |
| 50–74           | C     | Developing                 |
| 30–49           | D     | Weak consistency           |
| Below 30        | F     | Needs reset                |

## Calculation Method

### Base Grade
- **Source**: Completion Percentage
- **Formula**: 
  ```
  grade = floor(completion_percentage)
  ```
- **Rounding**: Always rounds down to nearest integer
- **Minimum Data**: Requires at least 5 planned instances

### Grade Boundaries
- **No Curve**: Absolute scale
- **No Rounding**: 89.9% is a B
- **No Extra Credit**: Hard caps at 100%

## Grade Components

### 1. Primary Metric: Completion Percentage
- **Weight**: 100%
- **Source**: `(completed_count / (planned_count - rescheduled_count)) * 100`

### 2. Consistency Impact
- **Not Direct**: Affects interpretation, not calculation
- **Display**: Shown alongside grade
- **Example**: "A (Consistent)" vs "A (Inconsistent)"

## Historical Tracking

### Grade History
- **Storage**: All historical grades kept
- **Persistence**: Never reset or modified
- **Access**: Full history available

### Grade Changes
- **Recording**: Every grade calculation stored
- **Audit Trail**: Who/what triggered recalculation
- **Versioning**: Track changes over time

## Special Cases

### Insufficient Data
- **Condition**: Fewer than 5 planned instances
- **Grade**: "I" (Incomplete)
- **Message**: "Not enough data for grading"

### Perfect Scores
- **Recognition**: 100% completion
- **No Special Treatment**: Still just an "A"
- **Note**: Shown with star (A★) in UI

## Implementation Details

### Grade Object
```typescript
interface Grade {
  value: 'A' | 'B' | 'C' | 'D' | 'F' | 'I';
  percentage: number;  // Raw score (0-100)
  minimum_for_next: number | null;  // Points needed for next grade
  period: {
    start: ISO8601;
    end: ISO8601;
  };
  metrics: {
    planned: number;
    completed: number;
    missed: number;
    rescheduled: number;
  };
}
```

### Calculation Algorithm
1. Filter relevant instances by date range
2. Calculate raw metrics
3. Apply grade boundaries
4. Generate grade object
5. Store result

## Example Calculations

### Example 1: Strong Performer
- **Completed**: 18/20
- **Percentage**: 90%
- **Grade**: A
- **Note**: "Excellent discipline"

### Example 2: Inconsistent
- **Completed**: 7/10
- **Percentage**: 70%
- **Grade**: C
- **Note**: "Developing consistency"

### Example 3: New User
- **Planned**: 3
- **Completed**: 2
- **Grade**: I
- **Note**: "Keep going!"

## Grade Interpretation

### A (90-100%)
- **Behavior**: Highly consistent
- **Feedback**: "Maintain your excellent routine"

### B (75-89%)
- **Behavior**: Mostly reliable
- **Feedback**: "You're doing well, aim for more consistency"

### C (50-74%)
- **Behavior**: Developing habits
- **Feedback**: "Focus on completing planned actions"

### D (30-49%)
- **Behavior**: Inconsistent
- **Feedback**: "Let's review your planning"

### F (<30%)
- **Behavior**: Needs reset
- **Feedback**: "Consider adjusting your goals"

## Technical Notes

### Performance
- Grades are calculated on demand
- Cached with 1-hour TTL
- Background pre-calculation for common views

### Edge Cases
- Division by zero: Returns grade 'I'
- Negative numbers: Treated as zero
- Future dates: Excluded from calculation
