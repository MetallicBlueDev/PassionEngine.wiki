To safely run **PassionEngine** in your server we need to have some of the server settings adjusted and some packages installed.

:cherry_blossom: PassionEngine requires a web server capable of running PHP applications with a database.

# Server Requirements
Find the technical requirements on the server side.

| Title | Description |
| ----- | ----------- |
| Operating System | Linux, Windows or Mac |
| Software | PHP |
| Web server | Apache httpd, Nginx, Microsoft IIS, Caddy Server |
| Database | PostgreSQL, Microsoft SQL Server, MariaDB, MySQL, SQLite |

## PHP Requirements
Configuration needed for [PHP](http://php.net/).

| Title | Description |
| ----- | ----------- |
| [PHP version](http://php.net/supported-versions.php) | >= 7.1 |
| [File uploads](http://php.net/manual/ini.core.php#ini.file-uploads) | ON 💚 |
| [JSON](http://php.net/manual/json.installation.php) | ON 💚 |
| [MB string](http://php.net/manual/mbstring.installation.php) | ON 💚 |
| [SimpleXML](http://php.net/manual/simplexml.installation.php) | ON 💚 |
| [Zlib](http://php.net/manual/zlib.installation.php) | ON 💚 |
| [ZIP](http://php.net/manual/zip.installation.php) | ON 💚 |
| [MB string overload](http://php.net/manual/mbstring.overload.php) | OFF 🔴 |
| [Session auto start](http://php.net/manual/session.configuration.php#ini.session.auto-start) | OFF 🔴 |
| [Short open tags](http://php.net/manual/ini.core.php#ini.short-open-tag) | OFF 🔴 |

[Bad](http://php.net/manual/features.safe-mode.php) [options](http://php.net/manual/info.configuration.php#ini.magic-quotes-gpc) [already](http://php.net/manual/security.globals.php) removed in new PHP releases are not mentioned.

### Supplement following the database
The following [PHP options are needed depending on your database](http://php.net/manual/refs.database.php).

| Extension | Database |
| ----- | ----------- |
| [pdo_mysql](http://php.net/manual/ref.pdo-mysql.php) | MariaDB & MySQL 💚 |
| [pdo_firebird](http://php.net/manual/ref.pdo-firebird.php) | firebird |
| [pdo_oci](http://php.net/manual/ref.pdo-oci.php) | oci |
| [pdo_odbc](http://php.net/manual/ref.pdo-odbc.php) | odbc |
| [pdo_pgsql](http://php.net/manual/ref.pdo-pgsql.php) | pgsql |
| [pdo_sqlite](http://php.net/manual/ref.pdo-sqlite.php) | sqlite |
| [mysqli](http://php.net/manual/mysqli.installation.php) | MariaDB & MySQL 🔸 |
| [mongodb](http://php.net/manual/mongodb.installation.php) | mongodb |

Prefer to use the [PDO](http://php.net/manual/book.pdo.php) extension in all cases.

## Web server Requirements
Supported web servers.

| Title | Description |
| ----- | ----------- |
| [Apache httpd](https://httpd.apache.org/) | >= 2.4 |
| [Nginx](https://nginx.org/) | >= 1.8 ❓  Need help |
| Microsoft IIS | >= 7  ❓  Need help |
| [Caddy Server](https://caddyserver.com/) | ❓ |

### Apache httpd Requirements
Configuration needed for [Apache httpd](https://httpd.apache.org/).

| Title | Description |
| ----- | ----------- |
| [mod_rewrite](https://httpd.apache.org/docs/current/en/mod/mod_rewrite.html) | Rewriting engine to rewrite requested URLs on the fly |

## Databases Requirements
Supported databases.

| Title | Description |
| ----- | ----------- |
| [MariaDB](https://mariadb.org/) | >= 10.1.8 with **InnoDB support** 💚 |
| [MySQL](https://www.mysql.com/) | >= 5.5.3 with **InnoDB support** 🔸 |
| [PostgreSQL](https://www.postgresql.org/) | >= 9.1 ❓ Need help |
| SQL Server | >= 10.50.1600.1 ❓ Need help |


# Client Requirements
Find the technical requirements on the client side.

| Supported Browsers | Version |
| ------------------ | ------- |
| [Google Chrome](https://www.google.com/chrome/) | latest (Windows, MacOS, Linux) |
| [Firefox](https://www.mozilla.org/firefox/) | latest (Windows, MacOS, Linux) |
| [Safari](https://www.apple.com/safari/) | latest (MacOS) |
| [Edge](https://www.microsoft.com/windows/microsoft-edge) | latest |
| [Internet Explorer](https://www.mozilla.org/firefox/) |  >= 11 |