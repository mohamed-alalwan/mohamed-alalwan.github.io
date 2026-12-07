---
title: Invoice exception review
kicker: Independent · Business analysis exercise
summary: A fictional invoice review workflow with requirements, options and acceptance scenarios.
organization: Independent case study
period: December 2026
focus: Process mapping, requirements and acceptance testing
tags: [Business Analysis, Procurement, Process Mapping, Acceptance Criteria]
order: 4
color: teal
disclosure: This is an independent exercise using fictional records. It contains no employer specifications, data or measured results.
---

## Business context and problem

In this scenario, an accounts payable team reviews invoices against purchase orders. Reviewers currently open the invoice, find the order, compare the amounts and decide who should investigate exceptions. Email handoffs make it difficult to see which invoices are still waiting for an answer.

## Existing process

Receive invoice → locate purchase order → compare vendor, currency and total → resolve differences by email → record the decision.

## Requirements

- The reviewer can see the invoice and matching order values side by side.
- The system flags a missing order, a vendor or currency mismatch, and a total outside the approved tolerance.
- Every open exception has an owner and an unresolved or resolved status.
- A resolution records the reviewer, time and reason. Reviewers can return an item for correction without losing its history.

## Proposed solution and my contribution

I mapped the current process, drafted the requirements and compared a shared spreadsheet with a review queue. I chose a review queue for this exercise because it can preserve ownership and decision history in one place. The proposed flow is receive → match → flag → assign → resolve → record. An implementation would first confirm the tolerance rule with finance and validate permissions with the system owner.

## Acceptance scenarios

| Given | When | Then |
| --- | --- | --- |
| A matching order and invoice total within tolerance | A reviewer opens the item | The matched values and the tolerance used are visible |
| No order can be matched | The invoice enters the queue | The item is flagged, routed to a reviewer and kept open |
| A reviewer resolves a currency mismatch | They enter a reason and confirm | The decision, reviewer and timestamp appear in the history |

## Outcomes to measure

Track average review time, the age of open exceptions and the share of cases sent back for missing information. These are proposed measures for a pilot.
