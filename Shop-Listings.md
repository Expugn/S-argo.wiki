### Warning! You are now entering _uncharted territory_. Proceeding forward may cause issues with your bot that have not been tested. Tread carefully!

[⚠️] This guide was written for S'argo `v2.7` and below. For an updated method of adding/removing shop listings, please review the [settings guide](https://github.com/Expugn/S-argo/wiki/Settings)

"_**Shop Listings**_" refers to the available Memory Diamond bundles that the user can see and purchase when they use the `shop` command.

To add/edit/remove Shop Listings, follow these instructions:

## Adding A Shop Listing
Open your `Settings.xml` file with your favorite text editor and find this section:
```
<ShopItems>
    <shopItem itemName="Memory Diamond A" price="0.99" amount="5"/>
    <shopItem itemName="Memory Diamond B" price="4.99" amount="25"/>
    <shopItem itemName="Memory Diamond C" price="7.99" amount="50"/>
    <shopItem itemName="Memory Diamond D" price="17.99" amount="125"/>
    <shopItem itemName="Memory Diamond E" price="33.99" amount="250"/>
    <shopItem itemName="Memory Diamond F" price="44.99" amount="360"/>
    <shopItem itemName="Memory Diamond G" price="79.99" amount="700"/>
</ShopItems>
```
To add a new shop listing, add `<shopItem itemName="" price="" amount=""/>` below the last shop listing or in any position you prefer.

If you want to create a `Special Holiday Sale` Shop Listing that costs `$0.01` to buy and gives the user `10,000` Memory Diamonds when they buy it, upon adding that new listing the `ShopItems` should look like this:
```
<ShopItems>
    <shopItem itemName="Memory Diamond A" price="0.99" amount="5"/>
    <shopItem itemName="Memory Diamond B" price="4.99" amount="25"/>
    <shopItem itemName="Memory Diamond C" price="7.99" amount="50"/>
    <shopItem itemName="Memory Diamond D" price="17.99" amount="125"/>
    <shopItem itemName="Memory Diamond E" price="33.99" amount="250"/>
    <shopItem itemName="Memory Diamond F" price="44.99" amount="360"/>
    <shopItem itemName="Memory Diamond G" price="79.99" amount="700"/>
    <shopItem itemName="Special Holiday Sale" price="0.01" amount="10000"/>
</ShopItems>
``` 
After you save your `Settings.xml` file, users can then use `shop 8` to buy your new `Special Holiday Sale` Memory Diamond bundle.

Please note that the bot only supports up to fifty shop items at a time, so restrain yourself from creating too many Shop Listings.

Also, unchecked errors may occur if a user spends too much money or has too many Memory Diamonds, so try to avoid making shop listings that have an absurd number like a cost of `$9999999.99` or a shop listing that gives an amount of `99999999999` upon purchase.

**Make sure you do not use tab indentations! Use only spaces as tabs can break the XML parsing.**

## Editing A Shop Listing
A shop item listing consists of three different parts:
```
<shopItem itemName="Memory Diamond A" price="0.99" amount="5"/>
          ^                           ^            ^
          |                           |            Memory Diamonds Given Per Purchase
          |                           Item Price
          Item Name
```
To edit the shop listing, simply edit the values contained within the quotation marks.

If you want to change the name to `Coolest Shop Listing Ever`:
```
<shopItem itemName="Coolest Shop Listing Ever" price="0.99" amount="5"/>
```

If you want to change the price to be `$100.0`:
```
<shopItem itemName="Memory Diamond A" price="100.0" amount="5"/>
```

If you want the shop listing to give `500` Memory Diamonds per purchase:
```
<shopItem itemName="Memory Diamond A" price="0.99" amount="500"/>
```

## Deleting A Shop Listing
To delete a shop listing, all you have to do is completely erase the shop listing in your `Settings.xml` file.

For example, if this was your ShopItems and you want to delete the `Memory Diamond C` shop listing:
```
<ShopItems>
    <shopItem itemName="Memory Diamond A" price="0.99" amount="5"/>
    <shopItem itemName="Memory Diamond B" price="4.99" amount="25"/>
    <shopItem itemName="Memory Diamond C" price="7.99" amount="50"/>
    <shopItem itemName="Memory Diamond D" price="17.99" amount="125"/>
    <shopItem itemName="Memory Diamond E" price="33.99" amount="250"/>
    <shopItem itemName="Memory Diamond F" price="44.99" amount="360"/>
    <shopItem itemName="Memory Diamond G" price="79.99" amount="700"/>
</ShopItems>
```
All you have to do is erase the line, so your ShopItems should look like this when you're done:
```
<ShopItems>
    <shopItem itemName="Memory Diamond A" price="0.99" amount="5"/>
    <shopItem itemName="Memory Diamond B" price="4.99" amount="25"/>
    <shopItem itemName="Memory Diamond D" price="17.99" amount="125"/>
    <shopItem itemName="Memory Diamond E" price="33.99" amount="250"/>
    <shopItem itemName="Memory Diamond F" price="44.99" amount="360"/>
    <shopItem itemName="Memory Diamond G" price="79.99" amount="700"/>
</ShopItems>
```

Make sure to at least have one available shop listing for the user to buy!