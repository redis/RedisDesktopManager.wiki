### **How to start using RDM**

After you [install](https://github.com/uglide/RedisDesktopManager/wiki/Install-and-Run)  RDM the first you need to do in order to start using it is create Connection to your Redis server. On the main screen press button Connect to Redis Server. 

On the first tab Connection Settings put general info regarding connection that you are creating.  
![](http://redisdesktop.com/docs/1.jpg)
* **Name** - name of new connection
* **Host** - redis-server host (example: localhost)
* **Port** - redis-server port (example: 6379)
* **Auth** - redis-server authentication passowrd ([http://redis.io/commands/AUTH](http://redis.io/commands/AUTH))


The next tab is supposed to allow you using SSH tunnel. It's useful if your redis server is not accessible via your local network.
To use SSH tunnel select checkbox "Use SSH Tunnel". There are different security options: you can use plain password or openssh private key. 

![](http://redisdesktop.com/docs/2.jpg)


Use the next tab Advanced settings in order to setup Namespace separator or other settings. 
![](http://redisdesktop.com/docs/3.jpg)


Now you can test connection or create connection right away. 

Congratulations, now you connected to your Redis Server. You should see something similar to what we showed on our screen.
![](http://redisdesktop.com/docs/4.jpg)


Click on connection and expand keys. By clicking the right button you can see console menu and manage your connection from there. 

![](http://redisdesktop.com/docs/5.jpg)