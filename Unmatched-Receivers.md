Our 20100 account (interim received account) gets credited when product is received, and debited when a vendor bill is entered for the received product. Alternatively, it gets debited when product is returned to the vendor, and credited when a refund to a vendor bill is entered. This is a liability account, listed on the Balance Sheet financial statement. Our auditors require backup documentation for the balance in this account.

What we need is a report that shows the product details contributing to the balance in that account, for any date in the past. The report should have the following columns:

* part number
* part name
* purchase order number
* accounting date
* received quantity
* billed quantity
* not-billed quantity (received qty – billed qty)
* unit price
* extended price (unit price * not-billed qty)

A report with this information is difficult to get because there is no direct linkage between stock moves, purchase order lines, and vendor bill lines.

The stock move contains the unit price, the received date, and the received quantity.

The vendor bill line contains the billed date, and a link to the PO line.

But, I can’t find a consistent linkage between the PO line and the stock move. It may be possible to make the linkage through the Procurement Group object, but I’m not sure how consistent or reliable that will be.

Beware that the GL posting dates can be altered by the user, so they may not match the stock move dates. Ideally, the report would gather data by linking account move lines (GL entry lines) to the stock move and the vendor bill. We could link vendor bills to stock move lines, but I cannot see any way to link stock moves with account move lines.



If there are multiple bills for a single PO line, then we will have multiple account move lines that debit the interim received account.  Usually, in this case, there will also be multiple account move lines that credit the interim received account.  The product for a particular PO line is not always received all at once.  It is common to received multiple deliveries, and multiple bills for a given PO line.

We want the rows to group by product and purchase order, and sum the accounting transactions up to the user specified date. The account move line has a quantity field, as well as a cost (titled balance) field. Sum these to get the line balances for a given PO/product.

The dates that really matter are those on the account move line.



In version 12, stock moves and account move lines are linked!

I'm not sure why this module exists.  The functionality appears to be in core Odoo.  https://github.com/OCA/stock-logistics-warehouse/tree/12.0/account_move_line_stock_info
