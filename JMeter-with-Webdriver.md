Contents:
* [setup-for-testing-on-linux](https://github.com/justanothercodevan/MyPersonalWiki/wiki/JMeter-with-Webdriver#setup-for-testing-on-linux)

# Setup for testing on Linux
Update apt

`sudo apt-get update`

`sudo apt-get upgrade`

Possibly you will have to fix problems

`sudo apt --fix-broken install -y`

Install additional libs

`sudo apt-get install -y unzip xvfb libxi6 libgconf-2-4`

Install chrome

`wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`

`sudo dpkg -i google-chrome-stable_current_amd64.deb`

Setup virtual monitor

`nohup xvfb :0  xvfb.log &` or `xvfb :0 >& /dev/null &`

`export DISPLAY=:0`

Download chrome driver

`wget https://chromedriver.storage.googleapis.com/78.0.3904.70/chromedriver_linux64.zip`

`unzip chromedriver_linux64.zip`

Optionally set up chrome driver

`sudo mv chromedriver /usr/bin/chromedriver`

`sudo chown root:root /usr/bin/chromedriver`

`sudo chmod +x /usr/bin/chromedriver`



