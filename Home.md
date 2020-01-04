Welcome to the drcpractice wiki!

## Deployment instructions

1. Setup your webserver

2. Clone the repository with the application to a folder on your server. Please, get sure that "public" directory of the application accords to you your webserver document root.

3. run `composer install` in the root folder of the project

4. Edit env-settings to fit your server configuration

5. Run `php bin/console app:fill-initial-data`

6. Setup cron service of the server to regularly to keep database of the decisions up-to-date