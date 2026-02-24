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

***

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

***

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

When you add the things to the Lists's make sure you include the entire class structure, and not a file path.

***

### _**CardData**_

The CardData class takes after the CardTypeDataObejct class, it is for DeckPacks so you can refrence a card and its diffrent perks more easily.

C# class:
```csharp
public int type;
public bool golden;
public int perkMult;
```

JSON version:
```json
{
  "type": 0,
  "golden": false,
  "perkMult": 0
}
```

This class if not meant to be by itself, it is simply for when adding a deck pack for the game to more easily reference and display diffrent cards.

***

### _**PerkData**_

The PerkData class takes after the IngrediantTypeDataObject, as the PerkData class needs the ID for the ingrediant to which it effects.


C# class:
```csharp
public string perkName;
public Sprite icon;
public string path;
public PerkEffectType effectType;
public int cardType;
public int value;
public bool golden;
public bool anyType;
```

JSON version:
```json
{
  "perkName": "Example Perk",
  "icon": "leave empty",
  "path": "path/to/perk",
  "effectType": "",
  "cardType": 0,
  "value": 0,
  "golden": false,
  "anyType": false
}
```

The perkName is a string defining its name.

The path is the path to the perks icon in png format/

For the effect type there are multiple diffrent types to choose from:
1. Multiplication
2. Addition
3. Time

each of these work off of the same values, for time the amount of Time you get or lose is the value, nothing else is neccesary to fill in, for Multiplication all are neccesary to fill in, golden is if the cards have to be golden or not, anyType is if you want this to effect any ingrediant or onyl a specific one, and CardType if the type of card ingrediant that it effects. The values are the same for Addition with the difference that the value is for addition instead of multiplication.

This class will also not be used on its own, this is only used inside of List's for the deckPack class.


***


### _**DeckData**_

The DeckData class is made for creating and adding new decks to the game, unlike the cards and perks these decks dont have to be in a central list, all decks that are in the decks folder will be scanned and added to the game.

C# class:
```csharp
public List<CardData> newCards;
public List<int> amount;
public int cost;
public List<PerkData> newPerks;
public string descriptionString;
public Material background;
public string backgroundPath;
public Sprite logoSprite;
public string logoPath;
```

JSON version:
```json
{
  "newCards": [""],
  "amount": [1],
  "cost": 5,
  "newPerks": [""],
  "descriptionString": "Example description",
  "background": "leave empty",
  "backgroundPath": "path/to/background",
  "logoPath": "path/to/logo"
}
```

The new cards slot list is filled with instances of the cardData class, these are added to the list and will be initialized into the game.

Amount is how many of each card is in the deck.

Cost is the cost of the deck in coins.

New perks, this is were you put all of the new perks in, so if you are adding perks to the game then you place them in here.

DecsriptionString is the popup description that appears when you hover over it.

backgroundPath is the file path to the background texture, a png file.


Decks you add will be added to the random decks that popup between quota rounds.


### _**DeckSystemSettings**_

The DeckSystemSettings is were you can change settings about the base deck, like what cards you start with and the amount.

C# class:
```csharp
public List<CardData> startingCards;
public List<int> startingCardsAmount;
```

JSON version:
```json
{
  "startingCards": [""],
  "startingCardsAmount": [1]
}
```

The startingCards list is what cards you start with in your deck at the beginning of the game, and the startingCardsAmount is how many of each card type you start with.


### _**Cassette Tape**_

This is were you can add your own cassette tapes to the game with a wav file and some basic name setuo

C# class:
```csharp
public AudioClip audio;
public string SongName;
public string Author;
public string Description;
```

JSON version:
```json
{
  "audio": "AudioClipReference",
  "SongName": "string",
  "Author": "string",
  "Description": "string"
}
```
