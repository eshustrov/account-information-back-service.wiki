Interface design is necessary for business to perform operations with clients' accounts. 

# Technical Requirements 

Account Information Back Service will allow for business to access and manipulate: 

* Account Number (in form 000-000-0000)
* Currency 
* Amount 
* Address

Operations to be performed with data types listed above are: 

1. Search for **Account Number** in the database and gain access to **Currency** and **Amount** of the account. 
2. Add and deduct founds from the **Amount**.
3. Modify **Currency**.
4. Delete **Account Number**, which will delete all of the other information. 
5. Block account from modifications, in case of law or agreement breach. 
 
# Interface Operations

1. Input: **New Name**, **Currency**, **Address**
   Output: **New Account Number** 

1. Input: **Account Number**
   Output: **Account Holder**, **Currency**, **Account Balance**, **Address**

2. Input: **Account Holder's name**
   Output: **Account Number**, **Currency**, **Account Balance**, **Address**

3. Input: **Funds** Deposit/Withdrawal  
   Output: **New Account Balance**


 
