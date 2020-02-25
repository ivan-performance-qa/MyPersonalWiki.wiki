Contents:
* [STS Settings](https://github.com/justanothercodevan/MyPersonalWiki/wiki/Other-JMeter-features#sts-settings)
* [Distributed Testing Configuration](https://github.com/justanothercodevan/MyPersonalWiki/wiki/Other-JMeter-features#distributed-testing-configuration)
* [JMeter HTML Report](https://github.com/justanothercodevan/MyPersonalWiki/wiki/Other-JMeter-features#jmeter-html-report)

# STS Settings

Copy simple-table-server.bsh to bin folder on load generator host.

Fill user.properties file with appropriate values (be sure to set correct path to bsh file).

```
jmeterPlugin.sts.port=9191
jmeterPlugin.sts.addTimestamp=true
jmeterPlugin.sts.datasetDirectory=/home/ubuntu/sts_files
jmeterPlugin.sts.loadAndRunOnStartup=true
beanshell.init.file=/home/ubuntu/apache-jmeter-5.1.1/bin/simple-table-server.bsh
```

# Distributed Testing Configuration
## Useful links
* https://jmeter.apache.org/usermanual/jmeter_distributed_testing_step_by_step.html
* http://www.testingdiaries.com/jmeter-on-aws/
* https://www.artofsoftwaredevelopment.com/performance/performance-testing-in-the-cloud-with-jmeter-aws
## Set up hosts
Update packet manager:
```
sudo apt update
sudo apt-get update
```
Install Java:

`sudo apt-get install default-jre`

**Tune Linux kernel to allow more TCP connections (IMPORTANT!).**
See [details here](https://github.com/justanothercodevan/MyPersonalWiki/wiki/Known-JMeter-Issues#system-cpu-time-is-higher-than-user-time).

Check /etc/hosts - correct internal IP should be configured!

Create key pair on your master host with ssh-keygen and copy public key to ./ssh/authorized_keys file on all slave machines.

## Install and configure JMeter

```
wget http://ftp.byfly.by/pub/apache.org//jmeter/binaries/apache-jmeter-5.1.1.tgz
tar xf apache-jmeter-5.1.1.tgz
```
Create RMI keystore and send it to slaves. It's not required if SSL disabled.

```
sh /home/admin/apache-jmeter-5.1.1/bin/create-rmi-keystore.sh
scp rmi_keystore.jks admin@[slave_ip]:/home/admin/apache-jmeter-5.1.1/bin/rmi_keystore.jks
```
Send all required external libs to slaves:

```
scp /home/admin/apache-jmeter-5.1.1/lib/ext/jmeter-plugins-* admin@[slave_ip]:/home/admin/apache-jmeter-5.1.1/lib/ext/
```

Edit _user.properties_ file:

* for slaves set server_port (use it with IP address to connect from master) and server.rmi.localport
* for master set remote_hosts and client.rmi.localport
* for both disable using SSL for RMI - server.rmi.ssl.disable=true
* don't forget to set up saveservice settings

Note that _statistical_ mode leads to data loss (0 threads in csv and incorrect values), but decreases network usage.

Edit other properties by reassigning them in _user.properties_ (_reportgenerator_ if you need some filter, etc.)

Create setenv.sh in bin folder to increase heap and enable gc logging:

```
# Until Java 8
HEAP="-Xms3500m -Xmx3500m"
VERBOSE_GC="-XX:+PrintGCDetails -Xloggc:gc_logs/gc_jmeter_%p.log"
# From Java 9
HEAP="-Xms3500m -Xmx3500m -XX:MetaspaceSize=200M -XX:MaxMetaspaceSize=256m"
VERBOSE_GC="-Xlog:gc*,gc+age=trace,gc+heap=debug:file=gc_logs/gc_jmeter_%p.log"
```
Full version on those parameters is available in jmeter file.

On each slave start

`nohup ./jmeter-server -Djava.rmi.server.hostname=[slave_ip] > /dev/null 2>&1 &`

## Run test

Specify different csv file name overwise results will be stored to the same file.

```
/home/admin/apache-jmeter-5.1.1/bin/jmeter -n -t /home/admin/[scenario].jmx -r -l /home/admin/results/$(date +%y-%m-%d_%H-%M).csv -e -o /home/admin/results/$(date +%y-%m-%d_%H-%M)  -G[property name]=[property value]
```

Pay attention that JMeter logs will be stored in folder were user was during running test. By default its a /home/[user name] directory.

Use -e -o [folder name] to create HTML report after test. But generation can overload master so you can remove those options and create report manually. 

To run on Windows:

```
C:\apache-jmeter-5.1.1\bin\jmeter.bat -n -t C:\[scenario].jmx -l  C:\csv_results\$(Get-Date -format("yyyy-MM-dd-hh-mm")).csv -r -G[property name]=[property value]
```

# JMeter HTML Report

JMeter has included option generating HTML reports using CSV results file. You can run it manually.

```
./apache-jmeter-5.1.1/bin/jmeter -o ./results/[folder to store result name] -g ./results/[csv results filename].csv
```

Take care because jmeter.save.saveservice options should be configured properly (in last JMeter versions they are correct by default).

My options for better work with that dashboard:

```
jmeter.save.saveservice.timestamp_format = yyyy/MM/dd HH:mm:ss
jmeter.reportgenerator.sample_filter=^((?!Aux.*).)*$
jmeter.reportgenerator.date_format=yy-MM-dd_HH-mm
# Optionally you can truncate ramp-up period
jmeter.reportgenerator.start_date=19-09-18_15-08
```