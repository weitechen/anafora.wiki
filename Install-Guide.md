# This is an install guide for Anafora

## Install Web server
Apache web server is the recommend one.

### Choose Authentication
* setup mod_auth_digest module
  1. Load the auth_digest_module
  2. Create auth_user file with [htdigest](http://httpd.apache.org/docs/2.2/mod/mod_auth_digest.html) command

   Setting the Web server configuration file (ex. apache2.conf), ex.

```
<Location /anafora>
AuthType Digest
AuthName "anafora"
AuthDigestProvider file
AuthUserFile /path_to_hidgest_file/anafora.htdigest
Require valid-user
</Location>
```

  3. Test it

* mod_auth_ldap
   Use your own ldap authentation server to login
    
## Install Django
[Check here](https://docs.djangoproject.com/en/dev/intro/install/)

## Install mod_wsgi
[mod_wsgi](http://code.google.com/p/modwsgi/)

## Clone or download the [latest release](https://github.com/weitechen/anafora/releases/) file

# Configuration
## Setting your wsgi.py file
   Add the main directory to the sys path

   ``sys.path.append('/path_to_anafora/anafora/src/main')``

   Example wsgi.py file
```
import os, sys

if '/path_to_anafora/anafora/src/main' not in sys.path:
        sys.path.append('/path_to_anafora/anafora/src/main')

os.environ['DJANGO_SETTINGS_MODULE'] = 'web.settings'

import django.core.handlers.wsgi
application = django.core.handlers.wsgi.WSGIHandler()
```

   Store yoour wsgi.py file to the directory that Web Server reachable

## Alias the static file
   Django wouldn't handle all the static files (JavaScript, css, and images, etc.) We need to config the alias to the static directory. Add this following line to your alias configuration file (e.g., alias.conf in your apache mods directory):

``Alias /anafora/static /path_to_anafora/anafora/src/main/static``


## Edit the settings.py file
   Edit the settings.py (in anafora/src/main/web) with the following variables:
   * **ROOT_URL**: Setting the path to access your Anafora site. ex: '/anafora'
   * **SECRET_KEY**: Enter a secret string, and never share to anyone else
   * **TEMPLATE_DIRS**: The path to the template directory, ex: /path_to_anafora/anafora/src/Templates
   * **ANAFORA_PROJECT_FILE_ROOT**: Path to the project file root directory. ex: /path_to_anafora/anafora/sample\ data
   * **GROUP_FILE**: Assign this value if you use the HTDIGEST auth. Otherwise, comment this line. The group file format is followed by the Apache [auth_group_file](http://httpd.apache.org/docs/current/mod/mod_authz_groupfile.html#authgroupfile) format.
   * **ADMIN_GROUPNAME**: Assign the name of the administrator group.
   * **ANAFORA_PROJECT_SETTING_FILENAME**: Assign the file name that had the data repository setting file which must be located on the root of the repository directory.

## Edit the Web Server Configure file
   ex. apache2.conf

   Alias all the anafora connection to wsgi.py

   ``WSGIScriptAlias /anafora /path_to_anafora_site/wsgi.py``

## Setup the ACL for project data repository
   Grant "www-data" or "nobody" to rwx to any of the files and directory

## Try your first time to access Anafora
   ex: http://url/anafora