> Error 500 on Backup

Hey [NAME]

You're likely seeing that error because your server is running out of resources trying to backup your site, I'd suggest you try to backup just your database to check that works. If it does then you could try excluding some files to see if that helps, you can exclude files by adding the following `define ( 'HMBKP_EXCLUDE', 'wp-content/uploads/' );` to your `wp-config.php` file. 





