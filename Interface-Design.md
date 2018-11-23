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
 
# Interface Operations

1. Input: **Account Holder**, **Currency**
   Result: **New Account Number in the system**

2. Input: **Account Number**
   Result: **Balance**

3. Input: **Account Number**, **Amount for Withdrawal/Deposit**
   Result: **Updated Balance**

4. Input: **Account Number 1**, **Account Number 2**, **Currency Amount**
   Result: **Transfer of funds**, **Change in balance of accounts**

5. Input: **Account Number 1 in USD**, **Account Number 2 in EUR**, **Currency Amount**, **Exchange Rate**
   Result: **Conversion and Transfer of funds**, **Change in balance of accounts**

6. Input: **Account Number**, **Number of years**
   Result: **Account is closed for Number of years**

# Interface Operations 2.0

New account Operation
**OpenAccount(String Currency): String AccountNumber**

Account balance
**AccountBalance(String AccountNumber): double AccountBalance**

Account Deposit
**AccountDeposit(String AccountNumber, double FundsAmount): double AccountBalance**

Account Withdrawal 
**AccountWithdrawal(String AccountNumber, double FundsAmount): double AccountBalance**

Funds transfer
**FundsTransfer(String AccountNumber1, String AccountNumber2, double FundsAmount): double AccountBalance1, double AccountBalance2**
 
Currency exchange
**CurrencyExchange(String AccountNumber1, String AccountNumber2, double FundsAmount): double AccountBalance1, double AccountBalance2, double ExchangeRate**