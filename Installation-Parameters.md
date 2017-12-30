The following is a list of parameters set in each region that change the way the web site works or appears:

These are defined as constants or global variables in secrets.php:

DATABASE_DSN - Tells the code which server and database to go to. 
For example: mysql:dbname=mmstl;host=localhost

DATABASE_USER - The user name to log into the database, this is movemusr for all current instances.

DATABASE_PASSWORD - The database password for the user above. This is a randomly generated string, but of course it has to match what's in the database.

$csrf_salt - A randomly generated string of bytes that is used to construct every CSRF token and guarantee uniqueness and unpredictability. There is no set length this needs to be, my thought is that it should contain at least 128 bits of entropy, but there is little downside to having this be a very long string.

DEFAULT_ZIP - The initial zip code that is shown on the default page index.php.
DEFAULT_RANGE - The initial search radius (in miles) that is shown on index.php.

CONTACT_EMAIL - The email address that is displayed on the footer of most pages under "Contact".
