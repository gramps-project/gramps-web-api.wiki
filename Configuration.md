A configuration file is necessary to run `gramps-webapi`. Its path can either be provided on the command line when running the module as a script (`python3 -m gramps_webapi --config .path/to/config.cfg ...`), or as an environment variable, `GRAMPS_API_CONFIG=path/to/config.cfg`.

The following settings can be specified in a configuration file

**This page is work in progress.**


## Required settings

Key | Description
----|------------
`TREE` | The name of the family tree datbase to use. Show available trees with `gramps -l`.

## Optional settings

Key | Description
----|------------
`MEDIA_BASE_DIR` | 
`SEARCH_INDEX_DIR` | 
`STATIC_PATH` | 
`BASE_URL` | Base URL where the API can be reached (e.g. `https://mygramps.mydomain.com/`). This is necessary e.g. to build correct passwort reset links.
`CORS_ORIGINS` | Origins where CORS requests are allowed. By default, all are disallowed. Use `"*"` to allow requests from any domain.

## Settings only during development

Key | Description
----|------------
`DISABLE_AUTH` | If `True`, disable the authentication system. **Warning: never** use this in a production environment, as it will allow read and write access from the public!