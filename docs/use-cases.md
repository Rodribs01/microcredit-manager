# Use cases

![Use cases available to the loan officer, the supervisor, the cashier and the administrator](diagrams/use-cases.drawio.png)

Every use case requires a signed-in user.

## Approve application

**Actor:** supervisor
**Starts with:** a pending application registered by another user

1. The supervisor opens the application.
2. The supervisor confirms or changes the amount and term.
3. The system shows the resulting installment plan.
4. The supervisor approves.
5. The system creates the loan and its installments.

**Exceptions**

- The supervisor registered the application: the system does not allow the review.
- Someone else already reviewed it: the system shows the current status.

## Record payment

**Actor:** cashier
**Starts with:** an active loan

1. The cashier finds the loan.
2. The system shows the overdue installments, late fees and balance.
3. The cashier enters the amount received.
4. The system covers late fees, then interest, then principal, from the oldest installment.
5. The system records the payment and shows the new balance.

**Exceptions**

- The amount is greater than the total debt: the system rejects it.
- The payment covers the whole debt: the system marks the loan as paid off.

## Void payment

**Actor:** supervisor
**Starts with:** the latest payment of a loan that is not voided

1. The supervisor opens the payment and writes a reason.
2. The system marks the payment as voided and keeps it in the history.
3. The system recalculates the balance and reopens the loan if it was paid off.

## Create user

**Actor:** administrator

1. The administrator enters the name, email and role.
2. The system creates the account and shows a temporary password once.
3. The administrator gives the password to the user.
4. The user signs in and sets a new password.

**Exceptions**

- The email is already in use: the system shows which account has it.

## Manage user access

**Actor:** administrator
**Starts with:** an existing user

The administrator changes the role, resets the password, or deactivates and activates the account.

**Exceptions**

- The administrator tries to deactivate their own account or the only active administrator: the system does not allow it.
