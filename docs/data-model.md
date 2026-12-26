# Data model

Database for the first version.

![Tables and relationships: customers submit loan applications, an approved application becomes a loan, and payments are allocated to installments](diagrams/data-model.drawio.png)

## Values

| Field | Values |
|---|---|
| `User.Role` | LoanOfficer, Supervisor, Cashier, Administrator |
| `LoanApplication.Status` | Pending, Approved, Rejected |
| `Loan.Status` | Active, PaidOff |

Money uses `decimal(18,2)` and rates use `decimal(9,6)`.

## Rules enforced by the database

- One account per email: unique `User.Email`.
- One loan per application: unique `Loan.LoanApplicationId`.
- One installment number per loan: unique `(LoanId, Number)`.
- One allocation per payment and installment: unique `(PaymentId, InstallmentId)`.
- Nobody reviews their own application: check `ReviewedByUserId <> RegisteredByUserId`.
- Void fields are all empty or all filled.
- Amounts and terms are greater than zero; allocation parts are never negative.
- Foreign keys do not cascade deletes. Financial records are kept.

## Rules enforced by the application

- A loan is created only from an approved application, together with its installments, in one transaction.
- `Loan` stores the approved terms, which may differ from the requested ones.
- The principal of all installments adds up to `Loan.Principal`.
- The allocations of a payment add up to `Payment.Amount`.
- A payment only covers installments of its own loan.
- Only the latest payment of a loan that is not voided can be voided. Voiding reopens a loan that was paid off.
- A user with `MustChangePassword` can only set a new password. New accounts and password resets turn it on.
- The last active administrator cannot be deactivated or lose the role.
- Users are deactivated, not deleted, so past records keep their author.

## Calculated, not stored

- Outstanding balance and paid amounts, from the allocations of payments that are not voided.
- Overdue status and accrued late fees, from the due date, the grace period and the unpaid principal and interest of each day.
