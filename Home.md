## Install & Run ##

### Windows ###

1. Download Windows Installer from [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Run downloaded installer

### Mac OS X ###
1. Download dmg image from [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Mount dmg image
3. Run rdm.app

### Ubuntu & Debian ###

#### Using console ####

1. Download Debian Package from  [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Install package:
    `dpkg -i redis-desktop-manager_X.X.X_i386.deb`
3. Run RedisDesktopManager :
	`/usr/share/redis-desktop-manager/bin/rdm`

After installation Redis Desktop Manager will be available in main menu.

### Other Linux ###
You can build Redis Desktop Manager from source.

1. Install Qt 5.1.1
2. Install openssl 1.0
2. Run:
	`./configure && qmake redis-desktop-manager.pro && make`


[**Known issues**](https://github.com/uglide/RedisDesktopManager/wiki/Known-issues)

[**List of unsupported console commands**](https://github.com/uglide/RedisDesktopManager/wiki/List-of-unsupported-console-commands)
