# Thinking Assistant

A system design for turning a natural-language note into an action that someone can review, edit, or cancel before it is recorded. The design also specifies how to track the outcome of confirmed actions.

| Area | What it defines |
| --- | --- |
| [Product](PRODUCT.md) and [architecture](ARCHITECTURE.md) | User workflow, system responsibilities, and boundaries. |
| [Intent schema](ai/INTENT_SCHEMA.md) | The shape of an AI suggestion and the fields it is allowed to propose. |
| [Confirmation flow](confirmation/CONFIRMATION_FLOW.md) | How previews, edits, confirmations, and cancellations affect state. |
| [Action model](actions/ACTION_MODEL.md) | The persisted action and its relationship to execution history. |
| [Evaluation metrics](grading/METRICS.md) | The proposed measures of execution and progress. |

The repository contains the written design and examples. The application UI, backend, and database are planned components.

[Read the shorter portfolio case study](https://github.com/Rohitjangir14/project-case-studies#thinking-assistant).
