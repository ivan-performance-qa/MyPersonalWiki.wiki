# Grafana/Influx/Telegraf Configuration

* https://www.vultr.com/docs/install-influxdb-on-debian-jessie-with-telegraf
* https://angristan.xyz/monitoring-telegraf-influxdb-grafana/
* https://grafana.com/docs/installation/debian/
* https://computingforgeeks.com/how-to-install-and-configure-telegraf-on-ubuntu-18-04-debian-9/

## Influx installation

Install with dpkg and start

```
wget https://dl.influxdata.com/influxdb/releases/influxdb_1.7.6_amd64.deb
sudo dpkg -i influxdb_1.7.6_amd64.deb
sudo systemctl start influxdb
```

Config influx database and user. Run influx command, then:

```
create database telegraf;
create user admin with password ***; 
grant all on telegraf to admin;
exit;
```

## Telegraf installation

```
wget https://dl.influxdata.com/telegraf/releases/telegraf_1.10.3-1_amd64.deb
sudo dpkg -i telegraf_1.10.3-1_amd64.deb
```
Change telegraf config, set your database hostname, passwords, etc.

```
sudo nano /etc/telegraf/telegraf.conf
```

Example:
```
[agent]
hostname = "master"
flush_interval = "15s"
interval = "15s"
[[outputs.influxdb]]
database = "telegraf"
urls = [ "http://127.0.0.1:8086" ]
username = "admin"
password = "admin"
[[inputs.cpu]]

[[inputs.mem]]

[[inputs.system]]

[[inputs.disk]]
mount_points = ["/"]

[[inputs.processes]]

[[inputs.net]]
fieldpass = [ "bytes_*" ]

[[inputs.netstat]]
fieldpass = ["tcp*"]
```
Restart telegraf

`sudo systemctl restart telegraf`

Also you can test settings:

`telegraf -test -config /etc/telegraf/telegraf.conf --input-filter netstat`

## Grafana installation

```
wget https://dl.grafana.com/oss/release/grafana_5.4.2_amd64.deb
sudo apt-get install -y adduser libfontconfig1
sudo dpkg -i grafana_5.4.2_amd64.deb
sudo systemctl enable grafana-server.service
```
Then import dashboard: https://grafana.com/dashboards/5955

## Ansible installation

To make easier to start and stop telegraf agents if you don't need to write data all the time you can automate this process with Ansible (https://www.tecmint.com/install-and-configure-ansible-automation-tool-in-linux/).

```
sudo apt-get update && sudo apt-get install ansible -y
ansible --version
```

Add your hosts to the list with sudo nano /etc/ansible/hosts. For example add IPs to "allservers" group. Now you can run command like:

`ansible -m command -a "sudo systemctl start telegraf" allservers`

# Nmon
Install and run  
```
sudo apt-get install nmon
nmon -f -s 5 -c 960 -t
```

It will make measurement every 5 sec 960 times.  
To visualize results you can use nmonchart: http://nmon.sourceforge.net/pmwiki.php?n=Site.Nmonchart. But that tool requires Korn shell to be installed.  
To analyze on Windows host you can use tool written in Java: https://nmonvisualizer.github.io/nmonvisualizer/.  
# Netdata
To start service:
`brew services start netdata`  
If you don't need a background service you can just run:
 `/usr/local/sbin/netdata -D`