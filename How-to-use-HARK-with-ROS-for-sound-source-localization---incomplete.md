First you need to install Hark: [Hark installation instruction](http://www.hark.jp/wiki.cgi?page=HARK+Installation+Instructions).

Then, install necessary Hark-ROS packages:

1. For sharing HARK standard msgs and srvs in ROS:
```
sudo apt-get install hark-ros-stacks-xxx
``` 
2. For publishing and subscribing ROS msgs and srvs from/to HARK:
```
sudo apt-get install hark-ros-xxx
```
Replace ```xxx``` with ROS version. e.g. ```hark-ros-indigo```

*Nomally, a hark-ros package automatically installs a hark-ros-stacks package.*


