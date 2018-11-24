Interface design is necessary for business to perform operations with clients' accounts. 

# Technical Requirements 

Account Information Back Service will allow for business to access and manipulate: 

* Account Number (in form 000-000-0000)
* Currency 
* Amount 

Operations to be performed with data types listed above are: 

* Open a new account in a specific currency.
* Provides an account balance and currency.
* Deposit funds to an account in the account currency.
* Withdraw funds from an account in the account currency.
* Close an account.

# Service Interface

* **OpenAccount**(string **Currency**): string **AccountNumber**

  Opens a new account in the specified currency. Provides the account number.

* **GetAccountBalance**(string **AccountNumber**): (decimal **Amount**, string **Currency**)

  Provides the account balance and currency by the account number.

* **DepositToAccount**(string **AccountNumber**, decimal **Amount**): decimal **Amount**

  Deposits funds to an account in the account currency. Provides new account balance.

* **WithdrawFromAccount**(string **AccountNumber**, decimal **Amount**): decimal **Amount**

  Withdraws funds from an account in the account currency. Provides new account balance.

* **CloseAccount**(string **AccountNumber**): (decimal **Amount**, string **Currency**)

  Closes an account. Provides the final account balance.
