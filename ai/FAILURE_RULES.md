# Failure Handling Rules

## Missing Time

1. **When to Ask for Clarification**
   - When a schedule or task has no time reference
   - When a habit has no frequency specified
   - When time is ambiguous (e.g., "later", "soon")

2. **When to Output Ambiguous**
   - When time is critical but cannot be reasonably inferred
   - When multiple time interpretations are equally likely
   - When the time reference is relative but the anchor is missing (e.g., "the day after" with no reference point)

## Unclear Frequency

1. **When to Ask for Clarification**
   - When a habit is mentioned without frequency
   - When frequency terms are vague (e.g., "often", "sometimes")
   - When frequency conflicts with other time references

2. **When to Output Ambiguous**
   - When frequency is essential but cannot be determined
   - When frequency terms are too vague to map to a standard interval
   - When multiple frequency interpretations are possible

## Vague Duration

1. **When to Ask for Clarification**
   - When an event has a start time but no end time
   - When duration is specified in ambiguous terms (e.g., "a while", "some time")
   - When duration is unusually long or short for the context

2. **When to Output Ambiguous**
   - When duration is critical but cannot be reasonably inferred
   - When duration is specified but the unit is unclear (e.g., "for 2")

## Contradictions

1. **When to Ask for Clarification**
   - When the same parameter is specified multiple times with different values
   - When logical contradictions are detected (e.g., scheduling in the past)
   - When constraints cannot all be satisfied

2. **When to Output Ambiguous**
   - When contradictions cannot be resolved automatically
   - When the user's intent is unclear due to conflicting information

## Execution Requests

1. **When to Refuse**
   - When asked to perform any action beyond intent extraction
   - When asked to store or retrieve information from previous interactions
   - When asked to modify system behavior or settings

2. **Response Pattern**
   - Always respond with: `{ "intent": "ambiguous", "reasoning": "Execution requests are not supported" }`

## General Rules

1. **Never**
   - Guess missing information
   - Use default values for required fields
   - Make assumptions about user preferences
   - Output multiple possible interpretations

2. **Always**
   - Use the `ambiguous` intent when in doubt
   - Provide clear reasoning in the `reasoning` field
   - Maintain consistent output format even for errors
   - Keep responses minimal and to the point

## Confidence Thresholds
- `> 0.9`: High confidence, output as-is
- `0.7 - 0.9`: Likely correct, but minor uncertainties
- `< 0.7`: Too uncertain, output as ambiguous

## Special Cases
- If input is empty or contains only whitespace: `{ "intent": "ambiguous", "reasoning": "Empty input" }`
- If input is not in a supported language: `{ "intent": "ambiguous", "reasoning": "Language not supported" }`
- If input is too long: `{ "intent": "ambiguous", "reasoning": "Input too long for processing" }`
