I made changes to selectNearbyOrgResponses in MMDEV.
1) I changed a subquery to a temporary table in order to freeze the random number that is generated to order choices.  The purpose is for a choice to have a single sort order if the switch on the question calls for a random order. (randomize_order)
2) I made a second temporary table from the distance subquery. This made it possible to finally implement the feature that will default a choice to "selected" when the selected switch is not set, i.e. NULL.

I did some basic timing of the new procedure, it is about 10% slower but I do not notice any difference when using the site.  I used the larger volume on mmaz to test the performance.


Note there is a version called selectNearbyOrgResponsesBobWip in mmaz used for performance testing.