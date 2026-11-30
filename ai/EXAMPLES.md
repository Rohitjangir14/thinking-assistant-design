# Example Inputs and Outputs

## Clear Commands

1. **Input**: "Schedule a team meeting tomorrow at 2:30 PM for 1 hour"
   ```json
   {
     "intent": "schedule",
     "title": "Team Meeting",
     "start_time": "2025-12-22T14:30:00+05:30",
     "duration_minutes": 60,
     "category": "work",
     "confidence": 0.95,
     "reasoning": "Clear scheduling request with specific time and duration"
   }
   ```

2. **Input**: "I need to buy groceries after work today"
   ```json
   {
     "intent": "task",
     "title": "Buy groceries",
     "due_date": "2025-12-20",
     "time_of_day": "evening",
     "confidence": 0.85,
     "reasoning": "Task with implied timing (after work)"
   }
   ```

## Conversational Input

3. **Input**: "I've been thinking about starting to go to the gym in the mornings, maybe around 7 AM"
   ```json
   {
     "intent": "habit",
     "title": "Go to gym",
     "frequency": "daily",
     "time_of_day": "morning",
     "time": "07:00",
     "confidence": 0.88,
     "reasoning": "Expressed intention to start a regular morning routine"
   }
   ```

4. **Input**: "I noticed I'm more productive when I take short breaks every hour"
   ```json
   {
     "intent": "reflection",
     "title": "Productivity with breaks",
     "type": "insight",
     "confidence": 0.9,
     "reasoning": "User is sharing a personal observation about productivity"
   }
   ```

## Vague Input

5. **Input**: "Maybe I should do something about exercise"
   ```json
   {
     "intent": "ambiguous",
     "reasoning": "Vague intention without clear action or timing"
   }
   ```

6. **Input**: "I need to remember to call someone"
   ```json
   {
     "intent": "note",
     "title": "Call someone",
     "confidence": 0.8,
     "reasoning": "General reminder without specific details"
   }
   ```

## Mixed Intent

7. **Input**: "I should schedule a dentist appointment and also start running in the mornings"
   ```json
   {
     "intent": "ambiguous",
     "reasoning": "Multiple distinct intents in one input (scheduling and habit formation)"
   }
   ```

## Missing Time

8. **Input**: "I have a doctor's appointment next week"
   ```json
   {
     "intent": "schedule",
     "title": "Doctor's appointment",
     "due_date": "2025-12-27",
     "confidence": 0.75,
     "reasoning": "Scheduled event with date but no specific time"
   }
   ```

## Missing Duration

9. **Input**: "Let's have a project meeting tomorrow at 3 PM"
   ```json
   {
     "intent": "schedule",
     "title": "Project meeting",
     "start_time": "2025-12-21T15:00:00+05:30",
     "confidence": 0.85,
     "reasoning": "Meeting scheduled but no duration specified"
   }
   ```

## Additional Ambiguous Examples

10. **Input**: "I'm not sure what to do about this"
    ```json
    {
      "intent": "ambiguous",
      "reasoning": "No clear intent or action specified"
    }
    ```

11. **Input**: "Maybe I'll go to the store or order online, I can't decide"
    ```json
    {
      "intent": "ambiguous",
      "reasoning": "Multiple options presented without clear preference"
    }
    ```

12. **Input**: "That's an interesting idea"
    ```json
    {
      "intent": "note",
      "title": "Interesting idea",
      "confidence": 0.7,
      "reasoning": "No actionable intent detected, treating as general note"
    }
    ```
