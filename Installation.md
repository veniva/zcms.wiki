To install a demo on your localhost is quite stright forward - no configurations edited or databases to be created.

1. Download
2. Put under the server root
3. Scroll to the zcms's root folder and run composer update
4. Scroll to config/autoload and rename database.local.php.dist into database.local.php
Note: it contains three sample configurations. The second and third are respectively MySQL and PgSQL which are commented out. The first one that will be in use is using an SQLite database.
5. Copy install/zcms.sqlite to data/zcms.sqlite

Now visit the public_html folder of the application via the browser. This is the front end which is currently empty.
Visit the public_html/admin to setup an account for the administration panel and enter some data

***
For further configuration go to the [Configuration page](https://github.com/veniva/zcms/wiki/Configuration)