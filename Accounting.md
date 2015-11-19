## Anglo-Saxon Accounting

Module account_anglo_saxon is not present in v9.  The old account_anglo_saxon module was described as follows:

>This module will support the Anglo-Saxons accounting methodology by changing the accounting logic with stock transactions. The difference between the Anglo-Saxon accounting countries and the Rhine or also called Continental accounting countries is the moment of taking the Cost of Goods Sold versus Cost of Sales. Anglo-Saxons accounting does take the cost when sales invoice is created, Continental accounting will take the cost at the moment the goods are shipped. This module will add this functionality by using a interim account, to store the value of shipped goods and will contra book this interim account when the invoice is created to transfer this amount to the debtor or creditor account. Secondly, price differences between actual purchase price and fixed product standard price are booked on a separate account.

A draft roadmap document for v9 accounting states the following:

>The Storno module (putting negative values in debit and/or credit when reversing a journal entry) should be integrated by default.
>Both Storno and AngloSaxon should be in separated module AND they must be activated by company. This would allow to have multicompanies environment, some with storno accounting, others without.

In v9, there must be a setting that affects anglo-saxon accounting, without installing a module.  See this issue: https://github.com/odoo/odoo/issues/8576

