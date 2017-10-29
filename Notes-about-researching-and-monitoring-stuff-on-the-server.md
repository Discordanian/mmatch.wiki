Just a few notes here:

Web logs are located in:
 /var/log/httpd/*
Since adding the virtual hosts, the http_access.log contains the access log.

PHP logs are located in:
 /var/log/php-fpm/www-error.log

Session data files are:
/var/lib/session/sess_*

Database files are:
/var/lib/mysql

Database general query log is:
/var/log/mysqld-general.log

Turn general query logging on with:
SET GLOBAL GENERAL_LOG = 1;
(Don't leave it on, though, it logs a lot of information.)


Logs of sendmail (outgoing emails) are in /var/log/maillog

