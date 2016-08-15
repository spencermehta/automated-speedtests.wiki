##Prerequisites
* [Python 3.5](https://www.python.org/downloads/windows/)  
* `python-twitter` module - `python -m pip install python-twitter` (in cmd prompt)  
* [Automated-speedtests (this program)](https://github.com/meowimacow/automated-speedtests/archive/master.zip)  




##Setup  

###Config  
Extract `automated-speedtests-master.zip` and open the folder  
Open `config.json` with a text editor.  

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




##Execution
Double click on automated-speedtests.py to run it with Python. The command line window that will appear must remain open for the program to continue to collect results.  
Open the website folder and open index.html with a web browser to view the graphed speedtest results.
