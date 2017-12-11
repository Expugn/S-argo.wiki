### Warning! You are now entering _uncharted territory_. Proceeding forward may cause issues with your bot that have not been tested. Tread carefully!

The "_**Data Repository**_" is a repository hosted on GitHub where S'argo grabs images from to download or use in EmbedMessages.

Examples of these images are:  
- Scout Icon thumbnail when using the `scout` command.  
- Profile Icon thumbnail when using the `profile` command.  
- Shop Icon thumbnail when using the `shop` command.  
- Default Argo ScoutMaster images that can be seen when performing a scout.  
- Ticket/Chest images when performing a ticket or weapon scout.

As you can see, the data repository is responsible for a lot of things. Because of this, creating your own Data Repository can open up the possibilities of much more customization.

Examples of what can be customized are:  
- Banners.xml  
- System Images  
- Character Images  
- Weapon Images  
- Item Images  
- etc...

However, with great power comes great responsibility. If you choose to create your own Data Repository, be prepared to be burdened with the following tasks:  
- Creating the latest images for banners and uploading them yourself.  
- Implementing all the data for banners (the characters/weapons/type/etc) yourself.  
- Keeping up to date of any new required system files (Missing system files will force S'argo to close if it can't download the images.)  
- etc...

If you aren't willing to accept all these responsibilities, turn back now. However, if you think you can handle all the work then feel free to proceed forward, **but please note that any problems that arise from custom data repositories will not be assisted in. _You are responsible for figuring out any problems that you may have caused on your own._**

## Step 1: Grabbing All The Necessary Files
Easiest way to grab all the files you need is to go to the [Official Data Repository](https://github.com/Expugn/S-argo_Data_v2 "Official Data Repository") and downloading the `.zip` file.

This download may take a while due to the amount of images in the official data repository.

## Step 2: Creating A New GitHub Repository
Create a new GitHub repository like normal. Personally, I create it through [GitHub's Desktop app](https://desktop.github.com/) so I can easily see the changes I've made locally in the folder and upload the changed files with a simple click of a button.

If you aren't sure on how to create a GitHub repository and how to push changes to it, there are countless resources and tutorials online, so I won't go into depth here.

## Step 3: Be Aware of Required Files
The following are files that are **REQUIRED** to exist in the data repository. They are **hard-coded** files, so their **names can not be changed** as well or it will cause problems when using S'argo. However, their design may be modified but keeping them in the same dimensions as they were (if they are images) is **EXTREMELY RECOMMENDED**.

**NOTE: This list of required images has last been updated for `v2.1`. More or less images may be required in future updates.**

> **`/data/`**  
`Banners.xml`

> **`/images/Items/`**  
`Attack_Crystal.png`  
`Attack_Shard.png`  
`Col.png`  
`Critical_Crystal.png`  
`Critical_Shard.png`  
`Dark_Medallion.png`  
`Defense_Crystal.png`  
`Defense_Shard.png`  
`Earth_Medallion.png`  
`Exchange_Sword.png`  
`EXP_Hi-Potion.png`  
`EXP_Potion.png`  
`EXP_X-Potion.png`  
`Fire_Medallion.png`  
`Holy_Attack_Crystal.png`  
`Holy_Critical_Crystal.png`  
`Holy_Defense_Crystal.png`  
`Holy_HP_Crystal.png`  
`Holy_Medallion.png`  
`Holy_MP_Crystal.png`  
`Holy_Skill_Crystal.png`  
`HP_Crystal.png`  
`HP_Shard.png`  
`Lv._80_Decryption_Key.png`  
`MP_Crystal.png`  
`MP_Shard.png`  
`Rainbow_Essence.png`  
`Skill_Crystal.png`  
`Skill_Shard.png`  
`Stardust_(Medium).png`  
`Void_Medallion.png`  
`Water_Medallion.png`  
`Wind_Medallion.png`

> **`/images/System/`**  
`Argo_Flowers.png`  
`Argo_Grin.png`  
`Argo_Smile.png`  
`Argo_Smug.png`  
`Blue_Chest.png`  
`Brown_Chest.png`  
`Character_Placeholder.png`  
`Character_Shade.png`  
`Copper_Border.png`  
`Empty_Rarity_Star.png`  
`Gold_Border.png`  
`Gray_Border.png`  
`Help_Icon.png`  
`Item_Placeholder.png`  
`Memory_Diamond_Icon.png`  
`Multi_Character.png`  
`Multi_Weapon.png`  
`Normal_Ticket.png`  
`Platinum_Border.png`  
`Plus_Ticket.png`  
`Profile_Icon.png`  
`Rarity_Star.png`  
`Red_Chest.png`  
`Scout_Icon.png`  
`Shop_Icon.png`  
`Silver_Border.png`  
`Single_Character.png`  
`Single_Weapon.png`  
`Weapon_Placeholder.png`  
`White_Border.png`

> **`/images/Characters/`** (Copper Characters)  
`Kirito.png`  
`Klein.png`  
`Diavel.png`  
`Corvatz.png`  
`Thinker.png`  
`Sigurd.png`  
`Strea.png`  
`Sachi.png`  
`Asuna.png`  
`Yolko.png`  
`Yulier.png`  
`Silica.png`  
`Philia.png`  
`Argo.png`  
`Agil.png`  
`Kibaou.png`  
`Kagemune.png`  
`Lisbeth.png`  
`Rosalia.png`  
`Sinon.png`

> **`/images/Characters/`** (Silver Characters)  
`Spriggan_Kirito.png`  
`Solo_Kirito.png`  
`Katana_Master_Klein.png`  
`Salamander_Samurai_Klein.png`  
`_Sumeragi.png`  
`Guild_Commander_Heathcliff.png`  
`_Red-Eyed_XaXa.png`  
`_Kuradeel.png`  
`_Eugene.png`  
`Uninhibited_Fairy_Strea.png`  
`Sword_&_Shield_Sachi.png`  
`Floor-Clearing_Demon_Asuna.png`  
`Battle_Smith_Lisbeth.png`  
`Item_Master_Rain.png`  
`_Lux.png`  
`Party_Mascot_Silica.png`  
`Information_Broker_Argo.png`  
`Cat_Sith_Info_Broker_Argo.png`  
`Stalwart_Tank_Agil.png`  
`Mysterious_Warrior_Yuuki.png`  
`Apprentice_Blacksmith_Lisbeth.png`  
`World_of_Guns_Sinon.png`  
`Cat-Eared_Archer_Sinon.png`  
`Agile_Kitty_Silica.png`  
`Spriggan_Seeker_Philia.png`  
`_Sakuya.png`  
`Wind_Mage_Leafa.png`  
`The_Young_Pooka_Seven.png`  
`_Alicia_Rue.png`  
`_Siune.png`

> **`/images/Weapons/`** (Copper Weapons)  
`Gust_Katana.png`  
`Brave_Gemsword.png`  
`Queen's_Knightsword.png`  
`Flame_Knife.png`  
`Assault_Dagger.png`  
`Wind_Dagger.png`  
`Mithril_Spear.png`  
`Darkness_Glaive.png`  
`Mithril_Rapier.png`  
`Flame_Rapier.png`  
`Q._Knightsword_x_B._Gemsword.png`  
`Mithril_Mace.png`  
`War_Pick.png`  
`Aqua_Mace.png`  
`Ethereal_Staff.png`  
`Evil_Wand.png`  
`Flame_Wand.png`  
`Aqua_Spread.png`  
`Dark_Bow.png`  
`Flame_Shooter.png`  
`Stealth_Rifle.png`  
`Double-Stack_Magazine.png`  
`Precision_Rifle.png`

> **`/images/Weapons/`** (Silver Weapons)  
`Moonlit_Sword.png`  
`Ice_Blade.png`  
`Carmine_Katana.png`  
`Artisan's_Longsword.png`  
`Misericorde.png`  
`Midnight_Kris.png`  
`Petra_Twins.png`  
`Gale_Halbert.png`  
`Chivalrous_Rapier.png`  
`Earth_Dragon_Stinger.png`  
`Brave_Rapier.png`  
`Dual_Artisan's_Swords.png`  
`Bloody_Club.png`  
`Barbarian_Mace.png`  
`Gale_Zaghnal.png`  
`Tidal_Rod.png`  
`Crystal_Wand.png`  
`Emerald_Rod.png`  
`Chivalrous_Bow.png`  
`Petra_Bow.png`  
`Falcon_Shooter.png`  
`Pale_Shooter.png`  
`Behemoth_Sniper.png`  
`Long-Range_Barrett.png`  
`Moonlight_Kukri.png`

Since the copper character/weapons and silver character/weapons are hard-coded. You won't be able to change the names of the character/weapons in the bot. You can modify how they look, however.

Any file that's not listed is fair game to be removed if you desire to.

## Step 4: Make Your Modifications
Once you are aware of the files that should not be removed, feel free to make your modifications to the images using your preferred image editor.  

If you plan on editing your `Banners.xml` file, read [this guide](https://github.com/Expugn/S-argo/wiki/Custom-Banners "Custom Banners").  

## Step 5: Using Your Data Repository
For your Data Repository link, you'll need to use the link to the raw files.

For example, the official data repository link is currently  
`https://raw.githubusercontent.com/Expugn/S-argo_Data_v2/master/`.

Assuming this format is the same for all repositories, your link should look something like:  
`https://raw.githubusercontent.com/YOUR_USERNAME_HERE/YOUR_REPOSITORY_NAME_HERE/master/`.

Once you've obtained the link, paste it over the official data repository's link in your `Settings.xml` file.

## Step 5: Troubleshooting Common Problems

> **The bot won't launch/instantly exits after updating...**  
When the bot instantly exits, that means that it cannot download a required system image because it is missing from the Data Repository (usually). If you are facing similar issues, make sure your Data Repository has all the required files inside. Note that it sometimes takes a while for your file to appear on GitHub, so if you have confirmed that your Data Repository has all the required images that you recently uploaded wait a minute or two before trying to launch the bot again.

> **Thumbnails that would have appeared aren't appearing...**  
If the thumbnail doesn't show up, this means that the file cannot be found. Confirm that the file with it's correct naming still exists in your Data Repository.

> **Thumbnail is showing an older/outdated image that's not a newer one I recently uploaded...**  
Discord caches images. If the older image was displayed before you uploaded your new image then it may take a while before Discord deletes it off the cache and the newer image is downloaded and displayed instead.
