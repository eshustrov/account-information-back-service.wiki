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

* **AddToAccount**(string **AccountNumber**, decimal **Amount**, string **Currency**): (decimal **Amount**, string **C

  Deposits funds to an account in the account currency. Provides updated account balance. 

* **DeductFromAccount**(string **AccountNumber**, decimal **Amount**, string **Currency**): 

  Withdraws funds from an account in the account currency. Provides updated account balance. 

* **CloseAccount**(string **AccountNumber**, integer **Timing**)

  Closes an account for a provided time. 
