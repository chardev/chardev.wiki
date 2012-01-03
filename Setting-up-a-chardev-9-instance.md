# Setting up a chardev 9 instance

## Prerequisites:
- Running web server with PHP 5 support
- Running mySQL database server, user: root, no pw for localhost
- Contents of the chardev 9 and tools folder of the chardev repository

## Create the databases and tables

```none
mysql -uroot < database/schemas/chardev.sql  
mysql -uroot < database/schemas/chardev_cataclysm.sql  
mysql -uroot < database/schemas/chardev_cataclysm_locale.sql  
mysql -uroot < database/schemas/chardev_cataclysm_static.sql  
mysql -uroot < database/schemas/chardev_user.sql
```

## Populate the database

### Enchants and item random enchantments

```none
mysql -uroot < database/dumps/chardev_cataclysm_static.sql
```

### Data from game files

Run the program UpdateChardevDB.java contained in the CJT (Chardev Java Tools). (see: [Populate the database using CJT ](https://github.com/chardev/chardev/wiki/Populate-the-database-using-CJT))

## Compiling JavaScript files

Compile all Javascript source files into one minified file.
```none
website> make
```

## Setting up the web site

Configure your web server to use the website folder or link the website folder into the web servers htdocs folder. If everything worked you'd be able to access your locale chardev instance.