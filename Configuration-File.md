## Variables
* **username**: String, username for transmission-server.
* **password**: String, password for transmission-server.
* **ip**: String, ip address of transmission-server.
* **local_timezone**: String, your local timezone, see this [list of pytz time zones](https://gist.github.com/heyalexej/8bf688fd67d7199be4a1682b3eec7568) for valid timezones, I recommend using the Etc/GMT+N format.
* **timer**: Integer (default=300), seconds to wait between new releases checks.
* **enable_logger**: Boolean (default=true), enables or disables the logger, recommended if you launch this command automatically at system startup.
* **log_file**: String, path to your log file, it's best to use absolute paths.
* **log_size_limit**: Integer (default=5), size limit for log files in MB.
* **log_backups**: Integer (default=2), when a log file reaches its size limit it creates a backup file, this field specifies the maximun number of backups it can create.
* **feeds**: This structure stores the feeds you want to check, see the example for reference, feeds follow this structure:
    * **url**: String, base url of RSS feed.
    * **additional_argument**: String (default=""), additional argument for RSS feed, leave blank if there are not.
    * **torrents**: This structure stores the torrents you want, see the example for reference, all fields are composed of two variables:
        * String, name of the torrent you want to check releases for.
        * String (default=NA), Stores last time downloaded, write NA if it's the first time you download it.

    _NOTE: the name of the torrent does not need to be exact as this script will download all releases that contain this String, but keep in mind that it will treat them as the same torrent, so it´s best to be specific._

## Example config.json
```
{
  "username": "username",
  "password": "username",
  "ip": "127.0.0.1",
  "local_timezone": "CET",
  "timer": "300",
  "enable_logger": true,
  "log_file": "rsstorrentdownloader.log",
  "log_size_limit": 5,
  "log_backups": 2,
  "feeds": {
    "feed1": {
      "url": "http://www.url1.com/rss.php?arg=",
      "additional_argument": "all",
      "torrents": {
        "torrent1": "NA",
        "torrent2": "NA",
        "torrent3": "NA"
      }
    },
    "feed2": {
      "url": "http://www.url2.com/rss.php?arg=",
      "additional_argument": "all",
      "torrents": {
        "torrent4": "NA",
        "torrent5": "NA",
        "torrent6": "NA"
      }
    }
  }
}
```