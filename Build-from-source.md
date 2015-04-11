## Get source
1. Install git
2. Get source code: `git clone --recursive https://github.com/uglide/RedisDesktopManager.git rdm && cd ./rdm`

## Build on Linux
### Ubuntu
```
sudo add-apt-repository --yes ppa:beineri/opt-qt541
sudo apt-get update
sudo apt-get install qt54base qt54imageformats qt54tools qt54xmlpatterns -y
sudo apt-get install g++ libssl1.0.0 libssh2-1-dev -y
source /opt/qt54/bin/qt54-env.sh
cd src/
./configure
make
sudo make install
```
### Fedora
TBD


## Build on OS X
1. Install XCode with xcode build tools
2. Build RDM dependencies `cd ./src && ./configure`
3. Install [Qt 5.4](http://www.qt.io/download-open-source/#section-2)
4. Open ./src/rdm.pro in Qt Creator
5. Run build

## Build on Windows ##
1. Install [Visual Studio Express 2012](http://www.microsoft.com/en-in/download/details.aspx?id=34673)

_Note: Version of Visual Studio is important, because RDM has prebuilded windows libraries only for msvc2012._

2. Install [Qt 5.4](http://www.qt.io/download-open-source/#section-2)
3. Open ./src/rdm.pro in Qt Creator
4. Run build