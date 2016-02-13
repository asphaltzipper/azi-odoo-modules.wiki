## Overlapping regions

Two problems:

1. Team territories may overlap, based on the type of customer the teams service.  The current code doesn't allow overlapping regions.
1. There is no customer type field

Two solutions to problem 1:

1. drop constraints, and allow regions to overlap geographically
  * Customer type field many2many on either region or team (doesn't matter)
  * Add constraint to prevent overlapping jurisdiction
    * e.g. 2 teams for the same customer type and using geographically overlapping regions can not be allowed (otherwise, we can't reliably auto assign customers to teams)
1. keep constraints, and make regions many2many with crm.team
  * Customer type field many2many **on team**
  * Add constraint to prevent overlapping jurisdiction
    * e.g. 2 teams for the same customer type and using the same region can not be allowed