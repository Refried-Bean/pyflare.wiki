# config.json

You will need to create a config.json file in the same folder as pyflare.py - this file must be json formatted and contain the following elements. The example below shows how to update two records at the same time, you can add as many as you like.

```
{
	"items": [{
		"token": "apitokenapitokenapitoken",
		"zone": "mydomain.com",
		"record": "myrecord.mydomain.com",
		"ttl": "1"
		"proxied": 0
	}, {
		"email": "username@email.com",
		"key": "secretkeysecretkeysecretkey",
		"zone": "anotherdomain.com",
		"record": "myrecord.anotherdomain.com",
		"ttl": "1"
		"proxied": 1
	}]
}
```

ttl -> 1=automatic
proxied -> default=false

# api tokens
Cloudflare now supports api tokens - the two versions of config above show the different config elements required depending on if you are using the legacy api key (less secure) or the new api token (preferred). You will have to create you own api token and scope it accordingly.

# required permissions for token
Below is the permissions I have used, I expect that you can reduce the DNS:Edit permission to just the zone you have configured however you need the all zones Zone:Read in order to obtain the zone ID. Note that if you do not include a token it falls back to using a key.

"All zones - Zone:Read, DNS:Edit" 