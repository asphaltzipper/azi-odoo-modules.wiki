Importing creates a new inventory header in draft state. Inventory lines are hidden at draft state, so you can't see the data. When clicking Start Inventory:

    The record advances to confirm state
    Any existing inventory lines for this header are deleted
    Any products with non-zero quantity on hand are added as inventory lines
    A value is set for the Theoretical Quantity field 

We can't work around the bug by simply changing the state to confirm, because the Theoretical Quantity remains zero. Theoretical Quantity is used to calculate the needed adjustment.

Possible fixes:

    Change the code in stock.inventory.prepare_inventory() to update Theoretical Quantity, rather than delete existing inventory lines (also change the view to show them when at draft state)
    Change the import method to advance the inventory header to the confirm state 