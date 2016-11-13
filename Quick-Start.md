Welcome to the quick start guide.  This'll help you get up and running with OpenForum.

## Let's Get Started

#### Install and Setup Required Dependencies
First and foremost, assure that you have the required dependencies.  This includes **PHP 5+** and a running **MySQL server**.  Download PHP 5.5+ [here](http://php.net/downloads.php).

Now that you have all of the required dependencies, let's get this website up and running.

***

#### Clone or Download the Repository
Either clone or download this repository.  This can be done by installing it directly from this website or using
```
git clone https://github.com/zacharyvincze/OpenForum
```

***

#### Import the Database Schema
Next, we'll have to import the database schema into your database.  [This](https://ca.godaddy.com/help/import-sql-files-into-mysql-databases-6802) guide should help you out if you don't know how importing is done in phpMyAdmin.

***

#### Configure the Website
The configuration file is located in
```
resources/configuration/config.php.example
```
Copy and rename that file to `config.php`.  You can keep the `config.php.example` file as a template file for configuration if you want to.  The configuration file lets you change basic values such as the name of the forum, the description, enabling development mode and much more.

But for the quick start, there are four main configurations we'll have to mess around with.
- `HOST`
- `USER`
- `PASSWORD`
- and `DATABASE`

These are required for the forum to work properly.  As they connect to your database.

##### Define the Database Host
Define what IP address should be used to connect to your database.  It should be `127.0.0.1` if you are connecting to a local database.
```
define('HOST', '127.0.0.1')
```
##### Define the Database User and Password
Define both the username and password to log into your database with.  It is recommended that you don't use the root user as this could be a security issue.
```
define('USER', 'example_user')
define('PASSWORD', 'secure_password')
```
##### Define the Database
Define the database we'll be connecting to.
```
define('DATABASE', 'website_forum')
```

Great!  Now we should have our database connected to our forum just fine.

You can further configure the website by changing `EMAIL` and `EMAILPASS`.  This will be the email used to send confirmation emails to your users.

To ensure that `config.php` can't be accessed by other users on a unix-based host server, `chmod` the config file to change the permissions.

```
chmod 770 config.php
```

_Remember to keep `config.php` to yourself.  It contains sensitive information that could be used to access both your email and your database.  That's the main reason why it's kept out of the document root._

##### Define the Mode
Be sure to either enable or disable `DEVELOPMENT_MODE`. It is an important setting and can be vital to the setup of the forum.

When set to `TRUE`, it:
- Makes all users administrator for testing
- Disables email verification
- Enables error logging

If you are planning on contributing to the project, you probably want to enable development mode. If you are planning on using the forum software for other reasons, you may want to disable development mode by setting it to `FALSE`.

***

#### Host the Website
Now that everything is finished.  We can finally host our website to see if it works.  Since we already have PHP 5+ installed, we should be able to use PHP 5's built in web server.

First of all, make sure you're in the document root of the website.  It is currently `public_html`.  To host the server, you could use this php command.
```
php -S localhost:8000
```
This will host your server using the **localhost** on port **8000**.  Why port 8000?  I don't know, I just felt like it.  Also, for testing purposes, it's recommended to use a port other than 80.  This is the default port and can be vulnerable to bots if not properly secured.

Now that the website is hosted.  Open a browser of you choice and enter this as the URL.
```
http://localhost:8000
```
If everything's working fine.  Congratulations, you should see the forum up and running.