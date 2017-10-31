In MoveM I added:

ALTER TABLE app_user  add UNIQUE KEY UI_org_email_unvrfd (email_unverified)


alter table app_user add UNIQUE key UI_app_user (email_verified)


I am thinking I would rather explain a fail than get two of the same emails out there.

ALSO:

drop table CUSTOMER_SESSION

PROMOTED Stored procedure selectNearbyOrgResponses to MMAZ for further testing.

Corrected join and order.