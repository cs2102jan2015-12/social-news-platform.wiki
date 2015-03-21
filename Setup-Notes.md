# Setup Notes

## Initial configuration within Cloud9 (c9.io)

1. **Configure** your Git:
    1. `git config --global user.name "Your Name on Github"`
    1. `git config --global user.email "Your Email on Github"`  

1. **Clone the repository** to your `~/workspace` directory: `git clone https://github.com/cs2102jan2015-12/social-news-platform.git`.  

1. **Copy** `./application/config/config.sample.php` to `./application/config/config.php`.  

1. **Identify** your [MySQL configuration parameters](https://docs.c9.io/v1.0/docs/connecting-php-to-mysql#-step-3-get-the-credentials-you-ll-need-to-connect-to-the-database-from-php-in-terminal-):
    1. Run `mysql-ctl start` and `mysql-ctl cli` to **enter** the MySQL monitor.
    1. `mysql> SHOW VARIABLES WHERE Variable_name = 'hostname';`: **copy** the _value_, and exit the monitor.
    1. **Modify** `DB_HOST` and `DB_USER` in `./application/config/config.php` to be the _value_ and your _Cloud9 username_ respectively.  

1. **Source** the `.sql` files within `./_installation/`:
    1. **Enter** the MySQL monitor: `mysql-ctl cli`.
    1. **Source** any new `.sql` files:
        1. `mysql> source _installation/01-create-database.sql`
        1. `mysql> source _installation/02-create-tables.sql`

1. **Run** the _Apache httpd_ server, and ensure that there are no errors in the app's home page.

## Directory structure

- **`_installation/`**: `.sql` statements that need to be run manually are found here.
- **`application/`**
    - **`config/`**: `config.php` lives here.
    - **`controllers/`**
    - **`core/`**: `application.php` and `controller.php` - the app starts running from here.
    - **`libs/`**: Any external library files are to be placed here.
    - **`models/`**
    - **`views/`**
- **`public/`**: Front end files are found here.
    - **`css/`**
    - **`img/`**
    - **`js/`**

## Credits

[TINY](https://github.com/panique/tiny) for the bare bones PHP application.