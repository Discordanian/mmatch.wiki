Added:
CREATE UNIQUE INDEX `ix_org_email_unique` ON  `org` (`email_verified`,
  `email_unverified`);

Frustration:
I want to have an SP call the existing selectNearbyOrgResponses and IF
- For a question, and choice found in the call to the SP
there exists an org that is in the set of orgs returned by the SP
with a null response to that choice and
that choice is associated with a question where the null_selection_flag = 'Keep'
then add (union) to the data returned from the SP a row for that org as if they had selected it.

I was unable to get the SP to work; I did learn that SP can call another SP. The problem may be with SQL Workbench based on some posts I read online. See: https://stackoverflow.com/questions/1113579/mysql-stored-procedure-out-parameter/47256712#47256712

As a part of the above change, we might explore materializing the zip code distances to see if that would improve response time especially when a large number of zips are associated to an org.

