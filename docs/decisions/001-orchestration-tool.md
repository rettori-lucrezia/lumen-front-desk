# Decision record 001: orchestration tool

- **Status:** Proposed. Confirm after the week 1 prototype with a test calendar.
- **Date:** 26th December 2026

## Context

The pilot must be running about 4 weeks after the clinic provides its inputs. The system connects a chat interface, the physiotherapists' Google Calendars, an AI model, an SMS provider and notifications to reception. After handover, reception operates it day to day (pause switch, summary) and I maintain it. Running costs must fit within 200 EUR per month, and patient data must stay under the clinic's control.

## Options

| Option | Description |
|---|---|
| A | n8n, self-hosted, as the workflow engine, with small code steps where needed |
| B | Custom service in Python, with libraries for each integration |
| C | Managed no-code automation platform (cloud subscription) |

## Criteria

1. Time to a working pilot
2. Visibility of the flow for people who are not developers
3. Testability
4. Running cost within the 200 EUR limit
5. Control over where data is processed
6. Flexibility for custom logic
7. Lock-in and maintainability after handover

## Comparison

| Criterion | A: n8n self-hosted | B: Python service | C: Managed platform |
|---|---|---|---|
| Time to pilot | Good | Medium | Good |
| Visibility of the flow | Good | Poor | Good |
| Testability | Medium | Good | Poor |
| Running cost | Good (hosting only) | Good | Poor (cost grows with usage) |
| Data control | Good | Good | Medium |
| Custom logic | Medium | Good | Poor |
| Lock-in | Medium | Good | Poor |

## Decision

Option A for orchestration (calendar, SMS, notifications, handoff), with Python for the evaluation scripts and for any logic that is awkward to express as workflow steps. Workflows are exported as files and kept in the repository.

## Why

It fits the 4-week timeline, the flow can be shown to the client, and self-hosting keeps data and costs under control. Python covers the testing weakness.

## Trade-offs accepted

- Workflow tools are harder to test automatically than code, so I compensate with a scripted conversation test set.
- Version control relies on exported files; credentials must never be committed.
- I need to read the tool's license terms before using it in paid client work.

## Revisit when

- Logic becomes too complex to follow as workflow steps.
- The test set cannot be automated well enough.
- The license terms conflict with commercial use.
- Volume grows beyond what a small server handles.
