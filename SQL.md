<p>DB Dump: <code>mysqldump -uroot -prootroot db_name > ~/Downloads/db_dump.sql</code></p>
<p>DB Import: <code>mysql -uroot -prootroot -h localhost db_name < db_dump.sql</code></p>
<p>В файл <code>/etc/phpmyadmin/config.inc.php</code> добавить <code>$cfg['SendErrorReports'] = 'never';</code></p>