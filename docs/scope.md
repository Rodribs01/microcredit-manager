# First version scope

## Roles

- **Loan officer:** registers customers and loan applications.
- **Supervisor:** approves or rejects applications and voids payments.
- **Cashier:** records payments.
- **Administrator:** creates users and manages their access. Does not work with customers or loans.

## Features

- [ ] JWT sign-in with role-based permissions
- [ ] Sign-out after a period without activity
- [ ] User accounts: create, change role, reset password, deactivate
- [ ] Customer registration
- [ ] Loan application with amount, term and interest rate
- [ ] Approval, or rejection with a reason
- [ ] Installment plan generated on approval
- [ ] Payments recorded in a single transaction
- [ ] Payment voiding with a reason
- [ ] List of loans in arrears

## Business rules

These rules are defined for this project and do not represent any specific lender.

1. Installments are fixed, with interest on the outstanding balance. The last installment absorbs rounding differences.
2. A partial payment covers late fees first, then interest, then principal.
3. Late fees start after a three-day grace period, as a daily percentage of the unpaid principal and interest of the installment.
4. The user who registers an application cannot review it.
5. The supervisor may approve an amount or term different from the one requested.
6. Payments are never deleted. A wrong payment is voided with a reason, starting from the latest one.
7. A rejected application cannot be reopened. The loan officer registers a new one.
8. Only an administrator creates users. The user replaces the temporary password at the first sign-in.
9. Users are deactivated, never deleted. There is always at least one active administrator.

## Second stage

- Upcoming and overdue installment notices through RabbitMQ
- Portfolio reports
