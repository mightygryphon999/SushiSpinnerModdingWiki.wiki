## _**Classes**_


### ___**CardTypeDataObject**___

CardTypeDataObjects add new card types to the game, this is a data object for setting the diffrent values for the card object.


This is the C# class for it:

```csharp
public Sprite image;
public string imagePath;
public string cardPerks;
public int ID;
```

This is the JSON version, which is what you will be working in:

```json
{
  "image": "leave null",
  "imagePath": "path/to/image",
  "cardPerks": "1:2:3:4",
  "ID": 1
}
```



The image Sprite is for the image of the type of sushi, since Sprites are generated inside of unity you can just include the path to the image and it will be loaded in, PNG's are the only that have been tested.


The string for the card perks is the ID's for the diffrent ingrediants that are part of this card, they are seperated by this : this will seperate the ID's so that they can be any length, the one rule is they have to be ints, since the list of strings is converted into ints later in the code:


The basic ingrediants are:
1. Green - 1
2. Red - 2
3. Yellow/Orange - 3
4. Rainbow - 4
5. NoRice - 5


### _**IngrediantTypeDataObject**_

This is for adding new ingrediants to the game and is were you assign there ID's and there images.

This is the C# class for it:

```csharp
public Sprite ingrediantImages;
public string imagePath;
public int ID;
```

And this is the JSON version:
```json
{
  "ingrediantImages": "leave emtpy",
  "imagePath": "path/to/image",
  "ID": 1
}
```

The image path is the file path to the image, this also only has been tested for png's so far. And the ID is how cards and perks access the ingrediant for usage and assignment.


### _**CardTypeData**_

The CardTypeData is the database that you add all of the diffrent cards that you are adding to the game to, and it is what loads them into the game.

C# class:
```csharp
public List<CardTypeDataObject> cards;
public List<IngrediantTypeDataObject> ingrediants;
```

JSON version:
```json
{
  "cards": [
  ],
  "ingrediants": [
  ]
}
```

This is two lists of all of the diffrent cards you want to add to the game, the game will not add any cards that are not in these lists. So if you wanted to test only a specific card type with a deck you would only add that card to the lists.

When you add the things to the Lists's make sure you include the entire class structure, and now a file path.


