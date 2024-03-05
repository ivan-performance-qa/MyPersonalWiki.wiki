# MacOS
To check and increase an ephemeral port range and maximum segment lifetime:
```
sysctl net.inet.ip.portrange.first net.inet.ip.portrange.last net.inet.tcp.msl
sudo sysctl -w net.inet.ip.portrange.first=32768
sudo sysctl -w net.inet.ip.portrange.hifirst=32768
sudo sysctl -w net.inet.tcp.msl=1000
```