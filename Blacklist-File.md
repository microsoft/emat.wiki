**Blacklist file**


Entry included in this file will be filtered out from the Groups Calculation. This is usually useful if you have service account (like besadmin) or administrators that have permissions on all mailboxes and that will link all the mailboxes. Standard Exchange and Lync groups are filtered out by default.


The file will looks like (csv fomat to be placed in the ExportData folder):

    Identity
    Blacklist
    blacklist@contoso.com
    contoso\blacklist