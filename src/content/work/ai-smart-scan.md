---
title: AI Smart Scan for invoice review
kicker: Product engineering · Document AI
summary: Invoice extraction and mismatch review in Penny Software's Bill module.
organization: penny.
period: '2026'
focus: AI full-stack delivery
tags: [Angular, NestJS, TypeScript, Python, REST APIs, Document AI]
stats:
  - value: Shipped
    label: Available in a live procurement SaaS product
order: 1
color: teal
disclosure: No customer data, internal screenshots or employer-owned code are included.
---

## The problem

The Bill module holds payment details, while the invoice arrives as an uploaded document. Users need to spot differences between the invoice and the bill already stored in the system.

## My role

I shipped **AI Smart Scan** for the Bill module at Penny Software. I connected the Angular interface and NestJS APIs to a separate Python AI service through REST APIs. I also contributed to testing and releases.

## The design and its trade-offs

The service extracts invoice values and returns them to the Bill workflow. The interface helps users compare them with the stored bill data. Extraction speeds up the comparison, and the user can review visible differences before acting.

## Validation and outcome

The check this feature supports is whether an extracted invoice value matches the corresponding bill value. Smart Scan shipped in the live procurement product, where users can make that comparison within the existing Bill workflow.
