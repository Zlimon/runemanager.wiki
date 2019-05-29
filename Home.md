# Welcome to the RuneManager-OSRS wiki!
## What is RuneManager?
RuneManager is a web application for managing your clan and clan members in RuneScape. The purpose of this application is to be able to have an overview of your clan, clan members and their statistics such as their levels and experience etc. Furthermore, you will be able to have a level of management on the website such as posting news, events or articles related to your clan. There will also be tracking of events in-game related to clan members such as achievements, rare drops and hiscores to make clan members able to compete with eachother via the web application. With this you will also be able to have an easy way to promote you clan both in-game and on the internet.

A few prerequisites are necassery, but the instructions below will guide you through everything you need to do.

## Prerequisites
**To install RuneManager it is expected to be familiar with Laravel and PHP development environments**
Applications such as:
* **Nginx** or **Apache**
* Any relational DBM systems supported by Laravel (**MySQL**, **PostgreSQL**, **SQLite** or **SQL Server**)

First of all you need to install and setup the following:
* **Composer**: [https://getcomposer.org](https://getcomposer.org)
* **Git**: [https://git-scm.com/downloads](https://git-scm.com/downloads)

## How to install RuneManager (with MySQL)
## Linux

### Step 0: Setting up and configuring the database
Log into the database root administrative account.

> mysql -u root -p

Create a new database for RuneManager called something you will remember.

> CREATE DATABASE runemanager;

Create a new user (can also be called something you will remember) that will be allowed to access this database.

> GRANT ALL ON runemanager.* TO 'runemanageruser'@'localhost' IDENTIFIED BY 'password';

Flush the privileges to notify the MySQL server of the changes.

> FLUSH PRIVILEGES;

Exit MySQL.

> EXIT;

### Step 1: Setting up the Laravel application
Create a directory which will hold the application.

> sudo mkdir -p /var/www/html/runemanager

Change the ownership of the newly created directory to your user, so that you will be able to work with the files inside without using sudo.

> sudo chown $USER:$USER /var/www/html/runemanager

Move to the new directory.

> cd /var/www/html/runemanager

Clone RuneManager via Git to the current folder.

> git clone https://github.com/Zlimon/RuneManager-OSRS.git .

Next, install the RuneManager dependencies with:

* Composer globally:
> composer install
* Composer locally:
> php composer.phar install

The somewhat lengthy output will show the installation progress for all project dependencies, and when succeded it will output this:

> Package manifest generated successfully.

Clean up the installation files.

> php artisan clear-compiled

### Step 2: Configure RuneManager environment
Copy the example environment file

> cp .env-example .env

And then edit the .env file with your favourite editor

> sudo nano .env

You will be presented different variables. Edit the following changes to the file:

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

Save the file and exit.

Populate the database with the necassery tables and relations

> php artisan migrate:fresh

If successful, this message should show:

> Migration table created successfully.

### Step 3: Configure Nginx
Change the group ownership of the storage and bootstrap/cache directories to www-data.

> sudo chgrp -R www-data storage bootstrap/cache

Then recursively grant all permissions, including write and execute, to the group.

> sudo chmod -R ug+rwx storage bootstrap/cache