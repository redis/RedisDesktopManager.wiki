### Windows ###
#### Install via Chocolatey
```
choco install redis-desktop-manager
```
#### Manual install
1. Download Windows Installer from [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Run downloaded installer

### Mac OS X ###
#### Homebrew cask
```
# Install Homebrew cask
brew install caskroom/cask/brew-cask 

# Install Redis Desktop Manager aka RDM
brew cask install rdm 
```
#### Manual install
1. Download dmg image from [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Mount dmg image
3. Run rdm.app

### Ubuntu & Debian ###
1. Download Debian Package from  [http://redisdesktop.com/download](http://redisdesktop.com/download)
2. Install package:
    `dpkg -i redis-desktop-manager_X.X.X_i386.deb`
3. Run RedisDesktopManager :
	`/usr/share/redis-desktop-manager/bin/rdm` or `redis-desktop-manager`

After installation Redis Desktop Manager will be available in main menu.

### Fedora ###
[Build from source](https://github.com/uglide/RedisDesktopManager/wiki/Build-from-source#fedora) with automated bash script

### ArchLinux ####
Unofficial package - https://aur.archlinux.org/packages/redis-desktop-manager/

### Other Linux ###

You can [build Redis Desktop Manager from source](https://github.com/uglide/RedisDesktopManager/wiki/Build-from-source).