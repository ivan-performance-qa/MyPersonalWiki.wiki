# Installation

Python is required.

Install pip:

```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
sudo python get-pip.py
```
Then install locust

```
sudo pip install locustio
```

To make it easier to use install virtualenv:

```
sudo apt-get install python-virtualenv
```

# Run

To run use next command:

`locust -f locust.py --host=http://[IP]:8080`

"host" is address of target app.

Then open in browser (default port is 8089), specify number of users and hatch rate, then run you test. Also locust can be started in non gui mode.

# Distributed

To run in distributed mode locust should be installed on each slave too. Then start:

`locust -f locust.py --slave --master-host=[IP]`

Then start on master:

`locust -f locust.py --master --host=http://[IP]`

