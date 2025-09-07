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

The image Sprite is for the image of the type of sushi, since Sprites are generated inside of unity you can just include the path to the image and it will be loaded in, PNG's are the only that have been tested.


The string for the card perks is the ID's for the diffrent ingrediants that are part of this card:


The basic ingrediants are:
1. Green - 1
2. Red - 2
3. Yellow/Orange - 3
4. Rainbow - 4
5. NoRice - 5

