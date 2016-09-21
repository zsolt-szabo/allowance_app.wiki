## kidallowance.net
 Helping parents track allowances since 2016!

This application was inspired by tracking issues with my children's allowances
This first iteration is functional enough to get started tracking.  There are some future 
improvement ideas which I will list, but will hold off implementing until further feedback is taken.

Design/Architectural improvement list:
* Interface improvements using material-ui architecture
* Move to a Restful infrastructure which html pages call to retrieve data
* Restful infrastructure will lend itself quickly implementing an Android Application
* Move from SQLite to postgress or another more scaleable db system
* Add ability for parents to add interest payouts on selected accounts (This has been proven to motivate children to save rather than just spend).
* Ability for user to dump their data into a spreadsheet
* ~~Add daily chron job script for updating allowances so payout date is done~~ Completed.
* Add second parent login
* Add ability to split allowance by dollar amounts as well as percentages.

Functionality improvement list:
* Interest accrual capabilities on sub accounts
* Allow comments to be amended on the ledger.


