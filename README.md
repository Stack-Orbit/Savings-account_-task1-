This is a program written on solidity version of 0.8.2
1. we first created a contract class names SavingsBank
2. Deposit - here as like in bank everyone can send money in our account without knowing our pin, just with account number. here we just added a require(if else condition) to check if the sender has amount greater than or equal the amount what he wants to send to someone, else we will pop "Deposit amount must be greater than zero"
3. in get balance we added no conditions a anyone should be able to see their own balance
4. withdraw - Only owner should be allowed to withdraw the amount from his account and not anyone else. hence here we check if msg sender is owner, and next also we add another condition to check if owner has amount greater than or equal the amount what he wants to withdraw.

this is how ownership here works !