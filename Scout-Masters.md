### Warning! You are now entering _uncharted territory_. Proceeding forward may cause issues with your bot that have not been tested. Tread carefully!

"_**Scout Masters**_" refers to the person in the EmbedMessage thumbnail that you see when scouting.  
By default, the _**Scout Master**_ is Argo, who is the one who manages the scouts in-game.

If you wish to change the scout master that the bot uses, follow these instructions:
## Step 1: Grabbing The File Template
The Scout Master file template can be found [here](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Argo.xml "Scout Master File Template"). We'll be continuing forward by modifying this example file.

From here, you can just skip to Step 5 if you want to figure it out on your own with the comments provided in the file template, but feel free to continue forward to see how to do it in more detail.

## Step 2: Bot Name
The Bot Name is the string that will be used in the bot's playing message.  
[[https://i.imgur.com/xIH2QNj.png]]  
In this image, the bot name is "S'argo".

To modify the bot name, find this line in the File Template:  
`<BotName name="S'argo"/>`

If we were to modify the bot name to be "Sample Text", it would look like this:  
`<BotName name="Sample Text">`

Once the ScoutMaster file is loaded, the bot's playing message will look like this:  
[[https://i.imgur.com/HnAXODB.png]]

## Step 3: Images
Images refers to the area boxed in red:  
[[https://i.imgur.com/2fxtELJ.png]]

There are four different images that are required:  
[[https://i.imgur.com/s6UNSKk.png]] **Smile**  
[[https://i.imgur.com/5yeqtPm.png]] **Grin**  
[[https://i.imgur.com/62BuAdp.png]] **Smug**  
[[https://i.imgur.com/GnKBW59.png]] **Flowers**  
For your Scout Master, you should find similar images that match these default images.

Once you've collected your four images, you can upload them to any image host  
(preferably one that doesn't expire) and then replace the following lines with a direct URL to the image.
```
<Smile imageURL="YOUR_URL_HERE"/>
<Grin imageURL="YOUR_URL_HERE"/>
<Smug imageURL="YOUR_URL_HERE"/>
<Flowers imageURL="YOUR_URL_HERE"/>
```

## Step 4: Quotes
Quotes refers to the area boxed in red:  
[[https://i.imgur.com/Y9buO9a.png]]

You can have as many quotes as you would like and you should probably at least have one.

To add quotes, if this was your current quote list in your Scout Master file:  
```
<Quotes>
    <Quote say="Quote 1"/>
    <Quote say="Quote 2"/>
    <Quote say="Quote 3"/>
    <Quote say="Quote 4"/>
</Quotes>
```
You would want to add a new line with `<Quote say=""/>` below `<Quote say="Quote 4"/>` containing  
your desired line of text. So it would look like:  
```
<Quotes>
    <Quote say="Quote 1"/>
    <Quote say="Quote 2"/>
    <Quote say="Quote 3"/>
    <Quote say="Quote 4"/>
    <Quote say="New Quote"/>
</Quotes>
```
**Make sure you do not use tab indentations! Use only spaces as tabs can break the XML parsing.**

For line breaks, use `&#xD;`. For example:
```
<Quote say="Quote with a&#xD;Line Break"/>
```
will appear as
```
Quote with a
Line Break
```
in the EmbedMessage.

## Step 5: Using Your New ScoutMaster File
Once you've finished editing your Scout Master file, create a new folder in your `/data/` folder named `mods`.

Save your Scout Master file with whatever name you want and place it in your new `/data/mods/` folder.

Open up your `Settings.xml` file, and find `<ScoutMaster></ScoutMaster>` under the ScoutSettings category.

Type your file name between the `<ScoutMaster>` and `</ScoutMaster>`. So for example, if your file name was  
`Argo.xml` it should look like `<ScoutMaster>Argo</ScoutMaster>`.

Save your `Settings.xml` file and your new Scout Master should be operational assuming that there are no errors.

Changes won't be made until a command is sent or the bot is restarted.

## Examples
Need some examples? Here are the "Secret Words" from S'argo v1 converted into Scout Master form.

[Ushi.xml](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Ushi.xml "Ushi Scout Master")  
[Legacy.xml](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Legacy.xml "Legacy ∞ Scout Master")  
[Tuglow.xml](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Tuglow.xml "Tuglow Scout Master")  
[Naruto.xml](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Naruto.xml "Naruto Scout Master")  
[Santa.xml](https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/data/mods/Santa.xml "Santa Scout Master")