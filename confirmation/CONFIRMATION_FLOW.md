# Confirmation Flow

## Entry Conditions
1. AI outputs valid JSON matching the intent schema
2. Confidence score is above the threshold (≥ 0.7)
3. Intent is not 'ambiguous'

## Flow

### 1. JSON Processing
- System parses AI output
- Validates against schema
- Creates Preview Object (see PREVIEW_MODEL.md)

### 2. Preview Display
- System enters 'previewing' state
- Shows human-readable preview
- Presents three actions: Confirm, Edit, Cancel

### 3. User Actions

#### Confirm
- System enters 'confirmed' state
- Returns validated data to caller
- Flow completes successfully

#### Edit
- System enters 'editing' state
- Allows inline editing of editable fields
- Shows real-time validation feedback
- After edit, returns to 'previewing' state with updated preview

#### Cancel
- System enters 'cancelled' state
- Discards all changes
- Returns empty response
- Flow terminates

## Exit Conditions
1. **Success**: User confirms → returns validated data
2. **Cancel**: User cancels → returns empty
3. **Error**: Invalid input → returns error state

## State Transitions
1. idle → previewing (on valid AI output)
2. previewing → editing (on edit action)
3. editing → previewing (on save)
4. previewing → confirmed (on confirm)
5. any → cancelled (on cancel or close)

## Data Flow
1. AI JSON → Preview Object → (optional edits) → Confirmed Data
2. No data persists after flow ends unless explicitly confirmed
3. All user edits override AI suggestions
