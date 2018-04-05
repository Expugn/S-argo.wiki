**This guide is for v2 of S'argo. If you have an existing v1 S'argo folder, please read [this guide](https://github.com/Expugn/S-argo/wiki/Updating-From-v1-to-v2 "v1 to v2 Update Guide").**

[⚠️] This guide was written for S'argo `v2.7` and below. For any version higher than `v2.7`, a revised guide can be found [here](https://github.com/Expugn/S-argo/wiki/Getting-Started).

**This guide is written for Windows operating systems. Mac OSX and Linux may be different.**

## Step 1: Downloading the Files
Download the latest version of the following files:
* `S.argo.v[version].zip`
* `new_Settings_([version]).xml`

You can find all the files you need in the [Releases](https://github.com/Expugn/S-argo/releases "Releases Page") page.

Put the files in a new folder.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/1-1.PNG]]

## Step 2: Creating a New Discord App
**If you already know how to create a Discord App/have an existing one, skip to Step 3**

Visit https://discordapp.com/developers/applications/me and login if you aren't logged in.

Click "New App" and give your app a name, description, and a cool profile picture.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/2-1.PNG]]

Once you're done, hit "Create App".

Scroll down and you should see a button that says "Create a Bot User"; click that button and confirm your decision.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/2-2.PNG]]

You should now see "APP BOT USER" details. Take note of the token.

To invite the bot to your server, use the link below:

`https://discordapp.com/oauth2/authorize?&client_id=[client ID]&scope=bot&permissions=59392`

Replace `[client ID]` with the Client ID you can find under "APP DETAILS".

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/2-3.PNG]]

S'argo requires the following permissions to operate:
```
Send Messages
Manage Messages
Embed Links
Attach Files
```
When inviting the bot to your server, make sure it has these permissions!

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/2-4.PNG]]

## Step 3: Editing your Settings.xml
Using any text editing software, open up the `new_Settings_([version]).xml` file that you downloaded on Step 1.

In the `BotSettings` category, replace **YOUR_BOT_TOKEN_HERE** with the token that you obtained from Step 2.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/3-1.PNG]]

Replace **BOT_OWNER_DISCORD_ID_HERE** with your Discord user ID.  
If you don't know what your Discord ID is, go to "User Settings" > "Appearance" in your Discord client and turn on
"Developer Mode" which is located under the "Advanced" category.  
Once Developer Mode is enabled, you can now right click your name/profile picture and click "Copy ID".  
Paste the ID over **BOT_OWNER_DISCORD_ID_HERE**.

Modify any settings as you please in the file. There should be comments in the file that explain what each setting does.

When you are done modifying settings, save the file and rename it to be `Settings.xml`.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/3-2.PNG]]

## Step 4: Setting Up The Bot
Create a new folder named `data` in the new folder you made in Step 1.

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/4-1.PNG]]

Move the `Settings.xml` file into the `/data/` folder.

Extract the contents of the `S.argo.v[version].zip` file and keep `Sargo.jar` file in the same folder.

Your bot folder should now look like the following:
```
/data/
    Settings.xml
Sargo.jar
```

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/4-2.PNG]]

[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/4-3.PNG]]

## Step 5: Starting Up The Bot
-----
###### OPTIONAL STEP  
If you prefer to see what's happening behind the scenes and are on a Windows based OS, you can create a `.bat` file to start the bot with.  
1. Open Notepad and type `java -jar Sargo.jar`.  
2. Click File -> Save As.  
3. Change `Save as type:` to `All Files`.  
4. Save the file as `run.bat` and put it in the same folder where `Sargo.jar` is.

Now, instead of using `Sargo.jar` you can use `run.bat` to start the bot.

-----

Run `Sargo.jar` (or `run.bat` if you followed the optional step); You should (hopefully) see that your bot is online.

S'argo automatically downloads the latest **System** and **Item** images. You should see that  
there a new `/images/` folder has been created. If you look inside, you should see that there
are two folders named `/images/Items/` and `/images/System/` with images inside. If you do, great; if not, then
oops, something went wrong. Make sure you followed the instructions above carefully!

Wait! We aren't done yet! Run the command `update r` to grab the Banners.xml file and all the
new images automatically.

How you call the bot to run the `update r` command depends on how you modified your `Settings.xml` file.

If your `Settings.xml` file looks like:  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/5-1.PNG]]

Then call the bot like so:  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/5-2.PNG]]

If your `Settings.xml` file looks like:  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/5-3.PNG]]

Then call the bot like so:  
[[https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/wiki/getting-started/5-4.PNG]]

Once the download is finished, the bot setup is now complete!

-----

> **NOTE: DISCORD BOTS ONLY RUN AS LONG AS YOUR HOST MACHINE IS RUNNING**. If you are hosting this for a public server and would like to have it run 24/7, you'll need to either leave your computer on OR look into something like Amazon AWS to create a virtual machine to host your bot on.

> If you need a command list that's more advanced than the bot's built in help menu, [click here](https://github.com/Expugn/S-argo#commands "README.md #commands")!

> For help with updating the bot or grabbing the latest banners, [read this guide](https://github.com/Expugn/S-argo/wiki/Updating "S'argo Updating Guide").