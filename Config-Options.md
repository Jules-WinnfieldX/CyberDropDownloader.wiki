# Apply Config

When set to true, the program will use all the options specified in the config file.

***

# Authentication
## gofile_api_key

If you have a premium gofile account, you can get an API token to use for downloading with Cyberdrop-DL. You can do that [here](https://gofile.io/myProfile). Giving this key to Cyberdrop-DL will allow it to use your premium status to download files for you.

## gofile_website_token

Allows you to manually specify the website token used to scrape gofile.

## pixeldrain_api_key

If you have a premium pixeldrain account, you can create an API key to use for downloading with Cyberdrop-DL. You can do that [here](https://pixeldrain.com/user/api_keys). Giving this key to Cyberdrop-DL will allow it to use your premium status to download files for you.

## imgur_client_id

If you want to scrape imgur albums, you need to supply a client id. You will need to generate one here https://api.imgur.com/oauth2/addclient

## nudostar_username & nudostar_password

You can provide your forum login (required for forum scraping) to the program to allow forum scraping (scrape all the contained links in a thread). 

To avoid issues credentials should be provided with single quotes:
```
      nudostar_password: 'test-password'
      nudostar_username: 'test-account'
```

## reddit_personal_use_script & reddit_secret & reddit_username & reddit_password

If you want to scrape reddit content, you need to supply all four of these items. You can generate the client id and secret here: https://www.reddit.com/prefs/apps

```
      reddit_password: 'test-password'
      reddit_personal_use_script: 'test_client_id'
      reddit_secret: 'test_reddit_secret
      reddit_username: 'test-account'
```

## simpcity_username & simpcity_password

You can provide your forum login (required for forum scraping) to the program to allow forum scraping (scrape all the contained links in a thread). 

To avoid issues credentials should be provided with single quotes:
```
      simpcity_password: 'test-password'
      simpcity_username: 'test-account'
```


## socialmediagirls_username & socialmediagirls_password

You can provide your forum login (required for forum scraping) to the program to allow forum scraping (scrape all the contained links in a thread). 

To avoid issues credentials should be provided with single quotes:
```
      socialmediagirls_password: 'test-password'
      socialmediagirls_username: 'test-account'
```

## xbunker_username & xbunker_password

You can provide your forum login (required for forum scraping) to the program to allow forum scraping (scrape all the contained links in a thread). 

To avoid issues credentials should be provided with single quotes:
```
      xbunker_password: 'test-password'
      xbunker_username: 'test-account'
```

***

# Files
## db_file

This will be the name of the sqlite3 file that is generated to store download and caching history. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/download_history.sqlite`

## errored_download_urls_file

This will be the name of the csv file that is generated to store errored download information. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/Errored_Download_URLs.csv`

## errored_scrape_urls_file

This will be the name of the csv file that is generated to store errored scrapeinformation. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/Errored_Scrape_URLs.csv`

## input_file

This will be the name of the text file that is read to determine what URLs to download. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/URLs.txt`

All links entered into the URLs.txt file need to be complete (contain https://).

## log_file

This will be the name of the text file that is generated to store runtime information from Cyberdrop-DL. You will be asked for this with issue submissions. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/downloader.log`

## output_folder

This will be the name of the directory that Cyberdrop-DL will download files to. It can be provided as a simple folder name (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/downloads`

## output_last_forum_post_file

This will be the name of the text file that is generated to store the last scraped post from a forum thread. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/URLs_last_post.txt`

This file can be used to replace the URLs.txt file so you can start off scraping where you last scraped to in the event of new posts.

## unsupported_urls_file

This will be the name of the csv file that is generated to store unsupported links that the program comes across. It can be provided as a simple filename (as the default is) and will be put in the same folder as where you are running Cyberdrop-DL, or you can specify a path such as `c:/Unsupported_URLs.csv`

## variable_cache_file

Cyberdrop-DL will use this file to store some internal variables in that will be accessed by the program.

***

# Forum_Options
## output_last_forum_post

When this is set to true, Cyberdrop-DL will output the last scraped post url for every thread it goes through to the file specified in output_last_forum_post_file.

## scrape_single_post

When this is set to true, Cyberdrop-DL only scrape a single forum post. If a post-# isn't provided in the URL it will be the first post in the thread.

## separate_posts

When this is set to true, Cyberdrop-DL will split the scraped downloads from forum threads by post. This means for post number 96545 it'll output everything it downloads from links in that post to a folder entitled post-96545 in the threads folder.

***

# Ignore
## exclude_audio

When this is set to true, Cyberdrop-DL will skip downloading any post that is an audio file. This is currently defined as any of the following file extensions: `'.mp3', '.flac', '.wav', '.m4a'`

## exclude_images

When this is set to true, Cyberdrop-DL will skip downloading any post that is an image file. This is currently defined as any of the following file extensions: `'.jpg', '.jpeg', '.png', '.gif', '.gifv', '.webp', '.jpe', '.svg', '.jfif', '.tif', '.tiff', '.jif'`

## exclude_videos

When this is set to true, Cyberdrop-DL will skip downloading any post that is a video file. This is currently defined as any of the following file extensions: `'.mpeg', '.avchd', '.webm', '.mpv', '.swf', '.avi', '.m4p', '.wmv', '.mp2', '.m4v', '.qt', '.mpe', '.mp4', '.flv', '.mov', '.mpg', '.ogg', '.mkv', '.mts', '.ts', '.f4v'`

## exclude_other

When this is set to true, Cyberdrop-DL will skip downloading any post that is an "other" file. This is currently defined as any extension that does not fall in one of the other categories. An example of this would be a '.zip' file.

## ignore_cache

When this is set to true, the program will ignore it's cache and do a fresh scrape. The cache currently only applies to Kemono and Coomer.

## ignore_history

When this is set to true, the program will ignore it's download history. It will allow the program to download files it has already downloaded in the past. The download history applies to all sites.

## only_hosts

Entries into skip_hosts will tell the program specific sites to exclusively scrape (and subsequently download from). 

The current available options for this are: `"anonfiles", "bayfiles", "bunkr", "coomer.party", "coomer.su", "cyberdrop", "cyberfile", "e-hentai", "erome", "fapello", "gfycat", "gofile", "hgamecg", "img.kiwi", "imgbox", "imgur", "jpg.church", "jpg.fish", "jpg.fishing", "jpg.pet", "gallery.deltaporno.com", "kemono.party", "kemono.su", "lovefap", "nsfw.xxx", "pimpandhost", "pixeldrain", "pixl.li", "postimg", "saint", "reddit", "redd.it", "nudostar", "simpcity", "socialmediagirls", "xbunker", "xbunkr"`


If you wanted to only download from erome and gfycat links you'd set `only_hosts: ['erome', 'gfycat']`

## skip_coomer_ads

Enabling this will attempt to skip scraping of ads for those who you are not attempting to scrape (ads that were on model feeds)

## skip_hosts

Entries into skip_hosts will tell the program specific sites to ignore while scraping (and subsequently downloading). 

The current available options for this are: `"anonfiles", "bayfiles", "bunkr", "coomer.party", "coomer.su", "cyberdrop", "cyberfile", "e-hentai", "erome", "fapello", "gfycat", "gofile", "hgamecg", "img.kiwi", "imgbox", "imgur", "jpg.church", "jpg.fish", "jpg.fishing", "jpg.pet", "gallery.deltaporno.com", "kemono.party", "kemono.su", "lovefap", "nsfw.xxx", "pimpandhost", "pixeldrain", "pixl.li", "postimg", "saint", "reddit", "redd.it", "nudostar", "simpcity", "socialmediagirls", "xbunker", "xbunkr"`


If you wanted to skip erome and gfycat links you'd set `skip_hosts: ['erome', 'gfycat']`

## skip_coomer_ads

Enabling this, will remove advertisements for other models pages from scrapes of a profile.

***

# JDownloader
## apply_jdownloader

When this is set to true, the program will send unsupported links to jdownloader to be downloaded. It will also send the download path.

## jdownloader_device

Under JDownloader 2 settings -> MyJDownloader

You will set an email, password, and device name (then connect). You will put the device name here. 

## jdownloader_username

Under JDownloader 2 settings -> MyJDownloader

You will set an email, password, and device name (then connect). You will put the email here. 

## jdownloader_password

Under JDownloader 2 settings -> MyJDownloader

You will set an email, password, and device name (then connect). You will put the password here. 

***

# Progress_Options
## hide_new_progress

This can be used to go back to a less colorful, simpler progress monitoring page that uses tqdm.

## hide_album_progress

When this is set to true, the album panel during downloading will be hidden.

## hide_domain_progress

When this is set to true, the domain panel during downloading will be hidden.

## hide_file_progress

When this is set to true, the file panel during downloading will be hidden.

## hide_forum_progress

When this is set to true, the forum panel during downloading will be hidden.

## hide_overall_progress

When this is set to true, the overall panel during downloading will be hidden.

## hide_thread_progress

When this is set to true, the thread panel during downloading will be hidden.

## refresh_rate

Controls the refresh rate of the progress table

***

# Ratelimiting
## connection_timeout

This is how many seconds the program will wait while trying to connect to a URL before abandoning.

## ratelimit

This will set the rate-limiter to requests made in the program during scraping, the number you provide is in requests/seconds.

## read_timeout

This is the number of seconds cyberdrop-dl will wait before abandoning a connection when it's in the read stage (only during downloads). When a connection is abandoned it will be retried, the retry count will only increase if the size of the partial file did not increase in the last attempt.

## throttle

The default time to wait between HTTP requests to a each domain.

***

# Runtime

## allow_insecure_connections

Setting this to true disables SSL and certificate verification when downloading.

## attempts

This is the number of attempts the program will make to download each file.

## block_sub_folders

This stops the program from making sub-directories while downloading. It'll only be one level deep within the download directory.

## disable_attempt_limit

When this is set to true, the program will try infinitely to download a file. 

## filesize_maximum_images

This specifies that maximum file size that Cyberdrop-DL is allowed to download for images. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## filesize_maximum_videos

This specifies that maximum file size that Cyberdrop-DL is allowed to download for videos. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## filesize_maximum_other

This specifies that maximum file size that Cyberdrop-DL is allowed to download for other file types. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## filesize_minimum_images

This specifies that minimum file size that Cyberdrop-DL is allowed to download for images. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## filesize_minimum_videos

This specifies that minimum file size that Cyberdrop-DL is allowed to download for videos. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## filesize_minimum_other

This specifies that minimum file size that Cyberdrop-DL is allowed to download for other file types. 0 default is no limit. This is measured in bytes.

1 kb = 1024 bytes

1 mb = 1048576 bytes

1 gb = 1073741824 bytes

## include_id

When this is set to true, the program will use part of the URL as a part of the file directory (only applies to certain sites), this can be useful when you want to keep separate albums with the same name.

## max_concurrent_threads

When this is set to a non-zero value, it'll limit the number of forum threads that are downloaded simultaneously. (Loose files, counts as a singular forum thread)

## max_concurrent_domains

When this is set to a non-zero value, it'll limit the number of domains that are downloaded simultaneously.

**WARNING** Setting this value will break domain downloads across forum threads. If a domain is under two threads, and this is set, they both count towards this limit.

## max_concurrent_albums

When this is set to a non-zero value, it'll limit the number of albums that are downloaded simultaneously.

## max_concurrent_downloads_per_domain

This limits the number of simultaneous downloads per domain (default is 4 per domain). Some domains have restrictions that cannot be changed due to rate limiting, this will not always be followed.

## max_filename_length

The length to which Cyberdrop-DL will trim filenames. This doesn't take into account file collision avoidance through bracketed integer iteration (`1 (1).jpg`)

## max_folder_name_length

The length to which Cyberdrop-DL will trim folder names.

## output_errored_urls

When this is set to true, the program will output errored urls while downloading to the errored_urls_file.

## output_unsupported_urls

When this is set to true, the program will output unsupported urls while scraping to the unsupported_urls_file.

## proxy 

Optional HTTP/HTTPS proxy used for downloading, format [protocal]://[ip]:[port]

## remove_bunkr_identifier

All files hosted on bunkr add an ID to the filename. For example, 1.jpg becomes 1-bfdhejde.jpg. When this is set to true, the program will remove the ID and correct to the original filename.

## required_free_space

This is the amount of space required (in GB) for the program to be allowed to run/continue downloading

## skip_download_mark_completed

When this is set to true, the program will set everything it scrapes to completed in the DB and won't download the files. This can be used to avoid specific albums that may repeat across sites.

***

# Sorting
## sort_downloads

When this is set to true, the program will sort all downloads in the download folder using the schema provided in the rest of the sorting options

Filename collisions are solved by renaming files, if you have three 1.jpg files they will become: "1.jpg", 1 "(1).jpg", "1 (2).jpg"

## sort_directory

This is the output folder for sorted files

## sorted_audio

This is used to denote the location where you want audio files to be sorted to. This can be any directory.

When `{sort_dir}` is used in the directory name, it will be replaced with what is provided by sort_directory.
When `{base_dir}` is used in the directory name, it will be replaced with the highest folder name being handled in the downloads directory (For a thread, it'll replace with the thread name)

## sorted_images

This is used to denote the location where you want image files to be sorted to. This can be any directory.

When `{sort_dir}` is used in the directory name, it will be replaced with what is provided by sort_directory.
When `{base_dir}` is used in the directory name, it will be replaced with the highest folder name being handled in the downloads directory (For a thread, it'll replace with the thread name)

## sorted_others

This is used to denote the location where you want other files to be sorted to. This can be any directory.

When `{sort_dir}` is used in the directory name, it will be replaced with what is provided by sort_directory.
When `{base_dir}` is used in the directory name, it will be replaced with the highest folder name being handled in the downloads directory (For a thread, it'll replace with the thread name)

## sorted_videos

This is used to denote the location where you want video files to be sorted to. This can be any directory.

When `{sort_dir}` is used in the directory name, it will be replaced with what is provided by sort_directory.
When `{base_dir}` is used in the directory name, it will be replaced with the highest folder name being handled in the downloads directory (For a thread, it'll replace with the thread name)
