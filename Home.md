## Raspberry Pi Configuration Required to Run Furzedown Tweets TwitterBot

### Set up SFTP on Pi:
http://www.techrapid.co.uk/raspberry-pi/setup-ftp-server-raspberry-pi-vsftpd/

    sudo apt-get update
    sudo apt-get install vsftpd

### Tweepy
https://github.com/tweepy/tweepy

    sudo apt-get install python-setuptools
    sudo easy_install pip
    sudo pip install tweepy

### Cron Jobs

    sudo crontab -e
    */15 * * * * /home/pi/jules/retweet/furzedown/retweet.py