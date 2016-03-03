## Only one purchase UoM per product

The purchase unit of measure should be an attribute of product supplier, not of the product.

https://github.com/odoo/odoo/issues/9192



## Rounding is broken on unit conversions

1 foot = 12.01 inch

It seems we looked at this before.  It had the wrong order of operations.  It should be scaled, then rounded, not the other way around.

https://github.com/odoo/odoo/pull/8183


## Autopost Created Moves option removed

It doesn't exist anymore.  Just use the account_cancel module.

