1. Download the stable release from Github
2. Install Composer from GetComposer.org
3. Place ZIP file into wwwroot and extract it.
4. Edit .env file DB details
5. Open a Command Prompt, cd to the folder " cd c:\inetpub\wwwroot\ " and run composer install and php artisan key:generate
6. Give Storage the proper permissions right click storage > properties > Security tab > Edit > Add > new user IUSR > give it full control.
7. Now go to localhost/website link in a browser
8. Follow setup steps.
9. All done!

When using this in a production environment, disable debug in the .env file, as this will disable the debugging screen, and hide your mysql details.