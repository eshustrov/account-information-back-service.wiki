Interface design is necessary for business to perform operations with clients' accounts. 

# Technical Requirements 

Account Information Back Service will allow for business to access and manipulate: 

* Account Number (in form 000-000-0000)
* Currency 
* Amount 

Operations to be performed with data types listed above are: 

1. Search for **Account Number** in the database and gain access to **Currency** and **Amount** of the account. 
2. Add and deduct founds from the **Amount**.
3. Modify **Currency**.
4. Delete **Account Number**, which will delete all of the other information. 
5. Block account from modifications, in case of law or agreement breach.

# Service Interface

* **OpenAccount**(string **Currency**): string **AccountNumber**

  Opens a new account in the specified currency. Provides the account number.

* **GetAccountBalance**(string **AccountNumber**): (decimal **Amount**, string **Currency**)

  Provides the account balance and currency by the account number.

Account Deposit
**AccountDeposit(String AccountNumber, double FundsAmount): double AccountBalance**

Account Withdrawal 
**AccountWithdrawal(String AccountNumber, double FundsAmount): double AccountBalance**

Funds transfer
**FundsTransfer(String AccountNumber1, String AccountNumber2, double FundsAmount): double AccountBalance1, double AccountBalance2**
 
Currency exchange
**CurrencyExchange(String AccountNumber1, String AccountNumber2, double FundsAmount): double AccountBalance1, double AccountBalance2, double ExchangeRate**