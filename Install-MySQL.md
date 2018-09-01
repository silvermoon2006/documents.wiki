## How to Install MySQL Server in MAC OSX

## Step 1: Go to MySQL site to download the installer  
https://dev.mysql.com/downloads/mysql/  
Then select the respective version to download, for our case we have downloaded "**MySQL Community Server 5.7.x**"
[[https://github.com/silvermoon2006/documents/blob/master/mysql_download_sight.png]]  

## Step 2: Download the DMG file  
Select the respective version and operating system, then download the DMG file.
[[https://github.com/silvermoon2006/documents/blob/master/mysql_download_page.png]]  

## Step 3: Install the DMG, and rember temporary password 
At the time of installation it will automatically generate a temporary password, please remember that temporary password or else you will not be able to connect to server in future.
[[https://github.com/silvermoon2006/documents/blob/master/mysql_temp_password.png]]

## Step 4: After the installation , restart your computer.
Generally by default the auto start option will be on so the server will be started when you will restart your computer, if it is not started then please go to  the  
apple menu-> System Preferences ->
[[https://github.com/silvermoon2006/documents/blob/master/system_preferences.png]]

You will see MySQL icon at the bottom of the window, click on that, it will open the mysql server status window, If the server is not running click on Start server button to start the server.  

[[https://github.com/silvermoon2006/documents/blob/master/mysql_server_status.png]]


## Step 5: Update the password, its important  

  a) Open the terminal and use below commands  
  b) cd /usr/local/mysql/bin  
  c) ./mysql -u root -p  
  d) Enter the temporary password which was generated at the time of mysql server installion, please refer the above screenshot.  
  e) SET PASSWORD FOR 'root'@'localhost' = PASSWORD('New-Password-here');  
  f) ALTER USER 'root'@'localhost' PASSWORD EXPIRE NEVER;  
  g) \q.

[[https://github.com/silvermoon2006/documents/blob/master/reset_mysql_password.png]]  

How to install mysql in mac osx and reset its temporary password.  
[You Tube Video Link](https://www.youtube.com/watch?v=4C9mPsLzwRo)
