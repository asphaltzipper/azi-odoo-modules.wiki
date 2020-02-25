## Accounting

Accounting configuration, customization, and behavior can be found [here](Accounting)


## Manufacturing

We have 3 main issues with MRP:

* [Low-Level-Code](Low-Level-Code)
* [MRP Timing](MRP Timing)
  * Need timing buckets
  * Need to not create MOs and RFQs

And, a few minor issues:
* Pegging
  * Possibly provided by procurement_plan_mrp
* Master Schedule
  * Use MOs for now
    * A better (custom) calendar view would be helpful
  * Maybe find a simple module that manages procurement orders like master schedule entries


## Purchasing

* Blanket purchase orders
  * No core module... maybe it can be done [manually?](https://www.odoo.com/forum/help-1/question/blanket-po-is-it-possible-1366)
  * There is an [OCA module](https://github.com/OCA/purchase-workflow/tree/9.0/purchase_order_type)
    * purchase_partial_invoicing
    * purchase_partner_invoice_method
* Bin/Kanban Ordering;
  * Create procurement requests (like the Procurement Request on the product form) by scanning barcodes from all bins on the to-be-ordered shelf
  * There used to be a purchase_request module... now provided by Procurement Request button?
  * https://github.com/Mwatchorn26/purchase_request
  * Probably need a custom module to group and manage procurements from bin scans
* Subscriptions
  * For example: Bulk weld gasses
  * Sometimes a 3 year contract
  * Need to generate purchase orders, and tie them to the contract/subscription
* [Unmatched Receivers](Unmatched-Receivers)


## Modules

 - account_accountant
 - mrp
 - mrp_operations
 - product_extended
 - sale_order_dates
 - delivery
 - stock_dropshipping
 - product_margin
 - sale_margin
 - account_analytic_default
 - account_cancel
 - account_check_writing
 - calendar
 - document 


## Installation

* Requirements and procedures can be found [here](Installation)
