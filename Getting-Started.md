[⚠️] **This guide is written for S'argo `v2.8` and above**. For any version lower than `v2.8`, the previous getting-started guide can be found [**here**](https://github.com/Expugn/S-argo/wiki/Getting-Started-(v2.7-and-below)).  
[⚠️] **This guide is written for Windows operating systems. Mac OSX and Linux may be different.**

----- 
###### Table of Contents
1. Downloading S'argo 
2. Creating A New Discord Application
3. Starting Up S'argo For The First Time
4. Starting Up S'argo For The Second Time
5. Updating
6. Notes
-----
## Downloading S'argo
[⚠️] The latest version and previous versions of S'argo can be found in the [**Releases page**](https://github.com/Expugn/S-argo/releases "Releases Page").  
[⚠️] For just the latest version, you can visit [**this link**](https://github.com/Expugn/S-argo/releases/latest).

> If you are unsure of which file to download, download the item boxed in red.  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started-2/1-1.PNG]]

When the download is complete, create a new folder and place the `Sargo.jar` that was in the .zip file you downloaded inside.

-----
## Creating A New Discord Application
[⚠️] If you are familiar with how to create a Discord application, skip to step 3.

Visit **https://discordapp.com/developers/applications/me** and login to your Discord account if you aren't logged in.

Click `New App` and give your application a name, description, and a cool profile picture. Click on `Create App` when you're done.  
>[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started-2/2-1.PNG]]

Scroll down and you should see a button that says `Create a Bot User`.  
Click that button and confirm your decision by clicking `Yes, do it!`.  
>[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started-2/2-2.PNG]]

You can now invite your application to your Discord server.  
To invite the bot, use the link below:
```
https://discordapp.com/oauth2/authorize?&client_id=[CLIENT-ID]&scope=bot&permissions=59392
```
Replace `[CLIENT-ID]` with the `Client ID` you can find under `APP DETAILS`  
>[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started-2/2-3.png]]

S'argo requires the following permissions to function normally:
```
Send Messages
Manage Messages
Embed Links
Attach Files
```
When inviting the bot to your server, make sure it has these permissions or access to a role with `Administrator`.

-----
## Starting Up S'argo For The First Time

-----
###### OPTIONAL STEP
If you prefer to see what's happening behind the scenes and are on a **Windows** based OS, you can create a `run.bat` file to start the bot with.
1. Open `Notepad.exe` and enter the following:
```
java -jar Sargo.jar
```
2. Click `File` -> `Save As`.
3. Change `Save as type:` to `All Files`.
4. Save the file as `run.bat` and put it in the same folder that `Sargo.jar` is in.

Now, instead of using `Sargo.jar` to start the bot you can use `run.bat`.

-----

Run `Sargo.jar` (or `run.bat` if you followed the optional step).

The program should create two new folders and a blank copy of `Login.xml`. Go to `/data/settings/` and open the `Login.xml` that's inside with your preferred text editor.

Replace `YOUR_BOT_TOKEN_HERE` with your Discord application's token.  
> If you are unsure of where to find the token, it is located where the red box is.  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started-2/3-1.PNG]]  
[⚠️] Your bot token is very important! Make sure to keep it safe from others. **Those who have access to your bot token can do very malicious things to your server if your bot has the permission to do so!**

Replace `BOT_OWNER_DISCORD_ID_HERE` with your Discord User ID.  
If you don't know what your Discord ID is, go to `User Settings` -> `Appearance` in your Discord client and turn on `Developer Mode` which is located under the `Advanced` category.  
Once `Developer Mode` is enabled, you can now right click your name/profile picture and click `Copy ID`.  
Paste the ID over `BOT_OWNER_DISCORD_ID_HERE`.

For `GitHubDataRepository`, leave it as is.

Once you are finished, save the file.

-----
## Starting Up S'argo For The Second Time

Run `Sargo.jar` (or `run.bat` if you followed the optional step) again.

If your `BotToken` is correct, you should (hopefully) see that your bot is online.

S'argo automatically downloads the latest `System` and `Item` images. You should see that a new `/images/` folder has been created. If you look inside, you should see that there are two folders `/images/Items/` and `/images/System/` with images inside. If you do, great; if not, then oops, guess something went wrong. Make sure you followed the instructions above carefully!

Wait! The setup process isn't done yet! Run the command `update r` to grab the latest `Banners.xml` file and all the new images automatically.  
[⚠️] To run a command, you can either mention your bot or use the default command prefix (`$`).  
So, you can either use `@YourBotName update r` OR `$update r`.

Once the update process is finished, the bot setup is now complete!

[⚠️] Before you let your server users go crazy, you should make sure your settings are all in place.  
Check out the [**Settings guide**](https://github.com/Expugn/S-argo/wiki/Settings) for tons of information on how to adjust the bot to your preference.

-----
## Updating
Overtime, there will be more updates to S'argo and the list of banners as *Sword Art Online: Memory Defrag* continues to update. To keep up to date with these updates, just follow these simple instructions.

###### Updating S'argo
1. Download the latest version the same way you downloaded it on step one of this guide.
2. Extract and replace your older `Sargo.jar` with the latest `Sargo.jar`.

###### Updating Banners
1. Run the `update` command.
2. Wait for the download to finish.

###### Other Possible Changes...
If an uncommon change (settings update, system file update, etc) has been made, you will be alerted about it in the change logs for the latest version. Instructions will be provided there, so make sure you read the change logs carefully.

-----
## Notes
> **DISCORD BOTS ONLY RUN AS LONG AS YOUR HOST MACHINE IS RUNNING**. If you are hosting this for a public server and would like to have it run 24/7, you'll need to either leave your computer on OR look into something like `Amazon AWS` to create a virtual machine to host your bot on.

> If you need a command list that's more advanced than the bot's built in help menu, [click here](https://github.com/Expugn/S-argo#commands "README.md #commands")!