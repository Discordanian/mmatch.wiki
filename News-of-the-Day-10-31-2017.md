In MoveM I added:

ALTER TABLE org
add   UNIQUE KEY `UI_org_email` (`email_verified`)

ALTER TABLE org
add   UNIQUE KEY `UI_org_email_unvrfd` (`email_unverified`)

I am thinking I would rather explain a fail than get two of the same emails out there.