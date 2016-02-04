As suggested by reddit user /u/joshp23 if you have apache2 pointed to the git clone folder you can enable automatic updates using the following:

`#!/bin/bash`

`DIRGIT="/path/to/automated-speedtests/.git"`
`DIRTT="/path/to/automated-speedtests"`
`DIRBK="/home/USER/automated_speedtests_back"`

`# Settings`

`warning_limit="XX"`
`action_limit="X"`
`interval="XXXX"`
`TOKEN="YOUYR_TOKEN"`
`TOKEN_KEY="YOUR_KEY"`
`CON_SEC="YOUR_SEC"`
`CON_SEC_KEY="YOUR_KEY"`
`action_tweet="@me @ComcastCares @xfinity #comcast #speedtest Hey @Comcast when I'm paying for XXXMbps, why is my internet speed now at"`
`warning_tweet="@me Your internet has fallen below the warning limits, now at"`
`speedtest_cli_path="/your/path/to/speedtest-cli/speedtest_cli.py"`
`webserver_path="/your/path/to/automated-speedtests/website"`

`### SCRIPT ###`

`DATE=$(date +%F)`
`# check if the daemon is running`
`if [ -f "$DIRTT/lock/update_daemon.lock" ] ; then`
	`STARTSTOPDAEMON="true"`
`else`
	`STARTSTOPDAEMON="false"`
`fi`
`cd $DIRGIT`
`git fetch origin`
`reslog=$(git log HEAD..origin/master --oneline)`
`if [ "${reslog}" != "" ] ; then`
	`# there are new changes: completing the pull`
	`git merge origin/master`
	`# shut down the update daemon if needed`
	`$STARTSTOPDAEMON && /sbin/start-stop-daemon -K -p $DIRTT/lock/update_daemon.lock`
	`cd "$(dirname $DIRTT)"`
	`# back up current install files...`
	`tar -czf "$DIRBK/tt-rss-${DATE}.tar.gz" "$(basename $DIRTT)"`
	`# ... and delete backups older than 2 weeks`
	`find $DIRBK -mtime +14 -exec rm {} \;`
	`# copy only modified files, except git related`
	`rsync -rvch --exclude=.git/ --exclude=.buildpath --exclude=.gitignore --exclude=.project $DIRGIT/ $DIRTT`
	`# always use new config file, maybe there are new parameters`
	`cp $DIRTT/config.php-dist $DIRTT/config.php`
	`# change config file to personalized settings`
	`sed -i "/warning_limit/ s#60#$warning_limit#" $DIRTT/speedtest_bot.py`
	`sed -i "/action_limit/ s#50#$action_limit#" $DIRTT/speedtest_bot.py`
	`sed -i "/interval/ s#1800#$interval#" $DIRTT/speedtest_bot.py`
	`sed -i "/TOKEN/ s#""#$TOKEN#" $DIRTT/speedtest_bot.py`
	`sed -i "/TOKEN_KEY/ s#""#$TOKEN_KEY#" $DIRTT/speedtest_bot.py`
	`sed -i "/CON_SEC/ s#""#$CON_SEC#" $DIRTT/speedtest_bot.py`
	`sed -i "/CON_SEC_KEY/ s#""#$CON_SEC_KEY#" $DIRTT/speedtest_bot.py`
	`sed -i "/action_tweet/ s#@ISP @me My internet has fallen significantly below what I pay for, now at#$action_tweet#" $DIRTT/speedtest_bot.py`
`sed -i "/warning_tweet/ s#@ISP @me My internet has fallen significantly below what I pay for, now at#$warning_tweet#" $DIRTT/speedtest_bot.py`
	`sed -i "/speedtest_cli_path/ s#/path/to/speedtest_cli.py#$speedtest_cli_path#" $DIRTT/speedtest_bot.py`
	`sed -i "/webserver_path/ s#/path/to/webserver#$webserver_path#" $DIRTT/speedtest_bot.py`

	`# start the update daemon if needed`
	`$STARTSTOPDAEMON && /sbin/start-stop-daemon -b -c www-data:www-data -S -x /usr/bin/php $DIRTT/update_daemon2.php -- --feeds --quiet`
	`echo SpeedTest-Bot: update executed, check configuration`
`else`
	`echo SpeedTest-Bot: no update required`
`fi`