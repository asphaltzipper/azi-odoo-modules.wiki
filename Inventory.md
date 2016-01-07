The following applies to v8.  I haven't checked the functionality in v9.

Importing creates a new inventory header in draft state. Inventory lines are hidden at draft state, so you can't see the data. When clicking Start Inventory:

1. The record advances to confirm state
1. Any existing inventory lines for this header are deleted
1. Any products with non-zero quantity on hand are added as inventory lines
1. A value is set for the Theoretical Quantity field 

We can't work around the bug by simply changing the state to confirm, because the Theoretical Quantity remains zero. Theoretical Quantity is used to calculate the needed adjustment.

Possible fixes:

* Change the code in stock.inventory.prepare_inventory() to update Theoretical Quantity, rather than delete existing inventory lines (also change the view to show them when at draft state)
* Change the import method to advance the inventory header to the confirm state


Fix from URSA:
Choose "manually select products" after the import.  Then the lines should display.
