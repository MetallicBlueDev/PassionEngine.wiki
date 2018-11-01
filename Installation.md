# System Requirements
Find the official system requirements at [Wiki Page](https://github.com/MetallicBlueDev/PassionEngine/wiki/System-Requirements).

# Source & database 
The installation process is simple.

1. Copy ```./PassionEngine``` sources to your server.
1. Go to ```./PassionEngine/Includes``` to configure the engine.
1. Create a new database
1. Import the *database_structure.sql* script found in ```./PassionEngine/Engine/Install```

# PHP development environment
Use [XAMPP](https://www.apachefriends.org/) to get a php development environment quickly.

XAMPP is a free, easy to install Apache distribution containing MariaDB, PHP, and Perl.

# Netbeans 10.0 with PHP 7.2
Download and install Apache NetBeans 10.0 : 
 * Last beautiful build: https://builds.apache.org/job/incubator-netbeans-linux/lastSuccessfulBuild/artifact/nbbuild/

# Netbeans 9.0 with PHP 7.1
1. Download and install Apache NetBeans 9.0 : http://netbeans.apache.org/download/index.html
1. Go to Tools>Plugins>Settings and add ```bits.netbeans.org/dev/nbms-and-javadoc/lastSuccessfulBuild/artifact/nbbuild/nbms/updates.xml.gz```
1. In Available Plugins, select "Php" and click "Install"