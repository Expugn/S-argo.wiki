If you have an existing S'argo v1 folder, it should look similar to this:
```
/data/
    /Users/
    Banners.xml
    Settings.xml
/images/
    /Characters/
    /Items/
    /Miscellaneous/
    /Scout Backgrounds/
    /Weapons/
S-argo.jar
```
Download the latest .jar file through releases and place it in the appropriate location like normal.

With v2 of S'argo, you can no longer grab the latest Settings.xml via `update settings`. Instead, the Settings.xml file  
will be provided in the releases along with the .jar file.

Modify the settings file with your desired settings and rename it to `Settings.xml` and place it in the appropriate  
location.

Delete **ALL** files/folders in your `/images/` folder. Your folder should now look like:
```
/data/
    /Users/
    Banners.xml
    Settings.xml
/images/
Sargo.jar
```

Start up the bot; two new folders `/images/System/` and `/images/Items/` should be created in your empty `/images/` folder.

Run the command `update r` to download the latest `Banners.xml` and all the required images.

You have now successfully updated to v2.