### 'dl_limit_start' position as follows:
```
|_________________________|________________________|__________________|__________________________|____________|
(1) dns resolution time  (2)  tcp connection time (3)   tls time     (4) Time to First Byte(TTFB)             ok

```

'dl_limit_start' This parameter will be updated after three seconds.The initial value is set at (1)

***
(1)(2)(3) may waste a lot of time，the actual download speed is likely to become very fast (The downloaded file is not very large).

***

* I think the starting time point is more reasonable from (4).
* A better way, can set the starting point to start there

