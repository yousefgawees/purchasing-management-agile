# Purchasing Management System: Agile Planning

Agile analysis and planning for a system that would replace paper-based purchasing across the 150 institutions of a fictional county education department. The plan covers budgets, purchase orders, suppliers, invoices and payments.

This is a **planning project**. It contains no application code, and no sprint has been executed. Built individually for a university Agile Software Development course.

## The problem

In the case study, budgets, orders, delivery notes and invoices live in separate books and files. Staff check balances by hand, search old orders by broad product codes, and match invoices manually. The proposed system links these records so that spending is visible before it is approved.

## What was produced

- [4 personas](docs/personas.md) covering the requester, approver, purchasing adviser and accounts roles
- [20 user stories](docs/user-stories.md) with acceptance criteria and test cases
- A prioritised and estimated backlog, checked against INVEST
- A three-sprint plan ordered by dependency

## Epics

| Epic | Scope | Stories |
| --- | --- | --- |
| Budget Management | Requests, review, allocation, remaining balance | US-01 to US-05 |
| Purchase Order Management | Create, submit, approve, reject, track, cancel | US-06 to US-11 |
| Supplier and Product Management | Catalogue, search, price comparison, offers | US-12 to US-16 |
| Invoice and Payment Management | Record, verify, pay, monitor | US-17 to US-20 |

## Sprint plan

| Sprint | Goal | Stories | Points |
| --- | --- | --- | --- |
| 1 | Manage budgets and explore suppliers | US-01 to US-05, US-12 to US-16 | 36 |
| 2 | Create, approve and track purchase orders | US-06 to US-11 | 24 |
| 3 | Record, verify and pay invoices | US-17 to US-20 | 18 |
| **Total** | | **20** | **78** |

Budgets and supplier data come first because orders depend on them, and invoices come last because they are matched to orders.

![Planned burn-down](assets/burndown_planned.png)

The burn-down shows the plan, not actual progress.

## Known gaps

The case study also describes delivery-note checking and monthly expenditure reports. No story covers these directly yet.

## Tools and methods

Trello, Scrum, MoSCoW prioritisation, Fibonacci story points, INVEST, personas.

## How to use

There is nothing to install or run. Start with the [personas](docs/personas.md), then read the [user stories](docs/user-stories.md).
