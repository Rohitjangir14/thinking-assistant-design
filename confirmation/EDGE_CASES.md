# Edge Case Handling

## 1. Ambiguous AI Output

### Input
```json
{
  "intent": "ambiguous",
  "reasoning": "Input contains multiple possible intents"
}
```

### Behavior
- **State**: `invalid`
- **UI**: Show error message
- **Actions**:
  - Disable Confirm button
  - Show "Try Again" option
  - Display AI's reasoning
- **User Flow**:
  1. User sees: "I couldn't understand your request"
  2. Option to edit input
  3. Returns to idle after dismissal

## 2. Missing Time

### Input
```json
{
  "intent": "task",
  "title": "Buy groceries",
  "due_date": null
}
```

### Behavior
- **State**: `previewing` with warning
- **UI**:
  - Highlight missing time
  - Show "Add Time" button
  - Optional time suggestions
- **Validation**:
  - Allow confirmation without time
  - Clear indication time is not set

## 3. Missing Duration

### Input
```json
{
  "intent": "schedule",
  "title": "Team Meeting",
  "start_time": "2025-12-21T14:00:00+05:30",
  "duration": null
}
```

### Behavior
- **State**: `editing` (auto-entered)
- **UI**:
  - Auto-focus duration field
  - Show default 30m suggestion
  - Prevent confirmation until set
- **Validation**:
  - Minimum 5 minutes
  - Maximum 24 hours

## 4. Empty Edit State

### Scenario
User deletes all content in title field

### Behavior
- **State**: `editing` (blocked)
- **UI**:
  - Show validation error
  - Disable Save button
  - Show "Revert" option
- **Recovery**:
  - Undo last action
  - Revert to AI suggestion
  - Clear all (cancel)

## 5. Preview Abandonment

### Scenario
User closes preview without taking action

### Behavior
- **State**: `cancelled`
- **Actions**:
  - Discard all changes
  - Fire `preview_abandoned` event
  - No persistence
- **Analytics**:
  - Track abandonment reason if available
  - Time spent in preview

## 6. Edit Loop

### Scenario
User repeatedly edits then cancels

### Behavior
1. First 2 cancels: Normal behavior
2. 3+ cancels:
   - Show "Not working?" hint
   - Offer to start over
   - Option to provide feedback

## 7. Time Zone Changes

### Scenario
User edits time during DST transition

### Behavior
- **Detection**: Identify ambiguous/non-existent times
- **UI**:
  - Show timezone warning
  - Offer timezone-aware alternatives
  - Preserve local time by default

## 8. Offline Mode

### Scenario
Network loss during edit

### Behavior
- **State**: `editing` (preserved)
- **UI**:
  - Show offline indicator
  - Disable confirm
  - Auto-save draft
- **Recovery**:
  - On reconnect, offer to retry
  - Option to save as draft

## 9. Cross-Device Conflicts

### Scenario
Same item edited on multiple devices

### Behavior
- **Detection**: Version conflict on save
- **Resolution**:
  1. Show "version conflict"
  2. Display diff view
  3. Let user choose version
  4. Option to merge changes

## 10. Malformed AI Output

### Input
```json
{ "invalid": "data" }
```

### Behavior
- **State**: `invalid`
- **Actions**:
  - Log error
  - Show user-friendly message
  - Option to report issue
- **Recovery**:
  - Return to idle
  - Clear error state

## Implementation Notes

1. **Error Recovery**
   - Always provide clear next steps
   - Never lose user data
   - Log all edge cases

2. **Performance**
   - Debounce rapid edits
   - Lazy-load heavy components
   - Optimize re-renders

3. **Accessibility**
   - ARIA labels for all states
   - Keyboard navigation
   - Screen reader support

4. **Testing**
   - Unit test all edge cases
   - End-to-end flow tests
   - Performance benchmarks

## UX Safety Measures

1. **Confirmation**
   - No auto-confirm
   - Clear action buttons
   - Undo support where possible

2. **Feedback**
   - Loading states
   - Success/error messages
   - Progress indicators

3. **Navigation**
   - Clear exit points
   - Persistent cancel option
   - Breadcrumb navigation for complex flows
