Find the section below that best fits what you intend to host the server with.

## For Webserver Hosts ##
This is for things like 000webhost, or anything else that supports PHP and offers a MySQL database.
(Note that some webhosts may end up blocking connections from GD which will prevent it from working)
1) Download the latest server files [from here](https://github.com/Kiwi-i/GD-Private-Server/releases/latest)
2) Upload the files you downloaded onto your webserver via FTP or a provided file manager.
3) Make sure that all the files are in a directory called 'database' right off the root (eg. example.com/database/dashboard should be how you access the dashboard)
4) Import database.sql into your MySQL/MariaDB database.
5) Edit the connection info in /config/connection.php (Set server to localhost if there is no address given by your provider).
6) Edit the links in GeometryDash.exe to make a client that accesses your server. [Refer Here](https://github.com/Kiwi-i/GD-Private-Server/wiki/Creating-clients-for-Windows,-IOS,-and-Android).

## For VPSs or Dedicated Servers ##
**YOU MUST HAVE KNOWLEDGE OF RUNNING WEBSERVERS. A GUIDE FOR INSTALLING NGINX, APACHE, OR SOME OTHER FORM OF WEBSERVER WILL NOT BE INCLUDED**
1) Download the latest server files [from here](https://github.com/Kiwi-i/GD-Private-Server/releases/latest)
2) Login to your VPS via SSH or any provided shell access.
3) Create a FTP server or use SFTP to upload the files.
4) Make sure that all the files are in a directory called 'database' right off the root (eg. example.com/database/dashboard should be how you access the dashboard)
5) Set up or run a local MySQL/MariaDB database on the server, or a remote database.
6) Import database.sql into the database.
7) Edit the connection info in /config/connection.php (Set server to localhost if you're hosting the SQL database on your VPS).
8) Edit the links in GeometryDash.exe to make a client that accesses your server. [Refer Here](https://github.com/Kiwi-i/GD-Private-Server/wiki/Creating-clients-for-Windows,-IOS,-and-Android).
***
If you have any problems, feel free to write them in the ["Discussions"](https://github.com/Kiwi-i/GD-Private-Server/discussions) tab