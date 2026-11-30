# System Architecture

## System Overview
A three-component architecture comprising:
- **AI Component**: Processes natural language, suggests structures, and predicts optimal scheduling
- **Application Layer**: Manages user interactions, confirmations, and execution tracking
- **User Interface**: Presents information and collects inputs through a clean, focused interface

## Responsibility Split

### What AI Can Do
- Parse and structure natural language input
- Suggest action parameters and scheduling
- Identify patterns in execution data
- Generate progress reports and grades
- Propose adjustments to existing plans

### What AI Cannot Do
- Make decisions without user confirmation
- Access external systems without permission
- Store or process personal data unnecessarily
- Override user-set constraints

### What the System Executes
- Scheduled reminders for confirmed actions
- Progress tracking based on actual execution
- Generation of periodic reports
- Data synchronization across devices

## Trust & Safety Rules
1. No action is created or modified without explicit user confirmation
2. All AI suggestions must include clear reasoning
3. Users can view and modify all data points used for decision-making
4. No hidden or automatic actions
5. Full transparency in grading calculations

## Confirmation Flow
1. User inputs thought or intention
2. System processes and structures input
3. AI suggests possible actions with parameters
4. User reviews and confirms/modifies suggestion
5. Confirmed action enters the execution pipeline
6. System tracks execution against plan
7. Progress is evaluated and reported
