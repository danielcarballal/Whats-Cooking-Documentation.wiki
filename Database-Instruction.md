**How to Alter the Database**

To ssh into database, follow the next commands
```
ssh -Y <netID>@web.engr.illinois.edu
```
Enter the password as instructed.
```
sudo -i -u whatscooking
```
This will establish a connection with our project. Enter password again.
```
mysql -u <username> -p -h engr-cpanel-mysql.engr.illinois.edu
```
For username, use whatscoo_www with the password "kooks" if you want the permissions of an everyday user.
To use admin privileges, use the username whatscoo_admin. Since I am a cheap ass and this is a public repo, PM me for the password.

From there, you should be able to alter the data to your hearts desire.