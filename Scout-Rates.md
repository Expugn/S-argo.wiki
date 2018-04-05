### Warning! You are now entering _uncharted territory_. Proceeding forward may cause issues with your bot that have not been tested. Tread carefully!

[⚠️] This guide has been written for S'argo `v2.7` and below. Although the editing of `Settings.xml` is outdated, the end result of how the rates are affected persist. 

## Scout Rates
To edit the scout rates, find this section in your `Settings.xml` file:
```
<BaseRates>
    <copper>0.69</copper>
    <silver>0.25</silver>
    <gold>0.04</gold>
    <platinum>0.02</platinum>
</BaseRates>
```
`copper` refers to the rate to get 2★ character.  
`silver` refers to the rate to get a 3★ character.  
`gold` refers to the rate to get a 4★ character.  
`platinum` refers to the rate to get a 5★ character.

For weapon scout rates, the platinum percentage is added to the copper percentage.  
So by default, weapon scout rates will be:
```
71% for a 2★ weapon.
25% for a 3★ weapon.
4% for a 4★ weapon.
```

To edit the scout rates, simply change the number.

So for example, if you want the following scout rates:
```
5% for a 2★ character.
10% for a 3★ character.
40% for a 4★ character.
45% for a 5★ character.
```
Your BaseRates should look like the following:
```
<BaseRates>
    <copper>0.05</copper>
    <silver>0.10</silver>
    <gold>0.40</gold>
    <platinum>0.45</platinum>
</BaseRates>
```
**Make sure your rates add up to `1.0`! Errors may arise if your rates add up to be less or greater than `1.0`.**

Also, keep in mind of anything that changes rates.  
If a user were to perform a `Birthday Step Up` scout on `Step 3` using the example modified rates, the rates would look like:  
> `Birthday Step Up` (`Step 5`) = 2.0x Gold & Platinum Character Rates
```
-80% for a 2★ character.
10% for a 3★ character.
80% for a 4★ character.
90% for a 5★ character.
```
As you can see, the rates look pretty messed up.  
In reality with how S'argo performs scouts, the rates are actually:
```
10% for a 3★ character.
80% for a 4★ character.
10% for a 5★ character.
```

For weapon scouts, it would seem like it's near impossible to get a copper weapon since the rate to get one is `0.05`.  
However, that isn't the case. Keep in mind that platinum rates are added to copper rates if there is no platinum rarity character in the banner or if the scout is a weapon scout.  
The weapon scout rates using the example modified rates will be:
```
50% for a 2★ weapon.
10% for a 3★ weapon.
40% for a 4★ weapon.
```
Although it seemed like obtaining a copper weapon had the lowest chance, it ended up being the highest after the platinum rates were added to it.

## Record Crystal Rates
To edit the record crystal rates, find this section in your `Settings.xml` file:
```
<RecordCrystal>
    <RecordCrystal amount="1" rate="0.03"/>
    <RecordCrystal amount="2" rate="0.37"/>
    <RecordCrystal amount="3" rate="0.4"/>
    <RecordCrystal amount="4" rate="0.1"/>
    <RecordCrystal amount="5" rate="0.035"/>
    <RecordCrystal amount="6" rate="0.035"/>
    <RecordCrystal amount="7" rate="0.01"/>
    <RecordCrystal amount="8" rate="0.01"/>
    <RecordCrystal amount="9" rate="0.005"/>
    <RecordCrystal amount="10" rate="0.005"/>
</RecordCrystal>
```
Although there seems to be a setting for `amount`, it actually doesn't do anything. It is only possible to get from 1 - 10 Record Crystals per scout.

To edit the rates to get a certain amount of Record Crystals, just edit the value like how you would for the Scout Rates.

**Make sure your rates add up to `1.0`! Errors may arise if your rates add up to be less or greater than `1.0`.**