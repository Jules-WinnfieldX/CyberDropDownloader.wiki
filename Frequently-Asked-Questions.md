# What does this do?

As the name suggests, this is a mass downloader for the sites listed above. It supports resumable downloading (you can close and reopen the program at any time and it will pick up where it left off).

# The screen is flickering when downloading

You can likely blame microsoft for this one and how ancient the traditional command prompt is. If you are windows 10 I highly suggest you install and use Windows Terminal to run Cyberdrop-DL. Terminal is the default on Windows 11. For those on a version of windows lower than windows 10, or for those than don't wish to install a new application, enable `--hide-new-progress` or set `hide_new_progress` to true in the config. This will go back to a more traditional download screen like that which was seen in V3. 

# Cyberdrop-dl is not a recognized internal command

This is most often caused by python not being included on path. Make sure you ticked the box for 'add python to path' during installation. (see the readme)

If that didn't work, follow what another user did:

"I don't know if this will help anyone having my issue, but after 2 reinstalls of python with path selected I was still receiving cyberdrop-dl not recognized error. So I ran python -m pip list -v , in cmd to see where cyperdrop was like was mentioned a few pages back. Then I went to AppData\Roaming\Python\Python310\site-packages and I removed the 2 cyperdrop folders that were in there. I then opened cmd and ran pip install cyberdrop-dl. Now the scraper works for me."

If you are on mac, you may have to follow the steps on this page:
https://techpp.com/2021/09/08/set-path-variable-in-macos-guide/


# How do I add my forum login details to the program?

After running Cyberdrop-DL once, you can put in the username and password into the config.yaml file, and change Apply_Config to true.

*Simpcity is used as an example here.
Alternatively, If you are running it from the command line you add the --simpcity-username and --simpcity-password arguments. If you are running from a start file you change the line that just says `cyberdrop-dl` to read `cyberdrop-dl --simpcity-username "USERNAME" --simpcity-password "PASSWORD"`





# JDownloader2 Connection:

In JDownloader2, go to settings, then MyJDownloader. Create an account then login, supply the credentials and the device name to Cyberdrop-DL


# How to update:

If you are using one of the provided start files, it should do so automatically, if it doesn't open up terminal or command prompt and do the following:

`pip install --upgrade cyberdrop-dl`

if you are on mac you may need to do the following:

`pip3 install --upgrade cyberdrop-dl`