## Modules

module prerequisites:

* account_accountant
* azi_install
* l10n_us_administrative

## Configuration

* Accounting
  * Account Type:
    * Configure types in l10n_us_azi
    * No longer accessible through the interface... custom account_type_active module is now obsolete
    * In v8, we needed to clean up duplicated types.  V9 is cleaner, so we will simply reference the existing types.
  * Account Chart Template:
    * l10n_us is now empty, and imports only l10n_generic_coa
    * We should start fresh from the l10n_generic_coa module to create the l10n_us_azi module


## Data Import

script run order:

1. VEN.py
1. CUSTOMER.py
1. import_product-category.py
1. import_product.py
1. import_product-vendor.py
1. product_image.py
1. prt_partstruct.py
1. import_sale-order.py
