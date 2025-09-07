_**Classes**_
***

___**CardTypeDataObject**___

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
