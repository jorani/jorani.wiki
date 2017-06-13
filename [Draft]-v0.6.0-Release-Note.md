# Introduction

This release contains some breaking changes into the configuration files. Indeed, Jorani had to be migrated to CodeIgniter 3.X because PHP7.1 doesn't support anymore some functions used by CI2.X. We strongly encourage you to make a fresh install and to rebuild `config/config.php` and `config/database.php`.

# Recommendations

## PHP Settings

* We strongly encourage you to install openssl PHP extension.
* We strongly recommand you NOT to use the 'mysql' driver into `config/database.php` (but 'mysqli' instead) as this driver was dropped out with PHP 7.0.

## Database setup

Jorani is shipped with a default `config/database.php` file that illustrates how to configure a database connection using PDO extension. You may refer to the file contained into GH reposirory so as to compare with ours in case of problems:
https://github.com/bbalet/jorani/blob/master/application/config/database.php

# New features

## LDAP Search filter (for Microsoft AD)


# Bug fixed

 