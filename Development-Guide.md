#### Get source
`
git clone --recursive https://github.com/uglide/RedisDesktopManager.git rdm &&
cd ./rdm
`
#### Install Visual Studio Express 2012 (ONLY FOR Windows)
Download and Install 
http://www.microsoft.com/en-in/download/details.aspx?id=34673

**Note:** Version of Visual Studio is important, because RDM has prebuilded windows libraries only for msvc2012.

#### Install Qt 5.4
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


```
eval "for index = 0,100000 do redis.call('HSET', 'test_large_hash', index, index) end" 0
eval "for index = 0,100000 do redis.call('ZADD', 'test_large_zset', index, index) end" 0
eval "for index = 0,100000 do redis.call('SADD', 'test_large_set', index) end" 0
eval "for index = 0,100000 do redis.call('LPUSH', 'test_large_list', index) end" 0
```
