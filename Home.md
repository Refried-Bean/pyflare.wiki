The simplest way to use this is to call the script; although you can of course use this as a library in your own work. To call the script you will need to create a [config.json](config.json) file in the same folder as the script and populate it with the dns zone and fqdn that you want to update.

Previously Cloudflare used a combination of a secret key and the email address associated with the account to authorise api calls however you can now create an [API Token](API-Tokens) which has the right [API Token permissions](API-Token-permissions). 
