This is written for Ubuntu server. Will run on similar setups such as Raspberry Pi, Debian etc.




##Prerequisites
* [Python 3.5](https://www.python.org/downloads/release/python-351/) - make sure it is added to environment variables on Windows

* Twitter module - `pip install twitter` or `python -m pip install twitter`

* [Automated-speedtests (this program)](https://github.com/spencermehta/automated-speedtests)




##Setup

###Config
Open `config.py` in an editor.  

Set `warning_limit` to the speed below which you want to be tweeted with a warning of a slow connection.  
Set `action_limit` to the speed below which you want your ISP tweeted about your slow connection.  

Set `interval` to the time, in seconds, you want to wait between tests.  

Set `TOKEN` to your Twitter API access token.  
Set `TOKEN_KEY` to your Twitter API access token secret.  
Set `CON_SEC` to your Twitter API consumer key.  
Set `CON_SEC_KEY` to your Twitter API consumer secret.  

Set `action_tweet` to the message you want to be tweeted when your download speed falls below `action_limit`. Use `%p`, `%d`, `%u` and `%img` to add in the results.

Set `warning_tweet` to the message you want to be tweeted when your download speed falls below `warning_limit`. Use `%p`, `%d`, `%u` and `%img` to add in the results.

Note that an image of the results will be automatically added to the end of the tweets and if you don't want any text in the tweeted before or after the results you can leave the variable blank.  

**You shouldn't need to edit the following if you're just following this guide**  
Set `speedtest_cli_path` to the location of speedtest-cli.py.  
Set `webserver_path` to the'website' directory.  


###Website
Open a command prompt in the website directory and execute `python -m SimpleHTTPServer` or `python -m http.server 8000`.




##Execution
Open a command prompt in the automated-speedtests directory and execute `python automated-speedtests.py`.  


The program is now running. Visit `localhost:8000` from the machine or `its local IP address:8000` from another machine on the network to view the graph.




#Support
Contact [@spencermehta](http://twitter.com/spencermehta) on Twitter or [the official subreddit](http://reddit.com/r/automated_speedtests) for support.