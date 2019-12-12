Contents:
* [Setup for testing on Linux](https://github.com/justanothercodevan/MyPersonalWiki/wiki/JMeter-with-Webdriver#setup-for-testing-on-linux)

# Setup for testing on Linux
Update apt

```
sudo apt-get update
sudo apt-get upgrade
```

Possibly you will have to fix problems

`sudo apt --fix-broken install -y`

Install additional libs

`sudo apt-get install -y unzip xvfb libxi6 libgconf-2-4`

Install chrome

```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

Setup virtual monitor

```
nohup xvfb :0  xvfb.log &` or `xvfb :0 >& /dev/null &
export DISPLAY=:0
```

Download chrome driver

```
wget https://chromedriver.storage.googleapis.com/78.0.3904.70/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
```

Optionally set up chrome driver

```sudo mv chromedriver /usr/bin/chromedriver
sudo chown root:root /usr/bin/chromedriver
sudo chmod +x /usr/bin/chromedriver
```

# Enable fake device camera

You have to recomplile JMeter webdriver library with enabled corresponding Chrome options because you can't change them from JMeter GUI.

Download source from here: https://github.com/undera/jmeter-plugins-webdriver

Then change file src\main\java\com\googlecode\jmeter\plugins\webdriver\config\ChromeDriverConfig.java.

[[https://github.com/justanothercodevan/MyPersonalWiki/blob/master/pics/image2019-6-25_12-9-23.png|alt=webdriver_settings]]

Add lines in green and comment line in red.

```
ChromeOptions chromeOptions = new ChromeOptions();
chromeOptions.addArguments("use-fake-ui-for-media-stream");
chromeOptions.addArguments("use-fake-device-for-media-stream");
capabilities.setCapability(ChromeOptions.CAPABILITY, chromeOptions);
```
