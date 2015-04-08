## Raspberry Pi Configuration Required to Run Furzedown Tweets TwitterBot

### Set up SFTP on Pi:
This is the easiest way to get files on/off the Pi from a PC
http://www.techrapid.co.uk/raspberry-pi/setup-ftp-server-raspberry-pi-vsftpd/

    sudo apt-get update
    sudo apt-get install vsftpd

Then use FileZilla etc - note that vsftpd uses SFTP

### Tweepy
https://github.com/tweepy/tweepy

    sudo apt-get install python-setuptools
    sudo easy_install pip
    sudo pip install tweepy

### Cron Jobs

    sudo crontab -e
    */15 * * * * sudo nano python /home/pi/jules/retweet/furzedown/retweet.py
    00 00 * * * sudo nano python /home/pi/jules/retweet/furzedown/friend-followers.py