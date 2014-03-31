# Prerequisites

PHP 5.X (tested on PHP 5.4) and MySQL.

# Manual installation

Copy the content of this repository on your web server. Only the folders <code> application</code>, <code>assets</code> and <code>system</code> plus the files <code>index.php</code> and <code>.htaccess</code> in the root folder are mandatory.

application/log and assets/keys folders must be writtable

## Database installation

Create a database; execute <code>log/lms.sql</code> file on this database and modify <code>application/config/database.php</code> according to your installation.