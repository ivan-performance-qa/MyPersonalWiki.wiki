To allow VM have connection to internet and to be visible from Host you have 2 options:

1) Port forwarding. Good option, but in this case some tools (for example Visual VM installed on Host) won't be able to connect.
2) Two network adapters. That's mean you have to add Host-only adapter in addition to the existing NAT. Let look at this case.

After you add host-only adapter check `ifconfig`. If there are only 1 adapter (excluding loopback) go to the next step.
```
sudo nano /etc/network/interfaces
# addd lines
auto enp0s8
iface enp0s8 inet static
address 192.168.56.101

# install if you don't have ifupdown
# sudo apt install ifupdown
sudo ifup enp0s8 up
sudo /etc/init.d/networking restart
# or just reboot instead of 2 commands above
sudo reboot
```
