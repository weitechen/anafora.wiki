# This is an install guide for Anafora

## Install Web server
Apache web server is the recommend one.

### Choose Authentication
* mod_auth_digest
  1. Load the auth_digest_module
  2. Create auth_user file with [htdigest](http://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html) command
  3. Setup the .htaccess file.

   Example:
    
```
AuthType Digest
AuthName "anafora-domain"
AuthDigestProvider file
AuthUserFile /path/anafora.htdigest
Require valid-user
```
* mod_auth_ldap
    
## Install Django
[Check here](https://docs.djangoproject.com/en/dev/intro/install/)

## Install mod_wsgi
[mod_wsgi](http://code.google.com/p/modwsgi/)