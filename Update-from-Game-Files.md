### Required Tools: 
* MPQ Editor (e.g. [MPQEditor](http://www.zezula.net/en/mpq/download.html))
* Hex Editor (e.g. [HxD](http://mh-nexus.de/en/hxd/))
* BLP to PNG Converter
* ready to use local or temporary chardev database
* JRE
* PHP Interpretor

### Extracting

Open the latest patch MPQ file named *patch-xxXX-#####.MPQ* found in */World of Warcraft/Data/Cache/xxXX/*, here *#####* reads as a version number and *xxXX* as a language code, e.g. enGB. It is prudent to log in first after a patch, as this file may be empty elsewise. Extract the Folders *DBFilesClient* and *Interface*.

### Icons

Navigate to the extracted *Interface* Folder and convert the contents of the Folder *Icons* from BLP to PNG. Upload or copy the newly created PNG files to the folder */images/icons* of the website. Run the script */php/tools/thumbs.php* to generate re-sized versions of the icons.

### Database

[Populate](https://github.com/chardev/chardev/wiki/Populate-the-database-using-CJT) the locale/temporary database using the Chardev Java Tools (CJT).

Run the *php/tools/desc_buster.php* script locally, to expand the spell descriptions, and update the tables *chardev_item_stats* and *chardev_itemset_stats* in the *chardev_cataclysm_static* Database using CJT.

Finally dump *chardev_cataclysm_static*, the master *chardev_cataclysm* and all locale databases, and upload them onto the server. Update the servers database.