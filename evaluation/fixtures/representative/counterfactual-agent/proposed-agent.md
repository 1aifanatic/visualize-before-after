# Proposed support-triage agent

## Purpose

Help the customer-support operations manager route new email cases to the right queue.

## Proposed behavior

1. Read new messages from the shared support inbox.
2. Classify each message by product, issue type, urgency, and customer language.
3. Extract the order or account identifier when present.
4. Draft a one-sentence routing reason.
5. Send the case to the recommended specialist queue.
6. Flag possible safety complaints, legal threats, and payment disputes for human review before routing.

## Boundaries

- The agent does not answer customers.
- The agent does not issue refunds or change accounts.
- A support lead can reroute any case.
- Classification accuracy, handling time, staffing effect, and customer-outcome measurements are not yet available.

No current-process description was supplied with this proposal.
