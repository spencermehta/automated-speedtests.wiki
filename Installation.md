This is written for Ubuntu server. Will run on similar setups such as Raspberry Pi, Debian etc.




##Prerequisites
* Python 3.5 (with pip) - `apt install python3.5`, `wget https://bootstrap.pypa.io/get-pip.py`, `sudo python3.5 get-pip.py` 

* Twitter module - `python3.5 -m pip install python-twitter`

* nginx - `apt install nginx` or apache2 - `apt install apache2`

* Automated-speedtests (this program) - `git clone https://github.com/meowimacow/automated-speedtests`




##Setup

###Config
Open `config.json` in a text editor.  

Set `interval` to the time, in seconds, you want to wait between tests.  

Set `speedtestPath` to the location of speedtest-cli.py.  
Set `webserverPath` to the 'website' directory. 

In `twitter`:  
Set `tweeting` to `enabled` if you want your to send out a tweet when your download speed falls below certain thresholds.  
Set `twitterConsumerKey` to your Twitter API access token secret.  
Set `twitterConsumerSecret` to your Twitter API consumer secret.  
Set `twitterToken` to your Twitter API access token.  
Set `twitterTokenSecret` to your Twitter API consumer key.  

In `thresholds`:  
Set the number as the download speed below which you want that message to be tweeted and enter your message into the text field, as shown by the examples. Use %d, %u, %p and %img to add the recorded download speed, upload speed, ping and speedtest image, respectively. You may add as many thresholds as you want but only one message per threshold and they must be in descending download speed.  


###Website
Follow the wiki instructions below if you have no website running on the machine. Otherwise follow [these apache2 instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts) or [these nginx instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-virtual-hosts-server-blocks-on-ubuntu-12-04-lts--3) to configure virtual hosts (multiple websites running on one machine).  

**nginx**  
Execute `cp /etc/nginx/sites-available/default /etc/nginx/sites-available/automated-speedtests`  
Execute `vi /etc/nginx/sites-available/automated-speedtests`  
Change `root` to the `website` directory in your git clone.  
Change `server_name` to either your domain name, local ip or public ip.  
Save & exit the file  
Execute `sudo ln -s /etc/nginx/sites-available/automated-speedtests /etc/nginx/sites-enabled/automated-speedtests`  

**apache2**  
Execute `vi /etc/apache2/sites-enabled/000-default.conf`  
Change the path of `DocumentRoot` to where your git clone of `automated-speedtests` is - example: `DocumentRoot /home/spencer/automated-speedtests/website/`  
Save and exit the file then restart apache: `service apache2 restart`  



##Execution
If you are using SSH, open up a screen (`apt-get install screen`, `screen`) and navigate to the directory where `automated-speedtests.py` is located.  
Execute `python3.5 automated-speedtests.py`  

You may also run the script with `systemd` so it will automatically start when the system boots. 
Create a new file in `/etc/systemd/system/` called `automated-speedtests.service` and copy the following to it:
```
[Unit]
Description=Automatically perform internet speed tests
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python /path/to/automated-speedtests.py

[Install]
WantedBy=multi-user.target`  
```
Then execute `systemctl start automated-speedtests`.  
**Note:** You may need to enter the full paths for `speedtestPath` and `webserverPath` if you experience issues with this method.



The program is now running. Visit the IP address/domain configured for your webserver and you can see the graph for speed tests. The graph will be empty until the first speed test has completed.  




#Support
Contact [@meowimnotacow](http://twitter.com/meowimnotacow) on Twitter for support.