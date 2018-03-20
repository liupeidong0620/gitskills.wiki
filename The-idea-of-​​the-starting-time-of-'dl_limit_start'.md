### Possible positions of 'dl_limit_start' are as follows:
```
|_________________________|________________________|__________________|__________________________|____________|
(1) dns resolution time  (2)  tcp connection time (3)   tls time     (4) Time to First Byte(TTFB)             ok

```
### the reason:
'dl_limit_start(curl 7.60.0-DEV)' This parameter will be updated after three seconds.The initial value is set at (1)

### possible problems:
(1)(2)(3) may waste a lot of time，the actual download speed is likely to become very fast (Within three seconds may be unrestricted).

***
### idea:
* I think the starting time point is more reasonable from (4).(The real speed limit will not have any other influence)
* A better way, users can set the starting point.(The above four positions can be arbitrarily selected)
### 
Just my personal thoughts.