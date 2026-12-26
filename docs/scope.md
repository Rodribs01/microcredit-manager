# First version scope

## Roles

- **Loan officer:** registers customers and loan applications.
- **Supervisor:** approves or rejects applications.
- **Cashier:** records payments.

## Features

- [ ] JWT sign-in with role-based permissions
- [ ] Customer registration
- [ ] Loan application with amount, term and interest rate
- [ ] Approval, or rejection with a reason
- [ ] Installment plan generated on approval
- [ ] Payments recorded in a single transaction
- [ ] List of loans in arrears

## Business rules

These rules are defined for this project and do not represent any specific lender.

1. Installments are fixed, with interest on the outstanding balance. The last installment absorbs rounding differences.
2. A partial payment covers late fees first, then interest, then principal.
3. Late fees start after a three-day grace period, as a daily percentage of the overdue installment.
4. The user who registers an application cannot approve it.

## Second stage

- Upcoming and overdue installment notices through RabbitMQ
- Portfolio reports
