## Accounting

We require detailed financial reporting by department, sales region, product family, etc.


### Configuration

IntuitiveERP Account Structure:

* TYPE: Operating Expense
  * GROUP: Administration & Finance
    * SUBGROUP: Auto Expense
      * ACCOUNT: Auto Reg/Insurance | CEO
  * GROUP: Sales Travel
    * SUBGROUP: Auto Reg/Insurance
    * ACCOUNT: Auto Reg/Insurance | BU20
  * GROUP: Marketing Exp & Trade Show - Nat'l
    * SUBGROUP: Auto Expense
    * ACCOUNT: Auto Reg/Insurance | Marketing

For v8, I proposed the following structure:

* General Accounts:
  * TYPE: Expense
    * ACCOUNT: Operating Expense (view type)
      * ACCOUNT: Auto Expense (standard type)
* Analytic Accounts:
  * Department
    * Admin
    * Finance
    * CEO
    * Sales
      * Outside
      * Inside
      * Admin
    * Marketing
    * ...
  * Region
    * BU01
    * ...
    * BU20
  * Auto Expense
    * Auto Reg/Insurance
    * Auto Other
    * Auto Repair & Maint

Transactions would then be assigned to a general account, and to a combination of various analytic accounts (using module account_analytic_plans).  For example:

Vehicle registration for the outside salesman in sales region BU01 would be recorded as follows:
* general account
  * Auto Expense
* analytic accounts
  * Department -> Sales -> Outside (100%)
  * Region -> BU01 (100%)
  * Auto Expense -> Auto Reg/Insurance (100%)

In v9, there is no hierarchy among accounts.  We are to use tags to group accounts.

In v9, there is no module account_analytic_plans.  I need to search for a replacement, or upgrade it.


### Customization

In v8, we were planning to create a custom report that combines general accounts and analytic accounts.

The v8 Analytic Entries Analysis report counts transactions multiple times, and calculates wrong totals.

For v8, one approach would be to group the report by Analytic Plan (the combination of multiple analytic accounts), rather than grouping by individual analytic accounts.  That way, the transactions only get counted once.


### Testing and Evaluation
* Import 2 months of financial data from Intuitive
* Create sample P&L and BS statements for review
