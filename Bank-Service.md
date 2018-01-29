PaymentService:

void transferMoney(Account from, Account to, int howMuch)
## Version 0.1
Acceptance criteria:
1. transfer Money from first to second account
2. should throw IllegalArgumentException when not enough money on account (less than -500)
2a. Exception should contain text: "I'm very sorry, but you don't have enough money..."

## Version 0.2
Acceptance criteria:
1. I want to have different Currencies (on account and in transfer money method) transferMoney(Account,Account,Instrument)
2. Should throw IllegalArgumentException when currencies are incompatible

## Version 0.3
Acceptance criteria:
1. Should be possible to transfer money:
- from account in currency A
- moneyToTransfer defined in currency A
- to account in any currency
 Exchange service should be called to provide proper amounts.
2. When exchange service not set and payment is in different currencies, then NullPointerException should  be thrown.

## Version 0.3.1
Acceptance criteria:
- All transactions should be stored in some database.

## Version 0.4
Acceptance criteria:
1. Should be possible to transfer money:
- from account in currency A
- moneyToTransfer defined in currency B
- to account in any currency (C)
 Exchange service should be called to provide proper amounts.



