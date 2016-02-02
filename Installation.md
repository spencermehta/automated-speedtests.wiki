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

On line 16 change the path to where you downloaded speedtest-cli (The directory you performed the git clone command in)  
`a = os.popen("python /path/to/speedtest_cli.py --simple").read()` would become something like  
`a = os.popen("/home/spencer/speedtest-cli/speedtest_cli.py --simple").read()`  

On line 38 change the path to where you copied the website folder to.
`out_file = open('/path/to/webserver/data.csv', 'a')` would become something like  
`out_file = open('/var/www/html/data.csv', 'a')`  

On lines 45-48, input into the speech marks your Twitter API information. Visit [apps.twitter.com](http://apps.twitter.com) to obtain this information. The account you log in with will be the one with which the tweets are sent out.  

On line 54 change the number after the '<' to what you want all recorded speeds below to be tweeted to your ISP.  
On line 57 change any of the text in the speech marks to customise your tweet i.e change to mention your Twitter account and your ISP's Twitter account.  

On line 64 change the number after the '<' to what you want all recorded speeds below to be tweeted you you only.  
On line 67 change any of the text in the speech marks to customise your tweet i.e change to mention your Twitter account.  

On lines 72 and 74 change the value '1800' to how the interval (in seconds) you want there to be between speed tests. The default, 1800, is half an hour.  

#Execution
If you are using SSH, open up a screen (apt-get install screen, screen) and navigate to the directory where speedtest_bot.py is located.  
Execute `python3.5 speedtest_bot.py`  
The program is now running. Visit the IP address/domain configured for your webserver and you can see the graph for speed tests. The graph will be empty if you visit immediately as no speed test will be conducted until one interval has passed.  

#Support
Contact [@spencermehta](http://twitter.com/spencermehta) on Twitter or [the official subreddit](http://reddit.com/r/automated_speedtests) for support.