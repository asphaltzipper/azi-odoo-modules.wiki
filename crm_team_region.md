## Overlapping regions

Two problems:

1. Team territories may overlap, based on the type of customer the teams service.  The current code doesn't allow overlapping regions.
1. There is no customer type field

Two solutions to problem 1:

1. drop constraints, and allow regions to overlap
1. keep constraints, and make regions many2many with crm.team