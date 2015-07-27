### Build RDM from source
See [instruction](https://github.com/uglide/RedisDesktopManager/wiki/Build-from-source)

### Generate test data
Open RDM console or redis-cli and execute:

```
DEBUG POPULATE 1000000
eval "for index = 0,100000 do redis.call('HSET', 'test_large_hash', index, index) end" 0
eval "for index = 0,100000 do redis.call('ZADD', 'test_large_zset', index, index) end" 0
eval "for index = 0,100000 do redis.call('SADD', 'test_large_set', index) end" 0
eval "for index = 0,100000 do redis.call('LPUSH', 'test_large_list', index) end" 0
```

### Fix bugs or implement whatever you want :)