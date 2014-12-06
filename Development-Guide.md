#### Get source
`
git clone --recursive https://github.com/uglide/RedisDesktopManager.git rdm &&
cd ./rdm
`
#### Install Qt 5.3
1. Download online installer [http://www.qt.io/download-open-source/#section-2](http://www.qt.io/download-open-source/#section-2)
2. Install

#### Build deps (ONLY FOR Ubuntu and OSX)
Note: Tested on Ubuntu 14.04

`
cd ./src &&
./configure
`

#### Open project in Qt Creator
Open ./src/rdm.pro in Qt Creator

### Generate test data
Open RDM console or redis-cli and execute:
`
eval "for index = 0,10000 do redis.call('HSET', 'test_large_hash', index, index) end" 0
`
