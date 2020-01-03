# System CPU time is higher than user time

If you see something like on the picture below it means that you didn't tune your host TCP settings. 

More details:
* https://stackoverflow.com/questions/410616/increasing-the-maximum-number-of-tcp-ip-connections-in-linux 
* http://maxidrom.net/archives/1478
* https://habr.com/ru/company/otus/blog/340870/

Edit /etc/sysctl.conf then use `sudo sysctl -p`.

```
net.ipv4.ip_local_port_range=15000 61000
net.ipv4.tcp_fin_timeout=30
net.ipv4.tcp_tw_recycle=1
net.ipv4.tcp_tw_reuse=1
```

Optionally:

```
net.core.rmem_max = 33554432
net.core.wmem_max = 33554432
net.ipv4.tcp_window_scaling=1
net.ipv4.tcp_timestamps=1
net.ipv4.tcp_sack=1
```

[[https://github.com/justanothercodevan/MyPersonalWiki/blob/master/pics/issue_with_high_system.png]]