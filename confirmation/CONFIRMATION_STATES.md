# Confirmation States

## State Machine Overview

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> previewing: AI provides valid output
    previewing --> editing: User clicks edit
    editing --> previewing: User saves edits
    previewing --> confirmed: User confirms
    previewing --> cancelled: User cancels
    editing --> cancelled: User cancels
    any --> cancelled: Window closed/system event
    confirmed --> [*]
    cancelled --> [*]
```

## State Definitions

### 1. idle
- **Description**: Initial state, waiting for AI input
- **Allowed Actions**:
  - Process AI output (→ previewing)
- **Forbidden Actions**:
  - Any user interaction
  - Preview rendering
  - Data modification

### 2. previewing
- **Description**: Showing AI-generated preview
- **Allowed Actions**:
  - Confirm (→ confirmed)
  - Edit (→ editing)
  - Cancel (→ cancelled)
- **Forbidden Actions**:
  - Direct data modification
  - Auto-confirmation
- **Data**:
  - Read-only view of preview
  - Original AI metadata visible

### 3. editing
- **Description**: User modifying fields
- **Allowed Actions**:
  - Edit any editable field
  - Save changes (→ previewing)
  - Cancel (→ cancelled)
- **Forbidden Actions**:
  - Auto-saving
  - Losing user input
- **Validation**:
  - Real-time feedback
  - Clear error messages
  - Disabled confirm if invalid

### 4. confirmed
- **Description**: User accepted the action
- **Allowed Actions**:
  - Return final data
  - Clean up resources
- **Forbidden Actions**:
  - Further edits
  - State persistence
- **Data**:
  - Final validated output
  - All user modifications applied

### 5. cancelled
- **Description**: User or system cancelled
- **Allowed Actions**:
  - Clean up resources
  - Return to idle
- **Forbidden Actions**:
  - Data persistence
  - Auto-recovery
- **Data**:
  - All temporary data discarded
  - No side effects

### 6. invalid
- **Description**: System error or invalid state
- **Allowed Actions**:
  - Show error message
  - Allow retry or cancel
- **Forbidden Actions**:
  - Data corruption
  - Silent failures
- **Recovery**:
  - Clear error state
  - Return to idle

## State Transitions

### Valid Transitions
1. `idle → previewing`
   - Trigger: AI provides valid output
   - Action: Initialize preview

2. `previewing → editing`
   - Trigger: User initiates edit
   - Action: Enable edit mode

3. `editing → previewing`
   - Trigger: User saves edits
   - Action: Validate and update preview

4. `previewing → confirmed`
   - Trigger: User confirms
   - Action: Return final data

5. `any → cancelled`
   - Trigger: User cancels or system event
   - Action: Clean up and exit

### Guard Conditions
- Cannot confirm invalid data
- Cannot edit locked fields
- Cannot save invalid edits

## State Data

### Persisted in State
- Preview data
- Edit history
- Validation state
- UI state (expanded/collapsed)

### Not Persisted
- Intermediate edit states
- Temporary validation errors
- UI-specific caches

## Error Handling

### Recoverable Errors
- Network issues
- Validation errors
- Permission denied

### Fatal Errors
- Data corruption
- Invalid state transitions
- System errors

## Timeouts
- 30s auto-cancel for inactive dialogs
- 5s minimum display time for error messages
- No automatic retries without user action
