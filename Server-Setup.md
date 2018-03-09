## Technology Needed in order the Website to be set up and perform Effectively
Required software:
- Ubuntu Server 16.04
- SQLite3: 3.22.0
- Apache2: 2.2.34
- GIT: 2.16.2
- PHP: 7.1.14

## Steps required to implement website from GitHub to AWS instance 
- `sudo -s`
     - [Enter Password]
- `apt-get update`
- `apt-get install apache2 php7.0 php-sqlite3 git-core libapach2-mod-php7.0 openssh-server sqlite3 libsqlite3-dev`
- `git clone https://github.com/basis19/Cuttlefish_Portolio_Winter`
- `cd ./Cuttlefish_Portolio_Winter`
- `mv ./* /var/www/html/`
- `chown www-data:www-data /var/www`
- `chown www-data:www-data /var/www/html/img`
- `rm /var/www/html/index.html`
- `nano /etc/php/7.0/apache2/php.ini`
     - [add this to the file]
- `File_uploads = On`
     - [Press CTRL + o][Press CTRL + x]
- `nano /etc/apache2/apache2.conf`
     - [you need to change this]
- `<Directory /var/www/>  
        Options Indexes FollowSymLinks  
        AllowOverride None  
        Require all granted  
</Directory>`
     - [to this...]
- `<Directory /var/www/>  
        Options Indexes FollowSymLinks  
        AllowOverride All  
        Require all granted  
</Directory>`
- `service apache2 restart`
- Now we need to see the codes
- `sqlite3 /var/www/user.DB`
     - You will be in the sql mode now type this sql statement. Don’t forget the “;”
- `Select * form codes_tb;`
     - Save all the codes
- `.exit`
- `exit`
- `logout`
     - In the web browser fill out everything and use a code
     - The site is fully working now. Good job!!!