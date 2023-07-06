## Arguments
If you know what you're doing, you can use the available options to adjust how the program runs.

You can read more about all of these options [here](https://github.com/Jules-WinnfieldX/CyberDropDownloader/wiki/Config-Options). As they directly correlate with the config options.

```
$ cyberdrop-dl -h
usage: cyberdrop-dl [-h] [-V] [-i INPUT_FILE] [-o OUTPUT_FOLDER] [--log-file LOG_FILE] [--threads THREADS] [--attempts ATTEMPTS] [--include-id] [--exclude-videos] [--exclude-images] [--exclude-audio] [--exclude-other] [--ignore-history] [--simpcity-username "USERNAME"] [--simpcity-password "PASSWORD"] [--skip SITE] [link ...]

Bulk downloader for multiple file hosts

positional arguments:
  link                  link to content to download (passing multiple links is supported)

optional arguments:
-h, --help                                         show this help message and exit
-V, --version                                      show program's version number and exit
-i INPUT_FILE, --input-file INPUT_FILE             file containing links to download
-o OUTPUT_FOLDER, --output-folder OUTPUT_FOLDER    folder to download files to

--config-file                   config file to read arguments from
--db-file                       history database file to write to
--errored-download-urls-file    csv file to write failed download information to
--errored-scrape-urls-file      csv file to write failed scrape information to
--log-file                      log file to write to
--output-last-forum-post-file   text file to output last scraped post from a forum thread for re-feeding into CDL
--unsupported-urls-file         csv file to output unsupported links into
--variable-cache-file           internal variables for CDL are stored here

--exclude-audio         skip downloading of audio files
--exclude-images        skip downloading of image files
--exclude-other         skip downloading of images
--exclude-videos        skip downloading of video files
--ignore-cache          ignores previous runs cached scrape history
--ignore-history        ignores previous download history
--only-hosts            only allows downloads and scraping from these hosts
--skip-coomer-ads       enabling this, will remove advertisements for other models pages from scrapes of a profile.
--skip-hosts            doesn't allow downloads and scraping from these hosts

--allow-insecure-connections            allows insecure connections from content hosts
--attempts                              number of attempts to download each file
--block-sub-folders                     block sub folders from being created
--disable-attempt-limit                 disables the attempt limitation
--filesize-maximum-images               maximum filesize for images (in bytes)
--filesize-maximum-videos               maximum filesize for videos (in bytes)
--filesize-maximum-other                maximum filesize for other files (in bytes)
--filesize-minimum-images               minimum filesize for images (in bytes)
--filesize-minimum-videos               minimum filesize for videos (in bytes)
--filesize-minimum-other                minimum filesize for other files (in bytes)
--include-id                            include the ID in the download folder name
--max-concurrent-threads                number of threads to download simultaneously
--max-concurrent-domains                number of domains to download simultaneously
--max-concurrent-albums                 number of albums to download simultaneously
--max-concurrent-downloads-per-domain   number of simultaneous downloads per domain
--max-filename-length                   maximum filename length
--max-folder-name-length                maximum folder name length
--skip-download-mark-completed          sets the scraped files as downloaded without downloading
--output-errored-urls                   sets the failed urls to be output to the errored urls file
--output-unsupported-urls               sets the unsupported urls to be output to the unsupported urls file
--proxy                                 HTTP/HTTPS proxy used for downloading, format [protocol]://[ip]:[port]
--remove-bunkr-identifier               removes the bunkr added identifier from output filenames
--required-free-space                   required free space (in gigabytes) for the program to run

--sort-downloads        sorts downloaded files after downloads have finished
--sort-directory        folder to download files to
--sorted-audio          schema to sort audio
--sorted-images         schema to sort images
--sorted-others         schema to sort other
--sorted-videos         schema to sort videos

--connection-timeout    number of seconds to wait attempting to connect to a URL during the downloading phase
--ratelimit             this applies to requests made in the program during scraping, the number you provide is in requests/seconds
--read-timeout          number of seconds to wait for data to be read from a URL during the downloading phase
--throttle              this is a throttle between requests during the downloading phase, the number is in seconds

--output-last-forum-post        outputs the last post of a forum scrape to use as a starting point for future runs
--scrape-single-post            scrapes a single post from a forum thread
--separate-posts                separates forum scraping into folders by post number

--gofile-api-key                api key for premium gofile
--gofile-website-token          website token for gofile
--imgur-client-id               client id for imgur
--pixeldrain-api-key            api key for premium pixeldrain
--reddit-personal-use-script    client id for reddit
--reddit-secret                 client secret for reddit
--reddit-username               username to login to reddit
--reddit-password               password to login to reddit
--nudostar-username             username to login to nudostar
--nudostar-password             password to login to nudostar
--simpcity-username             username to login to simpcity
--simpcity-password             password to login to simpcity
--socialmediagirls-username     username to login to socialmediagirls
--socialmediagirls-password     password to login to socialmediagirls
--xbunker-username              username to login to xbunker
--xbunker-password              password to login to xbunker

--apply-jdownloader     enables sending unsupported URLs to a running jdownloader2 instance to download
--jdownloader-username  username to login to jdownloader
--jdownloader-password  password to login to jdownloader
--jdownloader-device    device name to login to for jdownloader

--hide-new-progress             disables the new rich progress entirely and uses older methods
--hide-overall-progress         removes overall progress section while downloading
--hide-forum-progress           removes forum progress section while downloading
--hide-thread-progress          removes thread progress section while downloading
--hide-domain-progress          removes domain progress section while downloading
--hide-album-progress           removes album progress section while downloading
--hide-file-progress            removes file progress section while downloading
--refresh-rate                  changes the refresh rate of the progress table
--visible-rows-threads          number of visible rows to use for the threads table
--visible-rows-domains          number of visible rows to use for the domains table
--visible-rows-albums           number of visible rows to use for the albums table
--visible-rows-files            number of visible rows to use for the files table

```