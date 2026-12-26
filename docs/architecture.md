# Architecture

## Context

![Loan officer, supervisor, cashier and administrator using Microcredit Manager](diagrams/c4-context.drawio.png)

The first version has no external systems. Customers do not sign in.

## Containers

![Angular web application calling an ASP.NET Core API that uses a SQL Server database](diagrams/c4-containers.drawio.png)

The API checks every permission. The web application only hides what a role cannot use.

## Sessions

The API issues a JWT that lasts 15 minutes. The web application renews it while the person is working, and the API checks that the account is still active on each renewal. Without activity the token expires and the person signs in again. Sessions are not stored in the database.

The first administrator is created when the database is set up.

## Record a payment

![Sequence to record a payment, including the case where the amount exceeds the debt](diagrams/sequence-record-payment.drawio.png)

Locking the loan stops two simultaneous payments from covering the same debt.
