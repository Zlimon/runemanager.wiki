## What is RuneManager?
RuneManager is a web application for managing your clan and clan members in RuneScape. The purpose of this application is to be able to have an overview of your clan, clan members and their statistics such as their levels and experience etc. Furthermore, you will be able to have a level of management on the website such as posting news, events or articles related to your clan. There will also be tracking of events in-game related to clan members such as achievements, rare drops and hiscores to make clan members able to compete with eachother via the web application. With this you will also be able to have an easy way to promote you clan both in-game and on the internet.

A few prerequisites are necassery, but the instructions below will guide you through everything you need to do.

## Prerequisites
These applications must be set up properly:
* **Nginx** or **Apache**
* **PHP** version ≥ **7.1.3**
* Any relational DBMS supported by Laravel (**MySQL**, **PostgreSQL**, **SQLite** or **SQL Server**)

You will also need to install and setup the following:
* **Composer**: [https://getcomposer.org](https://getcomposer.org)
* **Git**: [https://git-scm.com/downloads](https://git-scm.com/downloads)

## How to install RuneManager (Linux) (MySQL) (Nginx)
### Step 0: Setting up and configuring the database
Log into the database root administrative account.
```sh
mysql -u root -p
```
Create a new database for RuneManager.
```sh
CREATE DATABASE <name of database>;
```
Create a new user that will be allowed to access this database.
```sh
GRANT ALL ON <name of database>.* TO '<database user>'@'localhost' IDENTIFIED BY '<database user password>';
```
Flush the privileges to notify the MySQL server of the changes.
```sh
FLUSH PRIVILEGES;
```
Exit MySQL.
```sh
EXIT;
```

### Step 1: Setting up the Laravel application
Create a directory which will hold the application.
```sh
sudo mkdir -p /var/www/html/runemanager
```
Change the ownership of the newly created directory to your current user, so that you will be able to work with the files inside without using sudo.
```sh
sudo chown $USER:$USER /var/www/html/runemanager
```
Move to the new directory.
```sh
cd /var/www/html/runemanager
```
Clone RuneManager via Git to the current folder.
```sh
git clone https://github.com/Zlimon/RuneManager-OSRS.git .
```
Next, install the RuneManager dependencies with:
**Composer globally**:
```sh
composer install
```
**Composer locally**:
```sh
php composer.phar install
```
The somewhat lengthy output will show the installation progress for all project dependencies, and when succeded it will output this:
```sh
Package manifest generated successfully.
```
Clean up the installation files.
```sh
php artisan clear-compiled
```

### Step 2: Configure RuneManager environment
Copy the example environment file
```sh
cp .env-example .env
```
And then edit the .env file with your favourite editor
```sh
sudo nano .env
```
You will be presented different environment variables. Edit the following changes to the file:
`APP_NAME=<name of your clan>`
`APP_ENV=production`
`APP_KEY=`
`APP_DEBUG=false`
`APP_URL=http://<URL to your web server>`

`DB_CONNECTION=mysql`
`DB_HOST=127.0.0.1`
`DB_PORT=3306`
`DB_DATABASE=<name of database>`
`DB_USERNAME=<database user>`
`DB_PASSWORD=<database user password>`
`. . . `

Save the file and exit.

Generate an encryption key for the application.
```sh
php artisan key:generate
```
Create a symbolic link to the storage folder (this is where newspost images are stored).
```sh
php artisan storage:link
```

Navigate to the ../public/storage folder and place any image of your own choice called default.png. This is the default newspost image if no other image is applied.

Populate the database with the necassery tables and relations
```sh
php artisan migrate:fresh
```
If successful, this message should show:
```sh
Migration table created successfully.
```
Finally, create a crontab job schedule so the hiscores on the website are regularly updated
```sh
crontab -e
```
Fill in this at the end of the file:
`* * * * * php /var/www/runemanager/artisan schedule:run`
This is a hourly schedule. If you want to change the schedule, you can read more about this here.

Save the file and exit.

### Step 3: Configure Nginx
Change the group ownership of the storage and bootstrap/cache directories to www-data.
```sh
sudo chgrp -R www-data storage bootstrap/cache
```
Then recursively grant all permissions, including write and execute, to the group.
```sh
sudo chmod -R ug+rwx storage bootstrap/cache
```
When permissions are set, you will have to set up the Nginx configurations. First create your own copy of the default configuration (replace example.com with your own domain name).
```sh
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com
```
Edit the newly copied configuration file with your favourite editor.
```sh
sudo nano /etc/nginx/sites-available/example.com
```
Make the following changes:
```sh
server {
    listen 80;
    listen [::]:80;

    . . .

    root /var/www/html/runemanager/public;
    index index.php index.html index.htm index.nginx-debian.html;

    server_name example.com www.example.com;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    . . .
}
```

Save and exit.

Enable the new configuration file by creating a symbolic link from this file to the sites-enabled directory.
```sh
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```
And finally reload Nginx to apply the changes.
```sh
sudo systemctl reload nginx
```

Your RuneManager application should now be set up!