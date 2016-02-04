This is written for Ubuntu server. Will run on similar setups such as Raspberry Pi, Debian etc.

#Prerequisites
* Python 3.5 - add-apt-repository ppa:fkrull/deadsnakes, apt-get update, apt-get install python3.5  

* Twitter module - python3.5 -m pip install twitter

* speedtest-cli - git clone https://github.com/sivel/speedtest-cli

* apache2 (or other webserver) - apt-get install apache2

* Automated-speedtests - git clone https://github.com/spencermehta/automated-speedtests


#Setup of directories
Leave speedtest_bot.py in a directory of your choice and move the website folder into your webserver directory (Usually /var/www/html/ if you haven't set up virtual hosts).

Now open speedtest_bot.py to edit.  

On line 13 set the warning limit to the download speed below which you want retesting and tweeting to yourself to occur  
On line 15 set the action limit to the download speed below which you want tweeting to your ISP to occur, after retest  
On lines 17 change the value '1800' to the interval (in seconds) you want there to be between speed tests.  

On lines 20-23, input into the speech marks your Twitter API information. Visit [apps.twitter.com](http://apps.twitter.com) to obtain this information. The account you log in with will be the one with which the tweets are sent out.  

On line 26 you can customise the content of the tweet which is sent when the download speed falls below the action limit - i.e add you and your ISP's twitter usernames. Note that the download, upload speed and a speedtest image will be added to the end of the tweet.  

On line 27 you can customise the content of the tweet which is sent when the download speed falls below the warning limit - i.e add your twitter username. Note that the download, upload speed and a speedtest image will be added to the end of the tweet.  

On line 30 change the path to where you downloaded speedtest-cli (The directory you performed the git clone command in)  
For example `speedtest_cli_path = "/home/spencer/speedtest-cli/speedtest_cli.py"`

On line 31 change the path to where you copied the website folder to. Note that you mustn't put a / at the end of the path.
For example `webserver_path = "/var/www/html"`

#Execution
**Method 1 - ** If you are using SSH, open up a screen (apt-get install screen, screen) and navigate to the directory where speedtest_bot.py is located.  
Execute `python3.5 speedtest_bot.py`  
**Method 2 -** Follow [these instructions](http://blog.scphillips.com/posts/2013/07/getting-a-python-script-to-run-in-the-background-as-a-service-on-boot/) to run it as a process.  


The program is now running. Visit the IP address/domain configured for your webserver and you can see the graph for speed tests. The graph will be empty if you visit immediately as no speed test will be conducted until one interval has passed.  

#Support
Contact [@spencermehta](http://twitter.com/spencermehta) on Twitter or [the official subreddit](http://reddit.com/r/automated_speedtests) for support.