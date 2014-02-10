# This is an install guide for Anafora

## Install Web server
Apache web server is the recommend one.

### Choose Authentication
* setup mod_auth_digest module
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

RewriteEngine On
RewriteBase /anafora/
RewriteRule ^(wsgi\.py/.*)$ - [L]
```
* mod_auth_ldap
    
## Install Django
[Check here](https://docs.djangoproject.com/en/dev/intro/install/)

## Install mod_wsgi
[mod_wsgi](http://code.google.com/p/modwsgi/)

## clone the latest code from github

# Configuration
## Edit your wsgi.py file
   Add the main directory to the sys path

   ``sys.path.append('/path_to_anafora/anafora/src/main')``

## Edit the settings.py file
   Edit the settings.py  in anafora/src/main/web
   * **SECRET_KEY**: Enter a secret string, and never share to anyone else
   * **TEMPLATE_DIRS**: The path to the template directory, ex: /path_to_anafora/anafora/src/Templates
   * **ANAFORA_PROJECT_FILE_ROOT**: Path to the project file root directory. ex: /path_to_anafora/anafora/sample\ data
   * **GROUP_FILE**: Assign this value if you use the HTDIGEST auth. Otherwise, comment this line. The group file format is followed by the Apache [auth_group_file](http://httpd.apache.org/docs/current/mod/mod_authz_groupfile.html#authgroupfile) format.
   * **ADMIN_GROUPNAME**: Assign the name of the administrator group.
   * **ANAFORA_PROJECT_SETTING_FILENAME**: Assign the file name that had the data repository setting file which must be located on the root of the repository directory.

## Setup the ACL for project data repository
   Set "www-data" or "nobody" to rwx to any of the files and directory