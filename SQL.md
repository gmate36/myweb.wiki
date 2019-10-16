DB Dump: `mysqldump -uroot -prootroot db_name > ~/Downloads/db_dump.sql`
DB Import: `mysql -uroot -prootroot -h localhost db_name < db_dump.sql`