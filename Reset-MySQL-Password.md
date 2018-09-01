Have you forgotten your Mac OS X 'ROOT' password  and need to reset it?  Follow these 4 simple steps:

1.  Stop the mysqld server.  Typically this can be done by from 'System Prefrences' > MySQL > 'Stop MySQL Server'
[[https://github.com/silvermoon2006/documents/blob/master/mysql_server_status.png|alt=MySQL Server Status]]
2.  Start the server in safe mode with privilege bypass

     From a terminal:

     sudo /usr/local/mysql/bin/mysqld_safe --skip-grant-tables

3.  In a new terminal window:

     sudo /usr/local/mysql/bin/mysql -u root


For MySQL older than MySQL 5.7 use:

UPDATE mysql.user SET Password=PASSWORD('your-password') WHERE User='root';

For MySQL 5.7+ use:

USE mysql;

UPDATE mysql.user SET authentication_string=PASSWORD("your-password") WHERE User='root';

Refresh and quit:

FLUSH PRIVILEGES;  

\q.

4. Stop the safe mode server and start your regular server back. The new password should work now. Worked like a charm for me :)
To stop the safe mode use "Control + Z"




cd /usr/local/mysql/bin   
./mysql -u root -p  

SET PASSWORD FOR 'root'@'localhost' = PASSWORD('New-Password-here');  

ALTER USER 'root'@'localhost' PASSWORD EXPIRE NEVER;  

