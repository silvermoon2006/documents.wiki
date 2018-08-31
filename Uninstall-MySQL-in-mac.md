## To uninstall MySQL and completely remove it (including all databases) from your Mac do the following:

    Open a terminal window
    Use mysqldump to backup your databases to text files!

##    1. Stop the database server

Go to Apple Menu -> System Prefernces -> Select MySQL
If the MySQL is already running stop it by "Stop MySQL server" 
OR by using the following command from the terminal.
```bash
   cd /usr/local/mysql/bin
./mysqladmin -u root shutdown

```

##    2. Remove MYSQLCOM=-YES- from hostconfig file

```bash
    edit /etc/hostconfig and remove the line MYSQLCOM=-YES-
```

##    3. Execute the following commands from the terminal

```bash
    sudo rm /usr/local/mysql
    sudo rm -rf /usr/local/mysql*
    sudo rm -rf /Library/StartupItems/MySQLCOM
    sudo rm -rf /Library/PreferencePanes/My*
    rm -rf ~/Library/PreferencePanes/My*
    sudo rm -rf /Library/Receipts/mysql*
    sudo rm -rf /Library/Receipts/MySQL*
    sudo rm -rf /private/var/db/receipts/*mysql*
```
