# What does this do?

This is a bulk downloader for the [supported sites](https://github.com/Jules-WinnfieldX/CyberDropDownloader/wiki/Supported-Domains). It supports resumable downloading (you can close and reopen the program at any time and it will pick up where it left off), and keeps track of your download history to avoid downloading files you've already downloaded in the past.

# How to update:

If you are using one of the provided start files, it should do so automatically, if it doesn't open up terminal or command prompt and do the following:

`pip install --upgrade cyberdrop-dl`

if you are on mac you may need to do the following:

`pip3 install --upgrade cyberdrop-dl`

# Why are all the files skipped / how do I redownload files?

By default Cyberdrop-DL keeps track of your download history and will skip all files that you've downloaded in the past to avoid duplicates. You can turn off the behavior by using the --ignore-history cli arg, or ignore_history in the config.

# The screen is flickering when downloading

You can likely blame microsoft for this one and how ancient the traditional command prompt is. If you are windows 10 I highly suggest you install and use Windows Terminal to run Cyberdrop-DL. Terminal is the default on Windows 11. For those on a version of windows lower than windows 10, or for those than don't wish to install a new application, enable `--hide-new-progress` or set `hide_new_progress` to true in the config. This will go back to a more traditional download screen like that which was seen in V3. 

# Cyberdrop-dl is not a recognized internal command

This is most often caused by python not being included on path. Make sure you ticked the box for 'add python to path' during installation. (see the readme). Your best option is to uninstall all versions of Python you have installed, and reinstall it. **You cannot use Python from the windows store**

If you are on mac, you may have to follow the steps on this page:
https://techpp.com/2021/09/08/set-path-variable-in-macos-guide/

# How do I add my forum login details to the program?

After running Cyberdrop-DL once, you can put in the username and password into the config.yaml file, and change Apply_Config to true.

*socialmediagirls is used as an example here.
Alternatively, If you are running it from the command line you add the --socialmediagirls-username and --socialmediagirls-password arguments. If you are running from a start file you change the line that just says `cyberdrop-dl` to read `cyberdrop-dl --socialmediagirls-username "USERNAME" --socialmediagirls-password "PASSWORD"`

# How do I get the XF_Session cookie value for SimpCity forum scraping?

NOTE:

**Ensure that the IP address you used to create your cookie is the same one you're using for downloading. This is particularly important if you're using a different machine for your scraping. If you continue to have problems, you could attempt to match your user agent in the configuration with the one that was used to generate the cookie, or vice versa.**


You will need a cookie exporting tool for your browser. In this instance I'm going to use CookieBro (available here: [FireFox](https://addons.mozilla.org/en-CA/firefox/addon/cookiebro/), [Chrome](https://chrome.google.com/webstore/detail/cookiebro/lpmockibcakojclnfmhchibmdpmollgn))

**You are going to open SimpCity in your browser, make sure you are logged in**. You are then going to click the CookieBro icon, and click "Cookie Editor"

![cookie-editor](https://i.imgur.com/FVUWkbH.png)

In the editor tab, you are going to search for SimpCity

![Search for SC](https://i.imgur.com/2tGZ3mM.png)

You are going to right click the **SimpCity.su line (not *.simpcity.su, not www.simpcity.su)**, and click export cookie. 

![Export Cookie](https://i.imgur.com/2jHkhMJ.png)

Open the file that downloads.

![Open File](https://i.imgur.com/QSyqp2m.png)

Scroll down till you see this section, then copy the Value to your Cyberdrop-DL config file.

![Copy value](https://i.imgur.com/8uGfRbF.png)


# Are downloads ordered when they are downloaded? Is there a way to order them?

Cyberdrop-DL prioritizes speed above all else. Download order should be considered random, and there is no way for you to change that.

# Why are the filenames the way they are?

Filenames are taken from the website you are trying to download from. Blame whoever uploaded it.

# JDownloader2 Connection:

In JDownloader2, go to settings, then MyJDownloader. Create an account then login, supply the credentials and the device name to Cyberdrop-DL